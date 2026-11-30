# Pruebas y verificación de NEXUS

Este registro corresponde al juego gráfico que está en `main`, dentro de `NexusGame/`. Los resultados siguientes distinguen la comprobación del código de las pruebas manuales que sí se ejecutaron.

## Prueba manual de SQL Server

**Fecha:** 30 de noviembre de 2026  
**Motor probado:** instancia local SQL Server Express `.\\SQLEXPRESS`  
**Base aislada:** `NEXUS_QA_20261130`  
**Flujo:** iniciar el juego, comenzar una mazmorra, guardar con F5, volver al menú y seleccionar **Continuar**.

| Paso | Resultado observado |
|---|---|
| Abrir la aplicación y cargar el perfil desde SQL Server | La aplicación abrió el menú con SQL conectado. |
| Guardar durante la expedición con F5 | La interfaz confirmó: “Partida guardada en SQL Server. Puedes continuar desde el menú.” |
| Volver al menú | La opción **Continuar** quedó disponible. |
| Elegir **Continuar** | Se abrió la expedición recuperada desde SQL Server. |

La prueba se hizo con una base QA separada; no se usó ni modificó la base habitual `NexusCopyDb`. Confirma el flujo de guardado y recuperación desde la interfaz, pero no sustituye una prueba de despliegue en una VM de Proxmox. El código de guardado usa transacciones en `ProgressStore.SaveExpedition()`; el código de borrado también agrupa las eliminaciones relacionadas en una transacción. No se realizó una prueba de fallo forzado para demostrar la reversión de ambas operaciones.

## Matriz de verificación

| ID | Caso | Estado |
|---|---|---|
| BUILD-01 | Restaurar y compilar la solución principal `NEXUS 2.0.slnx` en Release | Aprobado en el equipo local. |
| BUILD-02 | Compilar el proyecto de referencia `NEXUS 2.0.csproj` | Aprobado en el equipo local. |
| PUBLISH-01 | Publicar `NexusGame/NexusCopia.csproj` autocontenido para Windows x64 | Aprobado en el equipo local. |
| SQL-01 | Guardar una expedición desde la interfaz en la base QA de SQL Server | Aprobado; se mostró la confirmación de guardado. |
| SQL-02 | Volver al menú y continuar la expedición desde SQL Server | Aprobado; se abrió la partida recuperada. |
| SQL-03 | Apagar el servidor e intentar continuar | Pendiente de repetir como caso de error controlado. |
| SQL-04 | Interrumpir una transacción para comprobar reversión automática | Pendiente. |
| VM-01 | Desplegar la base en una máquina virtual Proxmox y conectarse desde otro equipo | Pendiente de aprobación y disponibilidad de infraestructura. |
| REOPEN-01 | Cerrar completamente el juego y comprobar la partida después de iniciar de nuevo | Pendiente; la prueba realizada volvió al menú y usó Continuar. |

Las compilaciones mostraron una advertencia de NuGet al no poder consultar el servicio de vulnerabilidades, pero la restauración, compilación y publicación finalizaron correctamente. El resultado se debe repetir en GitHub Actions después del cambio publicado.

## Repetir la prueba de guardado

1. Asegúrate de que el servicio **SQL Server (SQLEXPRESS)** esté iniciado.
2. Clona el repositorio y abre `NEXUS 2.0.slnx` en Visual Studio, o ejecuta `Iniciar-NEXUS.bat`.
3. Si vas a usar una base separada para QA, define `NEXUS_SQLSERVER_CONNECTION` con una cadena de conexión que apunte a esa base y permisos para crear el esquema.
4. Inicia una mazmorra, pulsa F5, vuelve al menú con Esc y elige **Continuar**.
5. Comprueba que el mensaje confirme el guardado y que la partida recuperada abra el nivel.

El juego usa SQL Server como persistencia y no guarda una copia local si SQL no está disponible. La configuración predeterminada es `Server=.\\SQLEXPRESS;Initial Catalog=NexusCopyDb;Integrated Security=True;TrustServerCertificate=True;Connect Timeout=15`.
