# Verificación de SQL en una base temporal

Desde la raíz del repositorio, ejecuta:

```powershell
dotnet run --project NexusGame/tests/ManualSqlVerification/ManualSqlVerification.csproj --configuration Release
```

El verificador usa la instancia local `.SQLEXPRESS` con autenticación integrada. Crea una base de QA cuyo nombre incluye la fecha del código, crea el esquema a través de `ProgressStore` y al finalizar elimina exclusivamente esa base temporal. Si ya existe, se detiene sin modificarla. No ejecutes este verificador contra una base de producción. El flujo inyecta errores con triggers de prueba para revisar rollback de SQL y reversión de memoria. `--disconnect` prueba la ruta de conexión caída de forma aislada.