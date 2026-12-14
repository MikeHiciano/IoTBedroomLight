# IoTBedroomLight

Bot de Telegram en Python para controlar una salida GPIO de una Raspberry Pi y registrar acciones en SQLite. El uso original del proyecto es accionar un relé para controlar una luz.

La implementación principal es [light.py](light.py): utiliza numeración **BCM**, configura **GPIO 17** como salida y responde a mensajes de Telegram. [rpi.py](rpi.py) es una variante que responde y registra acciones, pero **no controla GPIO**.

> **Estado:** prototipo. No filtra usuarios ni chats autorizados. Antes de conectar una carga real, añade autorización, verifica la lógica de tu relé y define un estado seguro de salida. Las pruebas de esta revisión utilizaron GPIO y Telegram simulados.

## Funcionalidades

- Teclado de Telegram con botones `On` y `Off`.
- Salida HIGH o LOW en GPIO 17 mediante la versión principal.
- Registro local de inicio, solicitud de teclado y órdenes On/Off.
- Tres ciclos de encendido y apagado mediante el comando literal `/toogle`.
- Consulta del registro desde consola con `checkdb.py`.
- Consulta del historial por Telegram únicamente en la variante `rpi.py`.

## Archivos

| Archivo | Función |
| --- | --- |
| `light.py` | Bot principal con GPIO 17, SQLite y comando `/toogle` |
| `rpi.py` | Variante sin GPIO, con comando `/readdb` |
| `checkdb.py` | Imprime todas las filas de la tabla `registro` |
| `start.sh` | Ejecuta `python light.py` dentro de un bucle infinito |
| `README.md` | Configuración, uso y análisis del proyecto |

El árbol revisado no incluye dependencias fijadas, pruebas automatizadas, esquema de cableado, archivo de servicio ni configuración de integración continua.

## Requisitos

Para `light.py`:

- Raspberry Pi con un sistema compatible con `RPi.GPIO`.
- Python y acceso a los GPIO del equipo.
- Un bot de Telegram y su token.
- Conectividad con Telegram.
- Un relé o circuito de prueba compatible con la salida de la Raspberry Pi.

`rpi.py` y `checkdb.py` no requieren GPIO. La variante del bot sigue necesitando Telegram para uso real.

| Importación | Dependencia |
| --- | --- |
| `telepot`, `telepot.namedtuple` | Paquete `telepot` |
| `RPi.GPIO` | Paquete `RPi.GPIO`, solo para `light.py` |
| `sqlite3`, `time`, `datetime` | Biblioteca estándar de Python |

No hay versiones declaradas. Durante la revisión se validó la sintaxis con Python 3.14.4; esto no demuestra compatibilidad de telepot o RPi.GPIO con esa versión ni con un modelo específico de Raspberry Pi.

## Instalación

```bash
git clone https://github.com/MikeHiciano/IoTBedroomLight.git
cd IoTBedroomLight
python3 -m venv .venv
source .venv/bin/activate
```

Como punto de partida para reproducir el entorno de la versión principal:

```bash
python3 -m pip install telepot RPi.GPIO
```

Para la variante sin GPIO, solicita únicamente `telepot`:

```bash
python3 -m pip install telepot
```

Estas instalaciones se derivan de las importaciones; no se ejecutaron durante la revisión. La disponibilidad del controlador GPIO y sus permisos deben verificarse en el equipo de destino.

### Configurar el bot

En el archivo que vayas a ejecutar, sustituye el argumento vacío de:

```python
bot = telepot.Bot('')
```

por el token de tu bot. Ambos archivos tienen su propia inicialización; modificar uno no configura el otro.

**No publiques el token en Git.** La implementación actual lo recibe directamente en el código. Como mejora, conviene leerlo desde una variable de entorno; el código revisado no implementa esa lectura y exportar una variable por sí solo no lo configura.

### GPIO y relé

El código principal ejecuta:

```python
GPIO.setmode(GPIO.BCM)
GPIO.setup(17, GPIO.OUT)
```

`17` identifica el canal BCM, no el número físico del conector. El proyecto no documenta el modelo de relé, tensión, alimentación, contactos ni cableado completo.

La orden `On` escribe HIGH y `Off` escribe LOW. El efecto físico depende de si el módulo es activo en alto o en bajo; los textos del bot no verifican que una luz se haya encendido realmente. Realiza primero una prueba de baja tensión y no conectes una carga de red basándote únicamente en estos scripts.

## Ejecución

Desde la raíz del proyecto y con el entorno activado:

```bash
python3 light.py
```

El programa crea la tabla si no existe, imprime `Listening ...` y comienza a recibir mensajes con `bot.message_loop(..., run_forever=True)`.

Para la variante sin control físico:

```bash
python3 rpi.py
```

Ejecuta una sola variante por token a la vez para evitar que compitan por recibir mensajes.

### Comandos

Los textos se comparan literalmente y distinguen mayúsculas.

| Mensaje | `light.py` | `rpi.py` |
| --- | --- | --- |
| `/start` | Registra `Start` y envía bienvenida | Igual |
| `/key` | Registra `Start Key` y muestra botones On/Off | Igual |
| `On` | Registra `Turn on`, escribe HIGH y confirma | Registra y confirma; sin GPIO |
| `Off` | Registra `Turn Off`, escribe LOW y confirma | Registra y confirma; sin GPIO |
| `/toogle` | Tres ciclos HIGH/LOW de 0,3 s por estado; termina LOW | Sin acción |
| `/readdb` | Sin acción | Envía todas las filas del registro al chat solicitante |

El comando implementado es `/toogle`, con esa escritura; `/toggle` no se reconoce. Los textos desconocidos y los mensajes no textuales no realizan acciones.

En `light.py`, On y Off añaden una espera de cinco segundos dentro del callback después de enviar la confirmación. `/toogle` espera aproximadamente 1,8 segundos en total, no registra la acción ni envía confirmación.

## Registro SQLite

Ambos bots abren:

```python
sqlite3.connect('registry.db', check_same_thread=False)
```

La ruta es relativa al directorio de ejecución. Ejecutar desde otra carpeta crea o utiliza otra base de datos.

Esquema creado por `create_table()`:

```sql
CREATE TABLE IF NOT EXISTS registro(
    numero INTEGER PRIMARY KEY,
    user TEXT,
    accion TEXT,
    fecha TEXT
);
```

| Columna | Contenido |
| --- | --- |
| `numero` | Identificador asignado por SQLite al insertar |
| `user` | ID del chat recibido por Telegram, no nombre de usuario |
| `accion` | Texto de acción definido por el bot |
| `fecha` | Hora local del equipo con formato `%y-%m-%d %H:%M:%S` |

Las inserciones usan parámetros SQL y confirman cada operación con `commit()`. La fecha tiene año de dos dígitos y no incluye zona horaria.

El registro se inserta **antes** de cambiar el GPIO y enviar la confirmación. Por tanto, una fila registra una orden recibida, no demuestra que la salida o la luz hayan cambiado correctamente.

Para consultar desde consola:

```bash
python3 checkdb.py
```

El script imprime tuplas con todas las columnas. No crea la tabla: debe ejecutarse después de que uno de los bots haya inicializado esa misma base. Si se abre una base nueva sin `registro`, la consulta falla.

## Script de arranque

```bash
bash start.sh
```

El script repite `python light.py` mientras siga activo. Depende del comando `python` disponible en el entorno y de estar situado en la carpeta del repositorio.

Si el bot termina o falla, se vuelve a ejecutar inmediatamente: no hay pausa, límite de intentos ni registro de errores propio. Un fallo persistente puede generar un bucle rápido de reinicios.

El encabezado de estilo SysV init no instala un servicio ni configura arranque automático. Para una instalación estable se necesita una configuración de servicio explícita con directorio, intérprete y política de reinicio definidos.

## Limitaciones detectadas

### Acceso y privacidad

- No hay lista de chats o usuarios permitidos. Cualquier chat que pueda enviar mensajes al bot puede solicitar cambios en `light.py`.
- `rpi.py` permite a cualquier chat consultar todas las filas mediante `/readdb`, sin filtrar por propietario.
- El token debe introducirse en el código actual y podría quedar expuesto si se confirma en Git.
- Los IDs de chat y las acciones quedan almacenados localmente; no hay política de retención ni controles adicionales sobre el archivo.

### Funcionamiento y mantenimiento

- El token está vacío en ambos bots; deben configurarse antes del uso real.
- No hay manejo explícito de errores de Telegram, GPIO o SQLite.
- Se comparte una conexión y un cursor con `check_same_thread=False`; esto desactiva una comprobación de SQLite, pero no implementa sincronización para un posible acceso concurrente.
- No se cierra la conexión ni se ejecuta `GPIO.cleanup()` de forma explícita al terminar.
- No se configura un valor inicial explícito ni una política de apagado seguro para GPIO 17.
- Las pausas se realizan dentro del callback y retrasan su finalización.
- `read_db()` envía cada fila como una tupla, sin formato de mensaje, filtros ni paginación. El comportamiento del envío real no se validó.
- `light.py` define `read_db()`, pero no tiene un comando que la invoque.
- Los módulos abren SQLite al importarse y `light.py` configura GPIO también durante la importación.
- Las variantes duplican lógica y ofrecen funciones distintas, lo que puede llevar a ejecutar el archivo equivocado.

## Verificación realizada

Revisión del **13 de diciembre de 2026**, sobre `master`, commit [99bd58326afb7ef9089a035e3f5d0e895bcdd95f](https://github.com/MikeHiciano/IoTBedroomLight/commit/99bd58326afb7ef9089a035e3f5d0e895bcdd95f).

| Comprobación | Resultado |
| --- | --- |
| Lectura de los cinco archivos originales | Completada |
| Sintaxis de los tres scripts con el parser de Python 3.14.4 | Correcta |
| Sintaxis de `start.sh` con `bash -n` | Correcta |
| /start, /key, On y Off con Telegram/GPIO simulados | Respuestas, teclado y acciones esperadas |
| Persistencia SQLite en una base temporal real | Cuatro acciones principales registradas |
| /toogle | Tres ciclos HIGH/LOW, estado final LOW y sin fila adicional |
| Texto `on` y comando `/toggle` | Sin acción |
| Orden On desde otro chat | Aceptada sin autorización |
| /readdb desde otro chat en `rpi.py` | Entrega todas las filas como tuplas |
| Ejecución de `checkdb.py` sobre el registro temporal | Lectura correcta |

Los dobles de prueba sustituyeron telepot y RPi.GPIO; las pausas se omitieron y se utilizó SQLite real en un directorio temporal. No hubo mensajes externos ni cambios en GPIO físicos.

No se ejecutó el bucle infinito de arranque. Quedan pendientes la instalación de dependencias, conexión a Telegram, compatibilidad con la Raspberry Pi, comportamiento del relé, concurrencia y recuperación tras fallos en un entorno real.

## Mejoras sugeridas

Prioriza autorización por chat/usuario, lectura del token desde un secreto de entorno, estado inicial y cierre seguro del GPIO, y manejo de errores. Después, unifica las variantes, evita pausas bloqueantes, protege el acceso a SQLite, mejora el formato del historial y añade pruebas y versiones de dependencias.

## Licencia

No se encontró un archivo de licencia en el árbol revisado. El carácter público del repositorio no define por sí solo permisos de reutilización o redistribución; consulta al propietario.
