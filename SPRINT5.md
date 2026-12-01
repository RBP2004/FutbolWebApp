# Sprint 5 - JugadorPosicion

Implementación de la relación entre jugadores y posiciones en DataFlex 2025.

## Funcionalidades

1. En `ZoomJugador.wo` aparece el botón **Editar posiciones** y, debajo, una lista con las posiciones que tiene asignadas el jugador.
2. El botón abre `SelectJugadorPosicion.wo` y conserva el jugador seleccionado.
3. La nueva vista muestra todas las posiciones disponibles y las posiciones ya asignadas.
4. Se puede añadir una posición (sin duplicarla) o quitar una relación existente sin borrar el jugador ni la posición del catálogo.

La vista nueva se incluye desde `ZoomJugador.wo`. No hace falta modificar `WebApp.src` ni su configuración de cifrado.

La tabla de unión `jugadorposicion` ya está definida en el proyecto con índices y claves foráneas. No hay que ejecutar cambios de esquema SQL.

## Comprobación en DataFlex Studio 2025

1. Abrir **FutbolWebApp.sws** desde esta rama y recompilar **WebApp.src**.
2. Abrir **Jugador**, seleccionar uno que ya exista y entrar en **Editar posiciones**.
3. Elegir una posición de la primera lista y pulsar **Añadir posición seleccionada**.
4. Comprobar que aparece en la segunda lista. Intentar añadirla otra vez y verificar el aviso de duplicado.
5. Seleccionarla en la segunda lista, pulsar **Quitar posición seleccionada** y comprobar que desaparece de esa lista, pero sigue en el catálogo.
6. Volver a la ficha del jugador y verificar que la lista inferior refleja las posiciones actuales.

> La compilación y prueba con MySQL/ODBC deben realizarse en Windows, con DataFlex Studio y la base de datos configurados. Este cambio no modifica las tablas existentes.
