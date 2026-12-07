# NEXUS v1.0.0-rc.2

## Contenido

- Juego Windows Forms x64 publicado desde el commit de esta versión.
- `NEXUS-Windows-v1.0.0-rc.2.zip`: paquete framework-dependent. Requiere .NET Desktop Runtime 10 x64 y SQL Server configurado.
- Código fuente, esquema SQL, guía de clonación y verificador aislado de SQL.

## Cambio funcional

`ProgressStore.Complete()` ahora calcula las recompensas con `long`, limita XP/créditos y sus acumulados a `int.MaxValue`, y devuelve el aumento que realmente se agregó. Un caso con puntaje y fragmentos en el máximo entero comprueba que no aparecen valores negativos por desbordamiento.

## Comprobaciones de esta versión

- `dotnet build "NEXUS 2.0.slnx" --configuration Release`: 0 advertencias, 0 errores.
- `dotnet run --project tests/ManualSqlVerification/ManualSqlVerification.csproj --configuration Release`: 8/8 comprobaciones SQL aprobadas en una base temporal.
- Guardado F5, cierre/reinicio del proceso y continuación comprobados aparte con `NEXUS_QA_20261206`.
- La rama `testing-debugging` contiene el informe y el harness; el resultado quedó integrado en `main`.

## Límites

La prueba de despliegue en VM Proxmox sigue pendiente. El guardado continúa limitado a `ProfileId = 1`. El paquete requiere .NET Desktop Runtime 10 x64; no es autónomo.
