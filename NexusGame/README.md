# NEXUS — juego de plataformas

Este proyecto contiene el juego 2D que se integró en el repositorio principal `NEXUS`. En la raíz están las instrucciones para ejecutar el juego completo. Esta carpeta conserva el proyecto ejecutable, sus clases, recursos, esquema SQL y documentación técnica.

## Ejecutar desde esta carpeta

Requiere Windows, .NET 10 SDK y SQL Server. Desde `NexusGame/`:

```powershell
dotnet restore .\NexusCopia.csproj
dotnet run --project .\NexusCopia.csproj
```

En Visual Studio se puede abrir `NexusCopy.sln`.

## Guardado SQL

El perfil y la expedición se guardan en SQL Server. Por defecto se conecta a `Server=.\SQLEXPRESS;Initial Catalog=NexusCopyDb;Integrated Security=True;TrustServerCertificate=True;Connect Timeout=15`. La base y las tablas se crean desde C# cuando la cuenta de Windows tiene permisos. Para elegir otra instancia se define la variable `NEXUS_SQLSERVER_CONNECTION` antes de iniciar.

El juego no confirma el guardado si SQL Server no está disponible. `F5` guarda la expedición y `Esc` guarda y vuelve al menú.

## Carpetas

- `src/UI/`: interfaz y menú.
- `src/Game/`: simulación, combate, mazmorras y jefes.
- `src/Data/` y `src/Database/`: acceso a datos y esquema SQL Server.
- `src/Models/`: estado y progreso del jugador.
- `assets/`: cazadores, escenarios, jefes y recursos.
- `sql/`: script para inicializar manualmente la base.
- `docs/`: arquitectura y pruebas.
