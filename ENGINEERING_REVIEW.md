# ENGINEERING REVIEW - NEXUS

**Jornada 01: Engineering Review**  
**Proyecto:** NEXUS 2.0  
**Fecha:** 30 de noviembre de 2026  
**Modalidad:** Individual

Este documento revisa el código que está publicado en el repositorio de NEXUS. Separé lo que se puede comprobar leyendo el proyecto de lo que todavía necesita probarse en una computadora conectada a SQL Server.

## Misión 01 - Technical Assessment

### 1. Lógica de programación

**Ubicación:** `GameSession.cs`, método `Mover`, líneas 127-136.

```csharp
int df = fila - Mapa.Fila, dc = columna - Mapa.Columna;
if (Math.Abs(df) + Math.Abs(dc) != 1)
    return "Solo puedes avanzar a una zona adyacente.";
if (!Mapa.Mover(df, dc))
    return "El borde del sector bloquea el paso.";
Cadete.CambiarEnergia(-2);
```

Este método revisa que el jugador avance a una casilla vecina y que no salga del mapa. Si el movimiento se acepta, le resta energía. Es importante porque aplica una regla del juego antes de mostrar el resultado en pantalla.

### 2. Arreglos o colecciones

**Ubicación:** `Program.cs`, clase `Inventario`, líneas 313-329.

```csharp
public const int Capacidad = 6;
private readonly List<Objeto> _objetos = new List<Objeto>();

public bool Agregar(Objeto objeto)
{
    if (_objetos.Count >= Capacidad)
    {
        Consola.Escribir($"Inventario lleno. No puedes llevar {objeto.Nombre}.", ConsoleColor.Yellow);
        return false;
    }
    _objetos.Add(objeto);
    Consola.Escribir($"{objeto.Nombre} agregado al inventario.", ConsoleColor.Green);
    return true;
}
```

El inventario usa una lista para guardar objetos distintos y limita el espacio a seis. Esto permite agregar, consultar, usar y quitar recursos durante la exploración.

### 3. Programación orientada a objetos

**Ubicación:** `Program.cs`, clases `Personaje` y `Cadete`, líneas 45-82.

```csharp
public abstract class Personaje
{
    public abstract string Tipo { get; }
    public virtual void Reaccionar(Cadete cadete, bool fueAtacado) { }
    public abstract void Mostrar(bool completo);
}

public class Cadete : Personaje
{
    public Cadete(string nombre, int edad, int energia, int estabilidad)
        : base(Validar(nombre, edad), MAX, energia, 12)
    {
        Edad = edad;
        Inventario = new Inventario();
    }

    public override string Tipo { get { return "Cadete"; } }
}
```

`Cadete` hereda datos y comportamientos de `Personaje`. La clase base también obliga a cada tipo de personaje a definir su tipo y su reacción. Así se pueden usar personajes diferentes en los encuentros sin repetir toda la estructura.

### 4. Formularios y eventos de Windows Forms

**Ubicación:** `MainForm.cs`, línea 206.

```csharp
var cont = MenuButton("↻   CONTINUAR PARTIDA", 409, false);
cont.Click += async (_, _) => await LoadGame();
menu.Controls.Add(cont);
```

Este fragmento crea el botón para continuar. Cuando el jugador hace clic, se ejecuta la carga de la partida. Es un evento de Windows Forms conectado con una acción del juego.

### 5. Integración de C# con SQL Server

**Ubicación:** `MainForm.cs`, métodos `SaveSqlBackup` (línea 632), `LoadGame` (línea 644) y `LoadSqlSession` (línea 664). La acción de prueba se inicia desde `TestSql` (línea 552).

```csharp
using var con = await OpenGameDatabase();
await EnsureSchema(con);
using var cmd = con.CreateCommand();
cmd.CommandText="IF EXISTS (SELECT 1 FROM dbo.PartidaNexus WHERE NombreCadete=@nombre) UPDATE dbo.PartidaNexus SET Fila=@fila,Columna=@columna,Energia=@energia,Estabilidad=@estabilidad,XP=@xp,EstadoJson=@estado,FechaActualizacion=SYSUTCDATETIME() WHERE NombreCadete=@nombre ELSE INSERT dbo.PartidaNexus(NombreCadete,Fila,Columna,Energia,Estabilidad,XP,EstadoJson) VALUES(@nombre,@fila,@columna,@energia,@estabilidad,@xp,@estado);";
cmd.Parameters.AddWithValue("@nombre",_session.Cadete.Nombre);
cmd.Parameters.Add("@estado",System.Data.SqlDbType.NVarChar,-1).Value=_session.Exportar();
await cmd.ExecuteNonQueryAsync();
```

El programa usa `Microsoft.Data.SqlClient` para guardar una copia del estado de la partida. El nombre y el estado se envían como parámetros. Al continuar, el programa consulta `EstadoJson` en `dbo.PartidaNexus` y reconstruye la sesión con `GameSession.Restaurar`.

**Fuentes del código:** [GameSession.cs](https://github.com/estluismiguelyucrate-blip/NEXUS/blob/main/GameSession.cs#L127), [Program.cs](https://github.com/estluismiguelyucrate-blip/NEXUS/blob/main/Program.cs#L45), [MainForm.cs](https://github.com/estluismiguelyucrate-blip/NEXUS/blob/main/MainForm.cs#L206).

## Misión 02 - Database Assessment

### Tabla encontrada

En el código se crea una tabla llamada `dbo.PartidaNexus`. Tiene estos campos: `PartidaId`, `NombreCadete`, `Fila`, `Columna`, `Energia`, `Estabilidad`, `XP`, `EstadoJson` y `FechaActualizacion`. `NombreCadete` es único. No encontré tablas separadas para jugadores, mapas, objetos o misiones: el estado completo se guarda como JSON en una fila por nombre de cadete.

La tabla se prepara desde `EnsureSchema` en `MainForm.cs`, líneas 637-640. No encontré un script SQL de inicialización en la rama pública revisada; la aplicación contiene el SQL para crearla.

### Matriz CRUD

| Tabla | Create | Read | Update | Delete |
|---|---|---|---|---|
| `dbo.PartidaNexus` | Sí en el código: `EnsureSchema` crea la tabla si no existe. Falta verificarlo contra una instancia. | Sí en el código: `LoadGame` consulta el guardado SQL más reciente cuando corresponde. Falta probarlo conectado. | Sí en el código: `SaveSqlBackup` inserta o actualiza por `NombreCadete`. Falta probarlo conectado. | No está implementado desde la aplicación. Por ahora no hay una opción para borrar una copia SQL; no es necesaria para jugar, pero sería útil para administrar guardados. |

### Guardar y continuar

El guardado principal se hace en un archivo local dentro de `%LOCALAPPDATA%\NEXUS\savegame.json`. SQL Server es una copia opcional. El botón de continuar intenta recuperar el archivo local y, si corresponde, usa la copia SQL. Esto significa que el juego puede seguir funcionando sin instalar SQL Server.

En `MainForm.cs`, el botón **Probar y conectar** ahora ejecuta un recorrido de ida y vuelta con SQL: crea una partida con nombre temporal único, la guarda, la recupera desde la tabla, cambia energía y XP, vuelve a guardarla, comprueba los valores y elimina el registro temporal. La partida del jugador no se usa en esta prueba. El juego normal sigue guardando primero en el archivo local y sincroniza la copia SQL cuando la conexión está activa.

Para probarla sin mezclarla con partidas reales, se puede configurar en la ventana de conexión una base de prueba, por ejemplo `NEXUS_QA`, y el servidor local `.\SQLEXPRESS`. El botón prepara la base y la tabla si la cuenta tiene permisos, y muestra el resultado del recorrido.

**Estado de la ejecución real al 30 de noviembre de 2026:** la instancia `.\SQLEXPRESS` no aceptó conexiones desde este equipo; `sqlcmd` devolvió que no encontró la instancia y agotó el tiempo de conexión. Tampoco respondió LocalDB. No pude ejecutar el nuevo recorrido de la interfaz contra el servidor, así que sigue **pendiente** y no está marcado como aprobado. El registro de prueba aún no se ha creado; no se modificaron partidas existentes.

### Mejoras pendientes de base de datos

- Probar una partida completa: guardar, cerrar el juego y continuar con SQL disponible.
- Agregar una forma de elegir qué cadete o partida SQL cargar; la consulta actual toma la copia más reciente.
- Agregar una opción de borrar una partida si se necesita administrar varias.
- Revisar los permisos: el código intenta crear la base si no existe, por eso la cuenta de conexión necesita permisos de creación durante esa configuración.
- Definir respaldos y recuperación de la base para una instalación compartida.

## Misión 03 - Infrastructure Request

Esta es una solicitud inicial para una prueba pequeña en Proxmox. La versión actual es una aplicación de escritorio: el programa gráfico debe ejecutarse en las computadoras Windows de los jugadores. La máquina virtual propuesta alojaría la base de datos para las copias SQL; no alojaría la interfaz del juego.

| Pregunta | Solicitud preliminar |
|---|---|
| ¿Qué se instalaría en el servidor? | Solo SQL Server Database Engine y la base `NEXUS`. La aplicación NEXUS se instala en cada computadora cliente. |
| ¿Qué sistema operativo y software? | Una VM con Windows Server 2022 y SQL Server 2022 Express. En cada cliente: Windows y .NET 10 Desktop Runtime para abrir la aplicación WinForms. SSMS se instalaría solo en la computadora de quien administre la base, si hace falta. Son versiones propuestas para la prueba; el proyecto no fija actualmente la versión del motor SQL. |
| ¿Cuántos recursos? | 2 vCPU, 4 GB de RAM y 60 GB de disco virtual. Es una estimación inicial para pocos estudiantes y una tabla de guardados, no una medición de carga. |
| ¿Qué motor y versión? | El código usa SQL Server mediante `Microsoft.Data.SqlClient` (paquete 7.1.2). No declara una versión instalada del motor. Se propone SQL Server 2022 Express para la prueba, sujeto a aprobación del docente. |
| ¿Cómo se conectarían los usuarios? | Cada cliente Windows se conectaría por la red local de la universidad a la VM SQL usando TCP/IP. Se abriría en el firewall solo el puerto configurado para SQL Server y solo desde esa red. El código usa autenticación integrada en su cadena predeterminada; antes de desplegarlo en la red hay que crear y probar las cuentas y permisos necesarios. |
| ¿Por qué esos recursos? | NEXUS guarda partidas pequeñas en una sola tabla y el servidor sería solo para una prueba con pocos clientes. Dos procesadores virtuales y 4 GB permiten iniciar la prueba con margen básico; 60 GB dejan espacio para el sistema, SQL, registros y copias. Se debe medir el uso y ajustar si aumenta la cantidad de jugadores. |

La cifra de recursos es una recomendación inicial, no un requisito oficial de Microsoft ni una asignación ya aprobada. SQL Server Express tiene límites de edición, así que si el uso crece se debe volver a evaluar la edición y los recursos. Microsoft indica un mínimo de 6 GB disponibles para instalar SQL Server 2022, pero eso no incluye el espacio que se quiera reservar para el sistema, datos y respaldos.

**Fuentes técnicas consultadas:** [requisitos de hardware y software de SQL Server 2022](https://learn.microsoft.com/en-us/sql/sql-server/install/hardware-and-software-requirements-for-installing-sql-server-2022) y [límites y características de las ediciones de SQL Server 2022](https://learn.microsoft.com/en-us/sql/sql-server/editions-and-components-of-sql-server-2022).

## Estado de esta revisión

El documento describe la rama pública `main` que revisé el 30 de noviembre de 2026. Los fragmentos y las operaciones se identificaron en el código. La conexión y el guardado SQL contra una VM de Proxmox quedan pendientes porque esta revisión no se hizo con esa infraestructura conectada. La solicitud debe ser revisada y autorizada por el docente antes de crear la máquina virtual.

