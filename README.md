# NEXUS

NEXUS es una aventura 2D de cazadores y mazmorras para Windows, desarrollada con C# y Windows Forms. El juego principal de este repositorio ahora es la versión de plataformas transferida desde `NEXUS_MEJORADO_AL_100`; el código anterior se conserva en la raíz como referencia.

## Iniciar el juego

Requiere Windows y .NET 10 SDK. En la carpeta del repositorio ejecuta:

```powershell
.\Iniciar-NEXUS.bat
```

También puedes abrir `NEXUS 2.0.slnx` en Visual Studio y ejecutar el proyecto `NexusCopia`. La aplicación principal está en `NexusGame/`.

## Qué incluye

- Tres cazadores con habilidades propias, tres mazmorras y jefes con ataques distintos.
- Plataformas, trampas, centinelas, fragmentos, checkpoints, puntaje, vidas y dificultad seleccionable.
- Progresión de cazador con rango, experiencia, créditos, récord y mazmorras completadas.
- Guardado y continuación en SQL Server de la expedición y el perfil; no usa archivos para reemplazar esos guardados.
- Música generada por el juego. `M` la activa o silencia.

Controles: `A/D` o flechas para moverte, `Espacio/W` para saltar, `J/X` para atacar, `F5` para guardar y `Esc` para guardar y volver al menú. En el menú, `Enter` inicia, flechas cambian la mazmorra, `C` cambia cazador y `V` cambia dificultad.

## SQL Server

La conexión inicial es `Server=.\SQLEXPRESS;Initial Catalog=NexusCopyDb;Integrated Security=True;TrustServerCertificate=True;Connect Timeout=15`. Al iniciar, NEXUS crea la base y las tablas si la cuenta de Windows tiene permisos. El perfil y las partidas se guardan exclusivamente en SQL Server.

Para usar otra instancia, define `NEXUS_SQLSERVER_CONNECTION` antes de iniciar el juego. El esquema repetible está en [NexusGame/sql/001-crear-nexuscopy.sql](NexusGame/sql/001-crear-nexuscopy.sql). La estructura técnica está descrita en [NexusGame/docs/ARQUITECTURA.md](NexusGame/docs/ARQUITECTURA.md), y los pasos de compilación en [NexusGame/docs/GUIA-CLONACION-Y-CI.md](NexusGame/docs/GUIA-CLONACION-Y-CI.md).

## Código

- `NexusGame/src/UI/`: menú de cazadores y formularios.
- `NexusGame/src/Game/`: simulación, combate, mapas y jefes.
- `NexusGame/src/Data/` y `NexusGame/src/Database/`: guardado, lectura y esquema SQL Server.
- `NexusGame/assets/`: personajes, escenarios, jefes y música.
- `MainForm.cs`, `GameSession.cs` y archivos de la raíz: versión anterior conservada como referencia.
