# 🌟 DREAM CASE 🌟

# 👻 Proyecto Juego de Escape Refactorizado

Este proyecto es una implementación en **Java** de un juego de escape (similar a un laberinto o *shooter* de tablero basado en la información previa de **Batalla Naval** y la descripción del juego de escape) refactorizado para aplicar rigurosamente la arquitectura **Modelo-Vista-Controlador (MVC)** y varios **Patrones de Diseño** esenciales.

## 🎯 Objetivo y Contexto del Juego

El juego consiste en un personaje que debe navegar a través de un tablero (matriz N x N), evitando colisionar con enemigos errantes (fantasmas) para alcanzar una meta (puerta de salida). El personaje puede moverse hacia arriba, abajo, izquierda o derecha siempre que no salga de los límites de la matriz ni colisione con un enemigo.

  * **Tecnología:** Java y Java Swing para la interfaz gráfica.
  * **Mecánica Central:** Movimiento del personaje controlado por el jugador (teclado) y movimiento aleatorio/predeterminado de los enemigos.
  * **Dificultad:** El juego incluye **5 niveles** con una dificultad progresiva (aumento en la cantidad o velocidad de los enemigos).

-----

## 🏗️ Arquitectura y Patrones de Diseño

El diseño de este proyecto se basa en la **separación de responsabilidades** para garantizar la mantenibilidad, escalabilidad y flexibilidad del código, utilizando la arquitectura **MVC** y los siguientes patrones:

| Patrón de Diseño | Propósito | Clase(s) Clave |
| :--- | :--- | :--- |
| **Modelo-Vista-Controlador (MVC)** | Arquitectura fundamental que divide el juego en lógica, presentación y manejo de entrada. | `GameModel`, `GameView`, `GameController` |
| **State (Estado)** | Permite que el juego cambie su comportamiento interno (ej. qué sucede al presionar una tecla) según su estado actual. | `GameState`, `PlayingState`, `PausedState`, etc. |
| **Observer (Observador)** | Desacopla la lógica del juego (`GameModel`) de la interfaz gráfica (`GameView`), asegurando que la vista se actualice automáticamente ante cambios en el modelo. | `GameSubject`, `GameObserver`, `GameView` |
| **Singleton** | Asegura que solo exista una instancia de un gestor crucial para el estado global del juego (puntuación, configuración, etc.). | `GameManager` |
| **Factory (Fábrica)** | Centraliza la lógica de creación de objetos complejos (`Enemy`), permitiendo introducir nuevos tipos de enemigos sin modificar el código que los consume. | `EnemyFactory`, `Enemy` |

-----

## 📁 Estructura del Proyecto

La estructura de carpetas sigue las convenciones de paquetes de Java y organiza el código por su rol arquitectónico o patrón de diseño.

```
proyecto-juego/
│
├── src/
│   └── juego/
│       ├── main/             <-- Punto de entrada y Hilo Principal
│       ├── patterns/         <-- Implementaciones de Patrones (Singleton, Observer, State, Factory)
│       ├── mvc/              <-- Implementación de la Arquitectura MVC
│       └── legacy/           <-- Código original o clases de referencia (opcional)
│
└── images/                   <-- Recursos gráficos (imágenes, sprites, etc.)
```

### 🧠 Clases y Responsabilidades Clave

| Clase | Patrón | Responsabilidad |
| :--- | :--- | :--- |
| **`GameModel`** | MVC / Subject / Context | Mantiene el estado del juego (posición del jugador, enemigos, nivel) y la lógica de colisiones. |
| **`GameView`** | MVC / Observer | Responsable de dibujar los elementos del juego y la interfaz de usuario (Java Swing). |
| **`GameController`** | MVC | Captura la entrada del usuario (teclado) y delega la actualización de estado al `GameModel`. |
| **`GameManager`** | Singleton | Control de puntuación global, gestión del estado actual del juego. |
| **`EnemyFactory`** | Factory | Crea listas de enemigos adecuadas para el nivel actual. |

-----

## ▶️ Cómo Ejecutar el Proyecto

1.  **Importar el Proyecto:** Importa el directorio raíz (`proyecto-juego`) como un Proyecto Java existente en tu IDE (Eclipse/IntelliJ/NetBeans).
2.  **Ejecutar:** Ejecuta la clase **`juego.main.JuegoRefactorizado.java`** (`Run As` → `Java Application`).

### Controles del Juego

| Tecla | Acción |
| :--- | :--- |
| **Flechas (Arriba/Abajo/Izq/Der)** | Mover el personaje principal. |
| **P** (Asumido) | Pausar/Reanudar el juego (controlado por `PausedState`). |

-----

## 👥 Autores

Este proyecto ha sido desarrollado por los siguientes colaboradores como parte de un trabajo académico en Estructura de Datos y Patrones de Diseño:

  * **Mazziel Joshebeth Delgado Chaoque**
  * **Jorman Herrera Hancco**
  * **Oscar Leon**
    
🎥 Demostración del Proyecto
Para ver la arquitectura en acción y la implementación de los patrones de diseño, puedes revisar la demostración en video.

En el siguiente video, se muestra el proceso de compilación del proyecto en el entorno de Eclipse y se realiza una ejecución de prueba para demostrar el flujo de estados (Playing, Paused, Game Over), la respuesta a la entrada del jugador (Controlador), y cómo la interfaz (Vista) se actualiza de forma automática gracias al patrón Observer.

### 🔗 Enlace al Video
https://drive.google.com/file/d/1XkV6H9SX4guiBC8KUJU6U6INsu8om2RD/view?usp=drivesdk
