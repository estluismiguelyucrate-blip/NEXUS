# Pruebas y depuración de NEXUS

Rama de revisión: `testing-debugging`  
Fecha de ejecución: 6 de diciembre de 2026  
Versión revisada: `v1.0.0-rc.2`; pruebas hechas en `testing-debugging` e integradas en `main`  
Entorno SQL: SQL Server 2025 Express local, instancia `DESKTOP-8OL3SHN\\SQLEXPRESS`  
Datos: base QA `NEXUS_QA_20261206` y base temporal separada del harness. No se usó la base habitual `NexusCopyDb`.

## Reto de lógica: `ProgressStore.Complete()`

`Complete(HunterProgress profile, int score, int shards)` se ejecuta al vencer una mazmorra. Usa el perfil, el puntaje y la cantidad de fragmentos para calcular experiencia y créditos, aumenta el contador de mazmorras, actualiza el récord y persiste el perfil. Devuelve la experiencia y los créditos realmente agregados, junto con el rango anterior y el nuevo. Si falla `Save(profile)`, restaura en memoria los cuatro valores anteriores y propaga el error.

**Antes:** las multiplicaciones y sumas se hacían con `int`; un puntaje o cantidad de fragmentos extrema podía desbordarse antes de persistir.

```csharp
int xp = 140 + Math.Max(0, shards) * 5 + Math.Max(0, score) / 80;
int credits = 60 + Math.Max(0, shards) * 2;
profile.Experience += xp;
profile.Credits += credits;
profile.ClearedDungeons++;
profile.BestScore = Math.Max(profile.BestScore, score);
```

**Después:** se calcula con `long`, se limita a `int.MaxValue`, se saturan los acumulados y se devuelven las recompensas que efectivamente se agregaron.

```csharp
long safeShards = Math.Max(0L, shards);
long safeScore = Math.Max(0L, score);
int xp = (int)Math.Min(int.MaxValue, 140L + safeShards * 5L + safeScore / 80L);
int credits = (int)Math.Min(int.MaxValue, 60L + safeShards * 2L);
profile.Experience = AddProgress(profile.Experience, xp);
profile.Credits = AddProgress(profile.Credits, credits);
profile.ClearedDungeons = AddProgress(profile.ClearedDungeons, 1);
profile.BestScore = Math.Max(profile.BestScore, (int)safeScore);
xp = (int)Math.Min(int.MaxValue, (long)profile.Experience - oldExperience);
credits = (int)Math.Min(int.MaxValue, (long)profile.Credits - oldCredits);
```

El helper `AddProgress` suma en `long` y limita el valor al intervalo válido. La actualización conserva la reversión en memoria si la escritura SQL falla.

## Atomicidad y consistencia: `ProgressStore.DeleteExpedition()`

El método elimina el registro activo y sus fragmentos, enemigos y trampas. No tiene parámetros ni valor de retorno. Los cuatro borrados se ejecutan en una transacción explícita y se confirman juntos. Si una instrucción falla antes de `Commit`, la transacción se revierte al liberarse; el manejador SQL marca `SqlAvailable` en `false` y propaga un error con instrucciones de conexión. Se probó con un trigger que falla tras el primer `DELETE`; el estado anterior quedó completo.

El perfil usa el ID fijo `ProfileId = 1`. Esto permite un guardado único sencillo, pero impide aislamiento de partidas de varios usuarios en una misma base. La transacción protege atomicidad de la operación, no reemplaza respaldos ni recuperación ante daños físicos.

## Resultados ejecutados el 6 de diciembre

| ID | Prueba | Resultado |
|---|---|---|
| BUILD-01 | Compilar `NEXUS 2.0.slnx` en Release desde clon limpio | Aprobado; 0 advertencias y 0 errores. |
| PUBLISH-01 | Publicar Windows x64 desde clon limpio | Aprobado; ZIP publicado en GitHub Releases. |
| UI-SAVE-01 | Iniciar una mazmorra, guardar con F5 y consultar `NEXUS_QA_20261206` | Aprobado; el juego confirmó el guardado y SQL devolvió una fila en `ExpeditionSave`. |
| UI-CONTINUE-01 | Volver al menú y seleccionar **Continuar** | Aprobado; botón habilitado y se abrió la expedición. |
| REOPEN-01 | Cerrar el proceso, iniciar de nuevo y continuar | Aprobado; la expedición guardada volvió a abrir. |
| PROFILE-01 | Insertar `ProfileId=2` en el esquema QA | Aprobado; la restricción del esquema rechazó el ID inválido. |
| SAVE-ATOMIC-01 | Inducir clave duplicada al insertar filas hijas en `SaveExpedition()` | Aprobado; cabecera y colecciones del guardado anterior se conservaron. |
| LOAD-CONSISTENT-01 | Leer mientras otra conexión mantiene una escritura transaccional abierta | Aprobado; la lectura esperó el commit y devolvió datos del mismo estado. |
| DELETE-01 / SQL-ERR-02 | Inducir fallo dentro de `DeleteExpedition()` | Aprobado; rollback conservó cabecera y colecciones anteriores. |
| REWARD-OVERFLOW-01 | Completar con puntaje y fragmentos `int.MaxValue` | Aprobado; XP, créditos y récord quedaron limitados sin valores negativos. |
| MEMORY-ROLLBACK-01 | Inducir fallo al guardar el perfil de recompensa | Aprobado; SQL y memoria conservaron los valores previos. |
| SQL-ERR-01 | Conectar a un puerto SQL no disponible | Aprobado; se manejó el error y `SqlAvailable` quedó en `false`. |
| VM-01 | Desplegar SQL en VM Proxmox y conectar desde otro equipo | Pendiente: esta revisión no tenía una VM disponible. |

El verificador ejecutable y su salida están en `tests/ManualSqlVerification/`. Total del harness tras agregar el caso de puntaje extremo: **8/8 comprobaciones aprobadas**. El recorrido de F5 y reapertura se hizo aparte mediante la interfaz del juego y SQL Server. El caso de conexión inaccesible se comprobó en persistencia, no en una pantalla de error de la interfaz.

## Repetir las comprobaciones

Desde la raíz del repositorio, con SQL Server Express iniciado y permisos para crear y eliminar bases de QA:

```powershell
dotnet build "NEXUS 2.0.slnx" --configuration Release
dotnet run --project tests/ManualSqlVerification/ManualSqlVerification.csproj --configuration Release
```

El harness se detiene si ya existe su base temporal y elimina únicamente la base que crea. No se debe usar una base productiva. La conexión normal del juego es `Server=.\\SQLEXPRESS;Initial Catalog=NexusCopyDb;Integrated Security=True;TrustServerCertificate=True;Connect Timeout=15`. Para QA, configurar `NEXUS_SQLSERVER_CONNECTION` antes de iniciar. El esquema y la creación de la base están en `NexusGame/src/Database/SqlServerSchema.cs`.

## Límites registrados

- El guardado es de perfil único (`ProfileId = 1`); no existe selección ni aislamiento entre jugadores.
- Las transacciones evitan escrituras parciales; no implementan reintentos de red ni respaldos automáticos.
- VM-01 requiere infraestructura remota disponible.
- Para demostrar visualmente un error de conexión, se debe capturar la ventana del juego mientras el servidor está fuera de servicio; la prueba automatizada del error sí pasó.
