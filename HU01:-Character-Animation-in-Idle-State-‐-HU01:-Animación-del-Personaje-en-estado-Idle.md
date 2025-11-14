**Objective** (Objetivo):

Implement the character's animation when at rest, differentiating between right and left and ensuring optimal performance.
Implementar la animación del personaje cuando está en reposo, diferenciando derecha/izquierda y asegurando rendimiento óptimo.

**Architecture used** (Arquitectura usada)

* State pattern for handling animations. Patrón State para manejar animaciones.
* ImageCache for loading images only once. ImageCache para cargar imágenes una sola vez.
* Player as the central template that delegates to states. Player como clase central que delega en estados.
* Independence between logic, animation, and resources. Independencia entre lógica, animación y recursos.

**Classes inovlved** (Clases involucradas)

* Player
* IAnimationState (interface)
* PlayerIdleState
* ImageCache
* Time

**Diagram Class** (Diagrama de clases)
<img width="1006" height="585" alt="Diagrama_clases_HU01" src="https://github.com/user-attachments/assets/76ba51e8-d27c-4cbd-9313-4190610f0c9f" />

**State Machine Animation** (Máquina de estados de la animación)

<img width="120" height="277" alt="SateMachine_HU01" src="https://github.com/user-attachments/assets/ea694aea-46af-460b-8db4-e545e8f2bdf5" />

**Acceptance criteria met** (Criterios de aceptación cumplidos)

* Idle animation functioning correctly. Animación Idle funcionando correctamente.
* Left/right differentiation. Diferenciación izquierda/derecha.
* Delta time applied. Delta Time aplicado.
* Images loaded only once. Imágenes cargadas una sola vez.
* Scalable design for future states (walk, jump...). Diseño escalable para futuros estados (walk, jump...).

**Tests performed** (Pruebas realizadas)

* Visual verification of smooth animation. Verificación visual de animación fluida.
* Verification that images do not reload (only once). Comprobación de que las imágenes no se recargan (solo una vez).
* Testing with various frame rates. Testeo con varias velocidades de frameDuration.

**Future work** (Trabajo futuro)
* Add smooth transitions between states. Agregar transición suave entre estados.
* Add walk/jump animations using the same architecture. Añadir animaciones walk/jump usando misma arquitectura.
