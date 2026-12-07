# Pruebas y depuración de NEXUS

Rama de revisión: `testing-debugging`  
Fecha de ejecución: 6 de diciembre de 2026  
Versión: `v1.0.0-rc.1`  
Entorno SQL: SQL Server 2025 Express local, instancia `DESKTOP-8OL3SHN\\SQLEXPRESS`  
Datos: base de QA `NEXUS_QA_20261206`; verificador transaccional en una base temporal independiente. No se usó la base habitual `NexusCopyDb`.

## Método elegido: `ProgressStore.DeleteExpedition()`

El método borra la partida activa y sus colecciones asociadas de fragmentos, enemigos y trampas. No recibe parámetros y no devuelve un valor. Si las cuatro operaciones terminan, confirma la transacción y deja `SqlAvailable` en `true`. Si falla una operación SQL, la transacción no confirmada se revierte al liberarse; el manejador existente marca SQL como no disponible y propaga un error con instrucciones de conexión.

La mejora implementada agrega una transacción explícita a los cuatro `DELETE`. Antes, un fallo después del borrado principal podía dejar eliminaciones parciales. Después, los cambios se confirman juntos o se revierten juntos. Esto protege la atomicidad; el bloqueo de transacción mantiene la consistencia frente a una operación concurrente. El sistema sigue usando el perfil fijo `ProfileId = 1`, por lo que no soporta perfiles simultáneos ni selección de usuario.

**Antes:** los borrados ejecutaban en una conexión sin asociarse a una transacción explícita:

```csharp
using var connection = OpenDatabase();
using var command = new SqlCommand(
    "DELETE dbo.ExpeditionSave WHERE ProfileId=1; " +
    "DELETE dbo.ExpeditionShardSave WHERE ProfileId=1; " +
    "DELETE dbo.ExpeditionEnemySave WHERE ProfileId=1; " +
    "DELETE dbo.ExpeditionTrapSave WHERE ProfileId=1;",
    connection);
command.ExecuteNonQuery();
SqlAvailable = true;
```

Si una instrucción fallaba, las anteriores podían quedar aplicadas.

**Después (código actual):**

```csharp
using var connection = OpenDatabase();
using var transaction = connection.BeginTransaction();
using var command = new SqlCommand(
    "DELETE dbo.ExpeditionSave WHERE ProfileId=1; " +
    "DELETE dbo.ExpeditionShardSave WHERE ProfileId=1; " +
    "DELETE dbo.ExpeditionEnemySave WHERE ProfileId=1; " +
    "DELETE dbo.ExpeditionTrapSave WHERE ProfileId=1;",
    connection, transaction);
command.ExecuteNonQuery();
transaction.Commit();
SqlAvailable = true;
```

El código fuente se encuentra en `NexusGame/src/Data/ProgressStore.cs`. La revisión previa y el commit integrado están descritos en el historial de GitHub; la prueba de fallo inducido de esta ejecución se hizo en una base temporal con un trigger, no en la base de juego.

## Resultados ejecutados el 6 de diciembre

| ID | Prueba realizada | Resultado |
|---|---|---|
| BUILD-01 | Compilar la solución `NEXUS 2.0.slnx` en Release desde clon limpio | Aprobado en preparación RC1. |
| PUBLISH-01 | Publicar para Windows x64 desde el clon limpio | Aprobado; ZIP disponible en Release. |
| SQL-01 | Ejecutar NEXUS con conexión a `NEXUS_QA_20261206`, guardar con F5 y consultar SQL | Aprobado. La tabla `ExpeditionSave` contiene una fila para el perfil 1. |
| SQL-02 | Volver al menú; **Continuar** apareció habilitado | Aprobado. |
| REOPEN-01 | Cerrar el proceso, iniciar NEXUS de nuevo y elegir **Continuar** | Aprobado. Se volvió a abrir la expedición en su estado guardado. |
| PROFILE-01 | Insertar `ProfileId=2` en el esquema temporal | Aprobado. SQL Server rechazó el perfil fuera del único ID permitido. |
| SAVE-ATOMIC-01 | Causar clave primaria duplicada en filas hijas durante `SaveExpedition()` | Aprobado. Se conservó íntegro el guardado anterior. |
| LOAD-CONSISTENT-01 | Leer durante una escritura transaccional concurrente | Aprobado. La lectura esperó el commit y devolvió cabecera y colecciones del mismo estado. |
| DELETE-01 / SQL-ERR-02 | Un trigger de prueba provocó error tras el primer `DELETE` de `DeleteExpedition()` | Aprobado. El rollback conservó cabecera y colecciones anteriores. |
| MEMORY-ROLLBACK-01 | Un trigger rechazó la actualización de perfil al completar una mazmorra | Aprobado. SQL y los valores del objeto en memoria conservaron XP, créditos, victorias y récord anteriores. |
| SQL-ERR-01 | Ejecutar el lector contra un puerto SQL no disponible | Aprobado. La excepción de conexión se controló y `SqlAvailable` quedó en `false`. |
| VM-01 | Desplegar en una VM Proxmox y conectar desde otro equipo | Pendiente: no se ejecutó porque esta verificación no tenía una VM disponible. |

**Resultado del verificador SQL: 7/7 comprobaciones aprobadas.** El comando, el código y el resumen quedan en `tests/ManualSqlVerification/`. La prueba de reapertura se ejecutó aparte desde la interfaz del juego y SQL Server. El lector con conexión inválida verifica el manejo del error en persistencia; no equivale a una captura de una pantalla de error de la interfaz.

## Repetir las comprobaciones SQL

Desde la raíz del repositorio, con SQL Server Express local iniciado y permisos para crear y eliminar bases de QA:

```powershell
dotnet run --project tests/ManualSqlVerification/ManualSqlVerification.csproj --configuration Release
```

El verificador se detiene si ya existe su base temporal y elimina únicamente la base que crea. No configures una base productiva. Para compilar el juego y ejecutar la batería automática del harness:

```powershell
dotnet build "NEXUS 2.0.slnx" --configuration Release
```

La conexión normal usa `Server=.\\SQLEXPRESS;Initial Catalog=NexusCopyDb;Integrated Security=True;TrustServerCertificate=True;Connect Timeout=15`. Para una base de QA, configura `NEXUS_SQLSERVER_CONNECTION` antes de iniciar el juego. `SqlServerSchema` crea la base y las tablas en el primer uso cuando la cuenta tiene permisos; el esquema se define en `NexusGame/src/Database/SqlServerSchema.cs`.

## Límites registrados

- El perfil se identifica como `ProfileId = 1`; no hay aislamiento entre varios jugadores.
- La transacción evita confirmaciones parciales, pero no implementa reintentos de red ni un plan de recuperación ante corrupción física.
- La prueba de conexión caída se ejecutó en el harness; la experiencia de error completa se debe volver a fotografiar en la interfaz si se requiere como evidencia de pantalla.
- La instalación y conexión desde una VM remota siguen pendientes.
