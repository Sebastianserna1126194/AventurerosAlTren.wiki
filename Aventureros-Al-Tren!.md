# **¡Bienvenidos a la wiki de Aventureros Al Tren!**

### Bienvenidos a la página de nuestro proyecto Ticket To Ride! (Aventureros al Tren).

Este proyecto fue realizado por:
Sebastían Serna Madrid y Diego Alejandro Vélez Velásquez

## **Introducción**
Este proyecto se nos fué asignado el 16 de mayo. El proyecto trata sobre realizar un código sobre un juego llamado Ticket To Ride (Aventureros Al Tren, en su traducción al español). Para dar contexto, Ticket To Ride es un juego de mesa donde Los jugadores coleccionan tarjetas de tren, reclaman rutas en el mapa e intentan conectar las ciudades que aparecen en sus billetes para alcanzar la victoria. Se entregan 18 vagones-- *TERMINAR*7

El código fue trabajado en su mayoría desde "C++ online", donde allí probábamos el código, los cambios, nuevas clases, métodos, etcétera, y luego se subían a Git bush. Lo hicimos, como fue dicho anteriormente, en lenguaje C++, utilizando programación orientada a objetos, dividiendo la funcionalidad en clases específicas para facilitar la estructura del código, se desarrolló en archivos separados (.h y .cpp) siguiendo los aprendizajes obtenidos del docente.
El mayor desafío y con lo que se empezó el código fue crear una representación del tablero del juego que mostrara las rutas de diferentes colores y el estado de las rutas completadas por cada jugador, además las rutas no son simples líneas rectas algunas tienen formas de L y requieren varios segmentos. 

Se dividió el código en 6 clases:
- Carta: Maneja las cartas individuales, creación y validación.
- Trayectos: Representa las rutas del tablero.
- Jugador: Gestiona la información y acciones de cada jugador.
- TableroVisual: Controla la visualización del tablero en la consola.
- JuegoTrenes: Se valida toda la lógica del juego.
- Reglas: Centraliza configuraciones y datos globales.

Inicio de Partida:
1. El sistema solicita el número de jugadores (2-4) y sus nombres.
2. Se inicializa el mazo con 72 cartas (12 de cada color).
3. Cada jugador recibe 4 cartas iniciales y 18 vagones.
4. Se crean 20 trayectos ya definidos en la rúbrica del proyecto.

Transcurso del juego:
1. En cada turno, el jugador ve el tablero actualizado con sus cartas.
2. Puede elegir entre robar cartas (seleccionando 2 de 4 cartas) o completar un trayecto.
3. Al completar un trayecto, se verifica que tenga las cartas necesarias, se restan las cartas y vagones y se marca visualmente en el tablero.
4. El juego verifica automáticamente las condiciones que finalizan la partida.

Finalización (un jugador tiene menos de 5 vagones):

1. El juego entra en modo última ronda.
2. Todos los jugadores juegan un turno final.
3. Se calculan las puntuaciones basadas en la longitud de los trayectos completados.
4. Se declara el ganador y se muestra el tablero final con todas las rutas completadas.
