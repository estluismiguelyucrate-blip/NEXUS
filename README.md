# NEXUS

NEXUS es una aventura 2D de cazadores y mazmorras para Windows, desarrollada con C# y Windows Forms. El juego principal de este repositorio ahora es la versión de plataformas transferida desde `NEXUS_MEJORADO_AL_100`. El código anterior se conserva en la raíz como referencia; el proyecto principal está en `NexusGame/`.

## Ejecutar

Requisitos: Windows, .NET 10 SDK y SQL Server. La solución principal es `NEXUS 2.0.slnx`.

```powershell
git clone https://github.com/estluismiguelyucrate-blip/NEXUS.git
cd NEXUS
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

La conexión inicial es `Server=.\\SQLEXPRESS;Initial Catalog=NexusCopyDb;Integrated Security=True;TrustServerCertificate=True;Connect Timeout=15`. Al iniciar, NEXUS crea la base y las tablas si la cuenta de Windows tiene permisos. El perfil y las partidas se guardan exclusivamente en SQL Server.

Para usar otra instancia, define `NEXUS_SQLSERVER_CONNECTION` antes de iniciar el juego. El esquema está en [NexusGame/sql/001-crear-nexuscopy.sql](NexusGame/sql/001-crear-nexuscopy.sql).

## Documentación y revisión

- [ENGINEERING_REVIEW.md](ENGINEERING_REVIEW.md): fragmentos de código, análisis CRUD de SQL Server y solicitud preliminar de infraestructura.
- [Pruebas y verificación](NexusGame/docs/PRUEBAS.md): resultados observados de guardado y continuación en SQL Server, junto con los casos pendientes.
- [Arquitectura](NexusGame/docs/ARQUITECTURA.md) y [guía de compilación](NexusGame/docs/GUIA-CLONACION-Y-CI.md).
- [Notas de versión RC1](docs/RELEASE_NOTES_v1.0.0-rc.1.md) y [seguimiento de QA pendiente](https://github.com/estluismiguelyucrate-blip/NEXUS/issues/2).
- [Notas de versión RC2](docs/RELEASE_NOTES_v1.0.0-rc.2.md), [verificador SQL](tests/ManualSqlVerification/README.md) y ejecución registrada del 6 de diciembre.

## Código

- `NexusGame/src/UI/`: menú de cazadores y formularios.
- `NexusGame/src/Game/`: simulación, combate, mapas y jefes.
- `NexusGame/src/Data/` y `NexusGame/src/Database/`: guardado, lectura y esquema SQL Server.
- `NexusGame/assets/`: personajes, escenarios, jefes y música.
- `MainForm.cs`, `GameSession.cs` y archivos de la raíz: versión anterior conservada como referencia.
