Se encuentran **dos** principales funcionalidades distintas en este tanque inteligente:

# 1. Seguimiento de Persona con Cámara
La primera funcionalidad permite que la cámara, montada sobre un servo en el coche, detecte y siga a una persona. Esto se logra mediante:

- **Detección de personas** utilizando un modelo de inteligencia artificial en el ESP32 que analiza imágenes en tiempo real llamado YOLO.
- **Movimiento automático de la cámara**: Los servos controlan la orientación de la cámara para que la persona permanezca centrada en la imagen.
- **Filtro de confianza**: La cámara solo se moverá si la detección tiene una confianza mayor al 80%.

https://github.com/user-attachments/assets/d4325307-69b6-4bc3-ba7d-87d17a10cb0e



---

# 2. Teleoperación con Control Remoto
La segunda funcionalidad permite controlar el movimiento del tanque inteligente a través de un mando a distancia vía bluetooth. Esto incluye:

- **Control manual de dirección**: Mover el coche hacia adelante, atrás, izquierda y derecha mediante comandos enviados desde un mando.
- **Respuesta en tiempo real**: Los comandos enviados se procesan rápidamente para garantizar una experiencia de control fluida teniendo en cuanta las limitaciones de latencia de la ESP32.
- **Interfaz amigable**: El mando ofrece una interfaz sencilla para facilitar la operación del coche ya que basta con encender el mando, encender el coche  y vincular ambos vía bluetooth.


https://github.com/user-attachments/assets/e8d81abc-9077-4e94-8f1a-bb88009ae89c


---

# Como conseguir cada funcionalidad paso a paso

## Seguimiento de Persona

![imagen](https://github.com/user-attachments/assets/988dab63-d5cc-4c38-8632-5534bd26fb00)

(Foto realizada con [Inkscape](https://inkscape.app/es/) )

Antes de empezar es necesario tener instalado OpenCV y bien configurada la cámara ESP32 en el IDE de Arduino. Para ello es necesario seguir los siguientes pasos:

[Pasos de instalación previa](https://github.com/srobledo2021/ESP32-CAM-Arduino-and-OpenCV)

Una vez instalado, continuar con los siguientes pasos:

1. Ejecutar el código CameraWebServer (se encuentra en este repositorio) en la ESP32. Seleccionar el puerto correspondiente y de nombre de board: ESP32 Wrover Module. Para ello es necesario conectar la ESP con un cable de extremos USB-C y USB.

![1](https://github.com/user-attachments/assets/8668fd5e-9feb-4e72-bf2b-945dd7b2aa3e)


2. Usar la URL mostrada en el Serial Monitor del IDE de Ardino:

   
![2](https://github.com/user-attachments/assets/8665b857-d22a-42a5-af49-6f50908276d7)


Si no aparece el Serial Monitor, pulsar arriba a la derecha en:

![image](https://github.com/user-attachments/assets/800afe1d-e2fa-4167-8d30-d2836ad35abb)

3. El código tarda en subirse. Una vez subido, abrir la página web de la url dada y hacer click en 'start stream':

![3](https://github.com/user-attachments/assets/1bf3e832-7dda-47f9-aa41-f4480f9eb222)

Después hacer click en 'VFlip' una o dos veces hasta que la cámara se muestre rotada ( en nuestro caso sí tenemos que rotar la imagen debido a la manera de acoplar la cámara en el hardware):

![image](https://github.com/user-attachments/assets/03748a18-aad1-4bb3-b195-0b68f1adc629)

   Por último, hay que elegir la resolución de imagen, un formato mayor hará que la torreta apunte con mayor precisión más adelante al emplear openCV, sin embargo también requiere un coste computacional mayor y  puede tener cierto 'delay' cuando se retransmita el vídeo.

![image](https://github.com/user-attachments/assets/6fb3c35c-51d2-4776-8562-c6365564d152)

Una vez se complete este paso:

4. Ejecutar el código 'yoloElegoo.py' como módulo, de la siguiente manera en el terminal:

  ```
  python -m yoloElegoo
  ```
  Este código empezará a utilizar su propia red neuronal de YOLO para detectar personas y mandará por MQTT la información al topic que se muestra en el propio código.
  El código lo hará con todo lo que se muestre en pantalla, por lo que nos tenemos que ir a la página web anterior, cerrar el menú pulsando en las tres barras superiores izquierdas y preparar la página para que cuando más adelante lancemos el código como tal, entremos en esta página web y pulsemos f11 para que el video se muestre a pantalla completa (lo ampliamos y centramos lo que sea necesario) y openCV realice su trabajo sobre toda la pantalla. Si se tienen dos monitores, se puede observar en uno el video entero y en la otra se puede seguir manipulando las interfaces y el código. 
  Es importante tener en cuenta que todo lo que se muestre en la pantalla, será lo que use opencv para el procesado de imagen, por eso se comenta todo este procedimiento.

  5. Ejecutar en el arduino de Elegoo el código de 'arduino_code.ino', para ello cambiamos la palanca de la placa de 'camera' a 'upload'. Esta palanca se encuentra al lado de la entrada de corriente a la placa ( la que conecta el arduino de Elegoo con el ordenador por USB).


6. Se ejecuta el código de arduino y una vez se haya subido correctamente, se vuelve a cambiar la palanca a 'camera'. De esta manera pueden comunicarse la ESP32 y el arduino usando la comunicación 'Serial'.

7. Ahora es momento (como se comentaba anteriormente) de dejar el video que se publica en la url, en pantalla completa.

8. Ante cualquier problema dela imagen retransmitida por la cámara, se debe pulsar el botón de reset de la propia cámara ESP32. En caso de encontrar problemas con el resto de la funcionalidad, se debe de pulsar el botón de reset de la propia placa de Elegoo.

## Teleoperación

![imagen](https://github.com/user-attachments/assets/e6ad793f-3e7e-4815-a460-f34c5f5b3713)


1. Ejecutar el código "ControllerEsp.ino" (se encuentra en este repositorio) en la ESP32. Seleccionar el puerto correspondiente y de nombre de board: ESP32 Wrover Module. Para ello es necesario conectar la ESP con un cable de extremos USB-C y USB.

![image](https://github.com/user-attachments/assets/31d6882c-1f09-4601-a870-aebd33dba033)


2. Ejecutar el código "Controller.ino" (se encuentra en este repositorio) en el Arduino. Seleccionar el puerto correspondiente y de nombre de board: Arduino Uno. Para ello es necesario conectar el Arduino con un cable de extremos USB-B 2.0 y USB.

![image](https://github.com/user-attachments/assets/c3fca8d9-e93c-426d-84dd-8aa6727618df)

3. Instalar la librería de control bluetooth [bluepad32](https://bluepad32.readthedocs.io/en/latest/). Para ello, podemos hacerlo tanto desde el propio Arduino IDE o podemos descargarlo de fuentes si fuera necesario. En cualquiera de los dos casos basta con seguir los pasoso de instalación de los creadores de [bluepad32](https://github.com/ricardoquesada/bluepad32). Es importante también en el apartado de Preferences->Additional boards manager URLs añadir los siguientes json

```
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
https://raw.githubusercontent.com/ricardoquesada/esp32-arduino-lib-builder/master/bluepad32_files/package_esp32_bluepad32_index.json
```

![image](https://github.com/user-attachments/assets/9cfa326c-8266-4307-abe0-7ae031e0cd75)


4. Por ultimo, una vez ejecutado el código tanto en la ESP32 como en en Arduino bastaría con pulsar el botón de reset de la ESP32 para que este empiece a buscar nuestro mando bluetooth.

![image](https://github.com/user-attachments/assets/2a027135-de87-45fa-bf6b-af52446c565e)


5. Cuando la ESP32 ya esta funcionando, tenemos que poner nuestro mando bluetooth en modo emparejamiento y cuando ambos se encuentren todo debería funcionar correctamente.

6. Para comandar velocidades a el coche puede ser un poco lioso dependiendo de el mando que estemos usando ya que la cantidad de soporte de mando es bastante amplio. Pero al menos con los que nosotros hemos probado, Nintendo Switch Pro Controller y Dualshock 4, las velocidades se mandan a través de la cruceta.

![image](https://github.com/user-attachments/assets/f4363c61-a5c4-438c-a9ed-581d2b07a3fd)


![image](https://github.com/user-attachments/assets/4c6513ee-ff64-4ec2-bea1-8662f2ed65a3)




---