# Ejecución del verificador SQL - 6 de diciembre de 2026

```text
PASS | SQL-SETUP | Instancia .\SQLEXPRESS; base aislada NexusCopyDb_ManualVerification_20261206_1; schema creado por ProgressStore.
PASS | PROFILE-01 | SQL Server rechazó ProfileId=2; el esquema limita el perfil al id 1.
PASS | SAVE-ATOMIC-01 | La PK duplicada falló durante la inserción hija; encabezado y colecciones anteriores se conservaron.
PASS | LOAD-CONSISTENT-01 | La lectura esperó el commit y devolvió Score=200 con ambos fragmentos nuevos.
PASS | DELETE-01 / SQL-ERR-02 | Falló el trigger después del DELETE principal; rollback conservó encabezado y colecciones.
PASS | REWARD-OVERFLOW-01 | Score y fragmentos en int.MaxValue no desbordaron XP, créditos ni récord.
PASS | MEMORY-ROLLBACK-01 | Trigger rechazó el UPDATE; memoria y fila SQL mantienen XP, créditos, victorias y récord previos.
PASS | SQL-ERR-01 | La instancia inaccesible produjo el error documentado y SqlAvailable quedó en false.
SUMMARY | 8/8 passed
```
