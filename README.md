# Proyectos
Mis primeros proyectos de programación y P.O.O


**1. Adivina el número (días 1-4)**
El programa piensa un número entre 1 y 100 y tú lo adivinas con pistas ("más alto", "más bajo"). Al final muestra los intentos que has necesitado.

Usas: Random, do-while, if / else if, Scanner, funciones.
Retos: límite de intentos, niveles de dificultad con switch, volver a jugar.
🔎 Nada nuevo. Es el calentamiento.

**2. Cajero automático (días 5-9)**
Menú con consultar saldo, ingresar y retirar, con PIN de 3 intentos y validación de que no retiras más de lo que tienes.

Usas: do-while + switch (igual que en tus apuntes), double, funciones que reciben y devuelven el saldo.
Reto: guardar los últimos 5 movimientos en un array.
🔎 Investiga: cómo comparar un String (el PIN) con .equals() y no con ==.

**3. Estadísticas de notas (días 10-14)**
Pides las notas de N alumnos y calculas la media, la máxima, la mínima, cuántos aprueban y cuántos suspenden.

Usas: arrays, for, for-each, mayor y menor con posición (como en tus apuntes).
Retos: ordenar las notas y mostrar la clasificación con el if / else if de calificaciones.
🔎 Investiga: el algoritmo de ordenación burbuja (y Arrays.sort() como atajo) y los arrays de String para los nombres.

**4. Tres en raya (días 15-20)**
Dos jugadores por turnos en un tablero 3x3, con detección de ganador y empate.

Usas: matrices, bucles anidados, do-while, funciones (mostrarTablero, hayGanador...).
Retos: tablero de tamaño variable o jugar contra el ordenador con Random.
🔎 Investiga: matrices de char ('X', 'O') y cómo comparar caracteres. Es muy parecido a lo que ya sabes.

**5. Inventario de una tienda con arrays paralelos (días 21-26)**
Menú para añadir producto, buscar por nombre, mostrar todos, vender (restar stock) y eliminar. Usas tres arrays a la vez: String[] nombres, int[] stock y double[] precios, donde la misma posición es el mismo producto.

Usas: todo lo anterior. Para eliminar, desplazas elementos, igual que en tu ejercicio de desplazar.
🔎 Investiga: .equalsIgnoreCase() para buscar sin importar mayúsculas y cómo llevar un contador de "productos actuales" cuando el array tiene tamaño fijo.
Este proyecto te hará notar un problema: un array no puede crecer. Eso lleva al siguiente.

**6. El mismo inventario con ArrayList y una clase (días 27-31)**
Rehaces el proyecto 5, pero ahora creas una clase Producto (nombre, stock, precio) y guardas los productos en un ArrayList<Producto>.

🔎 Investiga: clases y objetos (atributos, constructor, getters) y ArrayList (add, get, remove, size). Tus apuntes ya mencionan ArrayList como solución al tamaño fijo.
Este es el puente hacia el backend: a partir de aquí viene la POO, ficheros, bases de datos y SQL.
