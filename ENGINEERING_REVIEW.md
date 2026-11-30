# ENGINEERING REVIEW - NEXUS

**Jornada 01: Engineering Review**  
**Proyecto:** NEXUS  
**Fecha:** 30 de noviembre de 2026  
**Modalidad:** Individual

Esta revisión corresponde a la versión que ahora está en la rama `main`: el juego gráfico de plataformas hecho con C# y Windows Forms. El código anterior se conserva en la raíz como referencia; el proyecto que se abre desde la solución principal está en `NexusGame/`.

## Misión 01 - Technical Assessment

### 1. Lógica de programación

**Ubicación:** `NexusGame/src/Game/PlatformerForm.cs`, método `UpdateGame`, líneas 245-264.

```csharp
if (_won || _gameOver) return;
_worldTicks++;
float input = (_held.Contains(Keys.Right) || _held.Contains(Keys.D) ? 1 : 0)
    - (_held.Contains(Keys.Left) || _held.Contains(Keys.A) ? 1 : 0);
_vx = Math.Clamp(_vx, -maxSpeed, maxSpeed);
_x = Math.Clamp(_x + _vx, 0, WorldWidth - PlayerWidth);
_vy = Math.Min(_vy + .67f, 13);
_y += _vy;
```

En cada paso del juego se leen las teclas, se limita la velocidad y se actualiza la posición del cazador. Si la partida terminó, la actualización se detiene. Esto hace que el movimiento sea continuo y respeta los límites del nivel.

### 2. Arreglos o colecciones

**Ubicación:** `NexusGame/src/Game/GameCatalog.cs`, líneas 26-37.

```csharp
internal sealed record HunterArchetype(string Id, string Name, string ClassName, string Title, string Sprite, string AbilityName, string AbilityHint, int AttackRange, int Damage, Color Aura);

internal static class HunterCatalog
{
    public static readonly HunterArchetype[] All =
    [
        new("soren", "Soren Valc", "Vanguardia", "El Muro Errante", "assets/characters/hunter-soren.png", "Eclipse Gemelo", "Corte doble frontal de gran daño", 135, 3, Color.FromArgb(160,104,255)),
        new("ariadna", "Ariadna Vela", "Arcanista", "Portadora de la Llama", "assets/characters/hunter-ariadna.png", "Lanza Solar", "Proyectil ígneo de largo alcance", 245, 2, Color.FromArgb(255,197,73)),
        new("kael", "Kael Ordo", "Tirador", "Doble Pulso", "assets/characters/hunter-kael.png", "Ráfaga Esmeralda", "Tres disparos rápidos en línea", 195, 1, Color.FromArgb(79,239,142))
    ];
}
```

El catálogo guarda los niveles en un arreglo de definiciones. El menú puede recorrerlo para cambiar de mazmorra y el juego usa los datos del nivel elegido. También existen arreglos para los cazadores y las dificultades.

### 3. Programación orientada a objetos

**Ubicación:** `NexusGame/src/UI/MainMenuForm.cs`, línea 8, y `NexusGame/src/Game/GameCatalog.cs`, línea 57.

```csharp
internal sealed partial class MainMenuForm : Form
```

```csharp
internal sealed record HunterArchetype(string Id, string Name, string ClassName, string Title, string Sprite, string AbilityName, string AbilityHint, int AttackRange, int Damage, Color Aura);
```

El formulario hereda de `Form`, que es la base de Windows Forms. `HunterArchetype` representa los datos de cada cazador en un tipo propio. Esta separación ayuda a que el menú y las reglas utilicen la información del mismo cazador.

### 4. Formularios y eventos de Windows Forms

**Ubicación:** `NexusGame/src/UI/MainMenuForm.cs`, líneas 52-65.

```csharp
btnPlay.Click += (_, _) => StartDungeon();
btnContinue.Click += (_, _) => ContinueExpedition();
btnDungeon.Click += (_, _) => CycleDungeon();
btnHunter.Click += (_, _) => ChangeHunter();
```

Son botones del formulario principal. Cada evento ejecuta una acción distinta: iniciar o continuar una partida, o cambiar de nivel y cazador. En la partida también se usan eventos de teclado para mover, saltar, atacar y guardar.

### 5. Integración de C# con SQL Server

**Ubicación:** `NexusGame/src/Data/ProgressStore.cs`, método `SaveSql`, líneas 241-259; creación de tablas en `NexusGame/src/Database/SqlServerSchema.cs`, líneas 8-58. El guardado de la expedición y sus transacciones están en `ProgressStore.SaveExpedition()`, líneas 137-188.

```csharp
const string sql = """
    UPDATE dbo.HunterProgress
       SET HunterId = @hunter, Experience = @xp, Credits = @credits,
           ClearedDungeons = @cleared, BestScore = @best, UpdatedAt = SYSUTCDATETIME()
     WHERE ProfileId = 1;
    IF @@ROWCOUNT = 0
        INSERT dbo.HunterProgress (ProfileId, HunterId, Experience, Credits, ClearedDungeons, BestScore)
        VALUES (1, @hunter, @xp, @credits, @cleared, @best);
    """;
using var command = new SqlCommand(sql, connection);
command.Parameters.AddWithValue("@hunter", profile.HunterId);
command.Parameters.AddWithValue("@xp", profile.Experience);
command.Parameters.AddWithValue("@credits", profile.Credits);
command.Parameters.AddWithValue("@cleared", profile.ClearedDungeons);
command.Parameters.AddWithValue("@best", profile.BestScore);
command.ExecuteNonQuery();
```

El juego guarda el estado de la expedición en SQL Server con una transacción y parámetros. Al continuar, lee el registro y sus datos relacionados. La aplicación crea la base y las tablas si la cuenta de Windows tiene permisos. El paquete usado por el cliente C# es `Microsoft.Data.SqlClient 7.1.2`.

**Fuentes de código:** [lógica del juego](https://github.com/estluismiguelyucrate-blip/NEXUS/blob/main/NexusGame/src/Game/PlatformerForm.cs#L245), [catálogos](https://github.com/estluismiguelyucrate-blip/NEXUS/blob/main/NexusGame/src/Game/GameCatalog.cs#L26), [menú Windows Forms](https://github.com/estluismiguelyucrate-blip/NEXUS/blob/main/NexusGame/src/UI/MainMenuForm.cs#L52), [guardado SQL](https://github.com/estluismiguelyucrate-blip/NEXUS/blob/main/NexusGame/src/Data/ProgressStore.cs#L137), [esquema SQL](https://github.com/estluismiguelyucrate-blip/NEXUS/blob/main/NexusGame/src/Database/SqlServerSchema.cs#L8).

## Misión 02 - Database Assessment

### Tablas encontradas

El programa crea cinco tablas: `dbo.HunterProgress` (perfil, experiencia y créditos), `dbo.ExpeditionSave` (estado principal de la partida), `dbo.ExpeditionShardSave` (fragmentos), `dbo.ExpeditionEnemySave` (enemigos) y `dbo.ExpeditionTrapSave` (trampas). El perfil y la expedición son únicos por `ProfileId=1`. Los datos asociados a enemigos, trampas y fragmentos se guardan por separado.

### Matriz CRUD según el código

| Tabla | Create | Read | Update | Delete |
|---|---|---|---|---|
| `HunterProgress` | Sí, crea el perfil inicial. | Sí, carga perfil y progreso. | Sí, actualiza el perfil al guardar progreso. | No hay opción en el juego; no se necesita para jugar. |
| `ExpeditionSave` | Sí, crea la primera partida. | Sí, se usa al continuar. | Sí, reemplaza el estado guardado. | Sí, se borra al completar la última mazmorra. |
| `ExpeditionShardSave` | Sí, guarda fragmentos recogidos. | Sí, recupera fragmentos. | Se reemplaza durante el guardado: borra filas anteriores e inserta las actuales. | Sí, al reemplazar o borrar la expedición. |
| `ExpeditionEnemySave` | Sí, guarda estado de enemigos. | Sí, recupera enemigos. | Se reemplaza durante el guardado. | Sí, al reemplazar o borrar la expedición. |
| `ExpeditionTrapSave` | Sí, guarda fases de trampas. | Sí, recupera fases. | Se reemplaza durante el guardado. | Sí, al reemplazar o borrar la expedición. |

### Prueba de guardar y continuar

El guardado normal ya no es solo una propuesta. El 30 de noviembre de 2026 ejecuté el juego de esta versión en Windows y lo conecté a `.\\SQLEXPRESS` usando la base aislada `NEXUS_QA_20261130`. Dentro de la partida pulsé F5; la interfaz confirmó **“Partida guardada en SQL Server”**. Volví al menú, comprobé que Continuar quedara habilitado y seleccioné la partida. El juego abrió la expedición guardada desde SQL Server. La prueba usó una base QA y no tocó la base habitual `NexusCopyDb`.

**Resultado:** guardado y recuperación desde SQL Server comprobados mediante la interfaz. El juego no ofrece almacenamiento alternativo en archivo cuando SQL Server está desconectado: informa el error y necesita que el servidor vuelva a estar disponible.

### Mejoras pendientes

- Probar recuperación después de cerrar y volver a abrir completamente la aplicación, además de la prueba menú-partida realizada.
- Agregar selección de varios perfiles; actualmente el esquema usa un solo perfil (`ProfileId=1`).
- Probar recuperación ante una interrupción durante la transacción y documentar respaldos.
- Confirmar el número de versión/build exacto del motor con `SELECT @@VERSION` antes de instalarlo en una VM.

## Misión 03 - Infrastructure Request

NEXUS es una aplicación de escritorio. El juego se ejecuta en las computadoras Windows de los jugadores; la VM solicitada alojaría SQL Server para almacenar perfiles y partidas.

| Pregunta | Solicitud preliminar para NEXUS |
|---|---|
| ¿Qué se instalaría en el servidor? | SQL Server Database Engine y la base `NexusCopyDb`. La aplicación Windows Forms se instala en cada equipo cliente. |
| ¿Qué sistema operativo y software? | Una VM con Windows Server 2022 y SQL Server 2025 Express como propuesta para la prueba. En cada cliente: Windows y .NET 10 Desktop Runtime. La versión instalada en el equipo donde hice la prueba es SQL Server Express en la instancia `SQLEXPRESS`; no registré su número de build, así que no afirmo que sea SQL Server 2025. |
| ¿Cuántos recursos? | Estimación inicial: 2 vCPU, 4 GB de RAM y 40 GB de disco para una prueba pequeña. No son valores medidos ni una asignación aprobada. |
| ¿Qué motor y versión? | La aplicación se conecta a Microsoft SQL Server usando `Microsoft.Data.SqlClient 7.1.2`. En mi equipo está disponible la instancia local SQL Server Express `SQLEXPRESS`; falta capturar `SELECT @@VERSION` para anotar su versión exacta. Para la VM se propone SQL Server 2025 Express. |
| ¿Cómo se conectarían los usuarios? | La aplicación cliente se conecta al motor SQL por TCP/IP dentro de la red institucional. Se debe abrir el puerto SQL solo para esa red. La cadena inicial usa autenticación integrada de Windows; para conexiones entre equipos hay que definir y probar cuentas con permisos mínimos, posiblemente mediante el dominio institucional. |
| ¿Qué justifica los recursos? | El servidor solo almacenará progreso de un juego y una cantidad pequeña de tablas. Dos vCPU y 4 GB permiten comenzar una prueba de pocos usuarios; 40 GB dan espacio para Windows Server, SQL, datos, registros y respaldos iniciales. Se deben medir consumos y ajustar antes de ampliar el uso. |

Esta solicitud es preliminar y depende de la autorización del docente. Microsoft documenta para SQL Server 2025 un mínimo de 6 GB de espacio disponible y recomienda al menos 4 GB de RAM para ediciones distintas de Express; los recursos propuestos son para una VM de prueba, no reemplazan la evaluación de capacidad. SQL Server 2025 Express admite bases relacionales de hasta 50 GB.

Fuentes técnicas: [requisitos de SQL Server 2025](https://learn.microsoft.com/en-us/sql/sql-server/install/hardware-and-software-requirements-for-installing-sql-server-2025), [límites de SQL Server 2025 Express](https://learn.microsoft.com/en-us/sql/sql-server/what-s-new-in-sql-server-2025), [.NET Desktop Runtime para Windows Forms](https://learn.microsoft.com/en-us/dotnet/core/install/windows).

## Estado de esta revisión

Los fragmentos se contrastaron con el código de `main`. La conexión, guardado y recuperación por SQL Server fueron probados en la base aislada indicada. La propuesta de VM aún debe ser revisada y autorizada por el docente.
