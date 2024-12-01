Se pueden encontrar **dos** principales funcionalidades para este tanque inteligente:

## 1. Seguimiento de Persona con Cámara
La primera funcionalidad permite que la cámara, montada sobre un servo en el coche, detecte y siga a una persona. Esto se logra mediante:

- **Detección de personas** utilizando un modelo de inteligencia artificial en el ESP32 que analiza imágenes en tiempo real.
- **Movimiento automático de la cámara**: Los servos controlan la orientación de la cámara para que la persona permanezca centrada en la imagen.
- **Filtro de confianza**: La cámara solo se moverá si la detección tiene una confianza mayor al 80%.
- **Ajustes suaves**: El movimiento de los servos es gradual para asegurar una experiencia fluida y precisa.

---

## 2. Teleoperación con Control Remoto
La segunda funcionalidad permite controlar el movimiento del coche inteligente a través de un mando a distancia. Esto incluye:

- **Control manual de dirección**: Mover el coche hacia adelante, atrás, izquierda y derecha mediante comandos enviados desde un mando.
- **Gestión precisa de velocidad**: Ajustar la velocidad del coche para un control más fino.
- **Respuesta en tiempo real**: Los comandos enviados se procesan rápidamente para garantizar una experiencia de control fluida.
- **Interfaz amigable**: El mando ofrece una interfaz sencilla para facilitar la operación del coche.



---

## Cómo Usar

### Seguimiento de Persona
1. Enciende el coche inteligente.
2. La cámara comenzará a detectar personas y ajustará su orientación automáticamente.
3. Asegúrate de que la persona esté visible para la cámara.

### Teleoperación
1. Conecta el mando al coche inteligente.
2. Usa los botones del mando para controlar la dirección y velocidad del coche.
3. Cambia entre los modos de teleoperación y seguimiento según sea necesario.

---

## Futuras Mejoras
- **Integración de modos automáticos y manuales**: Cambiar dinámicamente entre seguimiento y teleoperación.
- **Mayor rango de detección**: Optimizar la cámara para trabajar en entornos más amplios.
- **Reconocimiento de múltiples objetivos**: Implementar detección de más de una persona.

---