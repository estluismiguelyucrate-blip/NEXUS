# NEXUS v1.0.0-rc.1

## Contenido

- Código fuente C# Windows Forms del juego en `NexusGame/`.
- Paquete ZIP para Windows x64 adjunto a este Release; requiere .NET Desktop Runtime 10 x64 y SQL Server disponible y configurado.
- Esquema SQL y documentación de compilación, configuración y arquitectura.

## Verificación efectuada para esta publicación

- `dotnet build "NEXUS 2.0.slnx" --configuration Release`: compilación completada sin errores ni advertencias en el clon limpio.
- La publicación autocontenida se compiló localmente, pero el activo adjunto es framework-dependent. Usa el .NET Desktop Runtime 10 x64; los pasos SQL pendientes se documentan en la matriz de QA.
- La documentación del repositorio registra una sesión anterior de guardado y continuación de partida desde SQL Server. Esa evidencia no equivale a una nueva prueba de cierre completo/reinicio efectuada en esta RC.

## Límites conocidos

- Siguen pendientes la verificación de reapertura de la aplicación, prueba de error con SQL detenido, rollback SQL forzado y validación en VM limpia; seguimiento en [issue #2](https://github.com/estluismiguelyucrate-blip/NEXUS/issues/2).
- Se utiliza un perfil fijo; no hay selección/múltiples perfiles.
- Para persistencia se requiere una instancia SQL Server y una cadena de conexión adecuada. Consulte el README y la guía de ejecución antes de probar.
- Esta versión es Release Candidate, no una declaración de que todos los recorridos manuales fueron aprobados.
