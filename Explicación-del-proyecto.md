# Introucción

El **Tanque con cañón**, es un prototipo de un tanque móvil no holonómico y teleoperado, capaz de identificar objetivos y disparar.

El robot cuenta con unas ruedas de tipo oruga que le permiten desplazarse por terrenos con ciertas irregularidades y una mayor adherencia al suelo. 

También cuenta con un chasis robusto que integra la placa que controla el robot.

Por último, se monta una torreta móvil que gira para centrar el objetivo reconocido por la cámara. Una vez el objetivo se encuentre fijado y reconocido, el tanque diparará.

Esta wiki contiene el montaje paso a paso del robot, así como los diseños y materiales empleados para piezas, el software implementado en la placa de Arduino y las distintas funcionalidades.

-------------------------------------------------------------------------------------------------------------------------

# Materiales  y prerrequisitos
Para este proyecto se emplea como base el kit de  [Elegoo](https://www.elegoo.com/blogs/arduino-projects/elegoo-smart-robot-car-kit-v4-0-tutorial?srsltid=AfmBOoqqVAJegHqDGTlmYOZS-o3HpueyPXPFpbqMckP6IDIUXlQR1PZM) debido a la simplicidad cuando se realiza el montaje. Sin embargo, solo se utiliza la electrónica.

Este kit contiene una placa Arduino diseñada específicamente para conectar los 4 motores, servo, sensor de ultrasonidos y ESP32 con cámara integrada.
Se parte de este kit como base pero podría realizarse el montaje si combinamos todos los elementos y montamos el circuito nosotros mismos.
 
Para este proyecto se necesita:

- ELEGOO Smart Robot Car Kit V4.0 Que contiene:
  - 4 Motores DC
  - Servo motor
  - Sensor de ultrasonidos
  - Tornillos y destordnilladores para montaje de piezas
  - Batería
  - Ruedas
  - Chasis

- Impresión de piezas con impresora 3D (PLA)
- [IDE de Arduino](https://www.arduino.cc/en/software) como entorno para el código.