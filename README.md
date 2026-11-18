# Proyectos
Mis primeros proyectos de programación y P.O.O


**1. Gestor de tareas por consola (semana 1)**

Un menú donde añades, listas, marcas como hecha y borras tareas.

- Aprendes: clases y objetos (POO), `ArrayList`, `Scanner`, organizar código en métodos.
- Reto extra: prioridades y filtrar por estado.

**2. Agenda de contactos con ficheros (semana 2)**

Lo mismo que el anterior, pero los datos se guardan en un archivo (CSV o texto) y siguen ahí al cerrar el programa.

- Aprendes: lectura y escritura de ficheros, excepciones (`try/catch`), y por qué hace falta persistir datos. Esto te hará entender para qué sirven las bases de datos.

**3. Control de gastos personales (semana 3)**

Registras gastos con categoría y fecha, y el programa calcula totales por categoría y por mes.

- Aprendes: `HashMap`, herencia e interfaces, `LocalDate`, y un poco de `streams`.

**4. Mini tienda o inventario con arquitectura por capas (semana 4)**

Productos, stock y ventas, pero separando el código en `modelo`, `servicio` y `repositorio`.

- Aprendes: así se estructura un backend real. Si algún día cambias el fichero por una base de datos, solo tocarás la capa de repositorio.

**5. Consumir una API pública (semana 5)**

Un programa que consulta una API gratuita (el tiempo, cotizaciones, datos de países...) con `HttpClient` y muestra los datos procesados.

- Aprendes: qué es HTTP, qué es JSON y cómo hablan entre sí los programas (usa Jackson o Gson para parsearlo).

**6. Tu propia API REST (semana 6)**

Conviertes el proyecto 4 (o el 1) en una API con endpoints (`GET /productos`, `POST /productos`...). Para empezar, usa **Javalin** o **Spring Boot**; Javalin es mucho más simple, Spring Boot es lo que más se usa en el mundo laboral. Los datos pueden seguir en memoria o en fichero.
