
# Piezas Necesarias

Las piezas necesarias se encuentran en la carpeta [tank_stl](https://github.com/srobledo2021/Mecatronica-Proyecto/tree/main/tank_stl). Asegúrate de descargar todos los archivos listados a continuación:

### Lista de Piezas:

1. **Decoración:**
   - 🛠️ `X1 skull_ornament.stl`
   - 🔫 `X1 lateral_right_gun.stl`
   - 🔫 `X1 lateral_left_gun.stl`

2. **Soportes y Estructura:**
   - 🔋 `X1 charger_case.stl`
   - 🪖 `X1 machine_gun.stl`
   - 🧭 `X1 servo_base.stl`
   - 🚗 `X1 chasis_cover.stl`

4. **Ruedas:**
   - ⚙️ `X2 wheel_inner_frame.stl`
   - ⚙️ `X2 wheel_frame.stl`
   - ⚙️ `X6 wheel.stl`
   - ⚙️ `X64 wheel_part.stl`
   - ⚙️ `X64 pin.stl`
5. **Chasis Principal:**
   - 🏗️ `X1 main_chasis.stl`
   - 📏 `X1 center_surface.stl`

---
# 🛠️ Montaje paso a paso

Es importante conocer ciertas especificaciones originales del kit de Elegoo original, como los nombres de ciertos tornillos o tuercas, por ello se ofrece este enlace para la correcta comprensión: 
(https://drive.google.com/drive/folders/1hACczXN-CzxTFHsO3yrLW7QJ1HhHiZJJ)

![image](https://github.com/user-attachments/assets/849cca3e-7c69-4054-b292-335667de63ba)

Lo primero de todo será juntar las piezas de wheel entre las piezas wheel_inner_frame y wheel_frame. De manera que para cada lateral queden 3 wheel entre una wheel_inner_frame y una wheel_frame. En esta foto se ve como quedan las 3 piezas wheel encima de una pieza wheel_frame:

![image](https://github.com/user-attachments/assets/b9f5df59-f99a-4231-99a0-714fb249e765)

La segunda parte, consistirá en, una a una, unir todas las wheel_part con una pieza pin entre ellas, una vez se haya montado la oruga entera, deben de pegarse los extremos para que las piezas pin no se salgan de sus ranuras: 

![image](https://github.com/user-attachments/assets/32651086-89b4-43cc-9694-5ef54cdac7e8)

Después se juntan todas estas piezas, junto a dos motores para formar un lateral del tanque: 

![image](https://github.com/user-attachments/assets/e81a3a83-f4c3-43da-8d65-8386a1acdf1f)

Es necesario atornillar las piezas como aparece en la fotografía, usamos dos tornillos de cabeza hexagonal M3*30  y dos tuercas M3

![image](https://github.com/user-attachments/assets/28bd10c4-4d79-4329-8768-eead9cb4ca2f)

Este paso se debe hacer dos veces, una para cada estructura de oruga. A continuación se emplean 4 tornillos de cabeza hexagonal M3* 10 unidos a 4 cilindros de cobre de doble paso M3*40, para unir estas dos partes a la center_surface:

![image](https://github.com/user-attachments/assets/4908fc84-9d4b-4b16-85fe-3dfe63ce6029)

![image](https://github.com/user-attachments/assets/d639e053-f701-4f9b-8685-2928479186df)

Es importante ahora abrir las rejillas de esta última pieza para introducir los cables de los motores y que puedan alcanzar así la placa.

![image](https://github.com/user-attachments/assets/3f58e39f-99e6-482e-ba26-6b35a361ceb5)

![image](https://github.com/user-attachments/assets/d89d0a08-36ca-4c58-a008-5e9d3f010c17)

![image](https://github.com/user-attachments/assets/661e3b7c-3cff-4558-bec1-61f7abac618f)


Después de ello, se va a montar el chasis principal, para conseguirlo, se introduce la charger_case a la pieza main_chasis:

![image](https://github.com/user-attachments/assets/782b84dd-09c3-47a4-b3a2-30db4080bab9)

A continuación se centra la pieza y se introduce pasando los cilindros de cobre por las aperturas:

![image](https://github.com/user-attachments/assets/27998fd5-fb0f-4518-8558-d330cb3cf991)

Para la parte superior, se va a unir el servo a la pieza de servo_base utilizando un tornillo de estrella M1.6*8:

![image](https://github.com/user-attachments/assets/f12496a9-729a-478a-a228-53c3edbe28c8)

Visto desde la parte de abajo: 

![image](https://github.com/user-attachments/assets/b0a94540-e95b-40b6-b971-ef682642b6ab)

Ahora tenemos que unir esta pieza a la pieza chasis_cover de la siguiente manera: 

![image](https://github.com/user-attachments/assets/c52c6643-69e6-4891-8aeb-825553c5e0f3)

![image](https://github.com/user-attachments/assets/81dd024b-b3ee-40d4-8b7a-4fc0f95ea084)

Para ello se utilizan 4 tornillos de cabeza hexagonal M3*12 con sus respectivas tuercas M2 . Debemos de tener en cuenta que el hueco de la parte trasera de chasis_cover, se utilizará para introducir los cables y conectarlos desde la placa hasta la cámara.

Es importante pegar las latera_left_gun y lateral_right gun a los laterales de la machine_gun antes del montaje siguiente.
A continuación se  introduce el cable del servo por la ranura interior de la pieza machine_gun y se saca por la ranura trasera. Se introduce el servo en la abertura de la pieza:

![WhatsApp Image 2024-12-07 at 20 02 49](https://github.com/user-attachments/assets/968acc11-1d6f-4c6b-82b1-3d3d39e777c7)

![image](https://github.com/user-attachments/assets/93f61e04-d415-483a-8404-6dab8957a7f4)

Es el momento de la ESP32. Para ello, se necesitan 2 tornillos de estrella M1.6*16 y 2 tuercas M1.6, además del respectivo soporte de plástico del propio kit para la sujeción de la placa ESP:

![image](https://github.com/user-attachments/assets/be5db408-6c81-4524-baea-a183a8a1fa18)

![image](https://github.com/user-attachments/assets/bb6b7144-1fd4-4df7-a042-5c609dbb9d55)

Es importante introducir el cable de la ESP32 que conecta con la placa arduino, de la siguiente manera: 

![image](https://github.com/user-attachments/assets/d6856b95-e115-48cc-88aa-49e3770d72fd)

Con todo ello, debería de quedar de la siguiente manera, pero teniendo en cuenta que estas piezas se encuentran atornilladas y solo se muestran de esta manera para la mejor comprensión: 

![image](https://github.com/user-attachments/assets/106c3903-59ed-4f10-986d-9f90c0c78327)


---
# 📐 Planos y diseño

![Captura desde 2025-01-07 18-40-47](https://github.com/user-attachments/assets/8131ef10-8ff0-448f-ada7-f8ac1b85ebdc)

Todo el diseño del robot se ha realizado en la plataforma **FreeCad**.
![Captura desde 2025-01-07 18-40-47](https://github.com/user-attachments/assets/8131ef10-8ff0-448f-ada7-f8ac1b85ebdc)


Para empezar, nos inspiramos en una mezcla de diferentes tanques reales y bocetos, ya que buscábamos algo realista pero no excesivamente complejo. Los tanques reales poseen muchísimos detalles que podrían complicar nuestro trabajo.

<p align="center">
  <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSRSNq7ZiGQAVwOj98IlsaGanaIwZhD9CdBCw&s" alt="" width="300">
  <img src="https://github.com/user-attachments/assets/92d6b9b8-428d-40f7-984e-83b21792b252" alt="" width="370">
</p>

---
### ✨ Bocetos iniciales

![WhatsApp Image 2024-12-10 at 19 01 36](https://github.com/user-attachments/assets/867f00cd-5ed0-4b7d-9402-5150702647b4)

![WhatsApp Image 2024-12-10 at 19 01 36 (1)](https://github.com/user-attachments/assets/3b1e6b52-cadc-4c6c-9cc2-15d970f2a083)

### ✨ Versión 1

El diseño partió del siguiente esqueleto diseñado por el usuario de la plataforma [Thingiverse](https://www.thingiverse.com/) llamado [timmiclark](https://www.thingiverse.com/timmiclark). El proyecto es concretamente el [PROTOTANK](https://www.thingiverse.com/thing:972768/files).

Nuestro trabajo consistiría en diseñar la armadura exterior para cubrir esta estructura, además de alojar la batería y demás componentes hardware.

<p align="center">
  <img src="https://github.com/user-attachments/assets/18f7021c-7365-4513-8706-128ca1b4a8f8" alt="" width="370">
</p>

#### 📏 Diseño inicial

Lo primero que había que hacer era el recubrimiento de los laterales. Para ello, creamos un *sketch* tomando de referencia las medidas del esqueleto.

<p align="center">
  <img src="https://github.com/user-attachments/assets/c55b7e34-22a1-44ad-9acb-3ed2e7dd96d7" alt="" width="370">
</p>

Una vez creado el *sketch*, solo había que darle grosor. Optamos por un grosor de **3 mm**, buscando un equilibrio entre resistencia y peso.

Posteriormente, creamos una cubierta para la parte superior de las ruedas y otra para la parte trasera y delantera. Para ello, pusimos una tabla arriba de las ruedas. Para unirlo al *sketch* anterior, estuvimos investigando hasta que encontramos este video con el que puedes aprender a crear caras y luego darles grosor: [YouTube](https://youtu.be/d-JAkkMnHYI?si=C_pCLhjM0jRdwYi8). 

El resumen del video es que existe una herramienta llamada Generador de Forma en *Part* con la que primero debes generar bordes desde vértices y, una vez tengas estos bordes generados, puedes crear la cara y luego simplemente extruyes esta cara.

Tras agregar diferentes tablas para recubrir la rueda completamente, tocaba crear los agujeros para que estos laterales se uniesen al esqueleto. Esto se realizó simplemente con la opción de cortar unos cilindros que tenían el mismo diámetro que los agujeros del esqueleto inicial.


<p align="center">
  <img src="https://github.com/user-attachments/assets/e6bd45d0-15bf-4a19-82e2-360935b51dde" alt="" width="370">
</p>

#### 🔄 Copia simétrica

Con un lateral terminado, usamos la función **Reflejar en el plano XZ** para duplicarlo al otro lado del esqueleto. Así quedó perfectamente alineado.

<p align="center">
  <img src="https://github.com/user-attachments/assets/87067e38-25dc-4102-a0ba-9e2e05ace71f" alt="" width="370">
</p>

Sin embargo, notamos varios problemas con las uniones, lo que podría complicar la impresión ya que había cosas que no estaban unidas entre sí. Decidimos guardar esta versión y empezar de nuevo.

---

### ✨ Versión 2

Incorporamos los ajustes de la versión anterior y añadimos la parte inferior, un simple filamento de **3 mm de grosor**. Creamos agujeros para los tornillos utilizando cilindros cortados.

<p align="center">
  <img src="https://github.com/user-attachments/assets/652f4359-5350-4e28-b821-bfbf3c0c247c" alt="" width="370">
</p>

#### ⚠️ Problemas inesperados

Al colocar las orugas, descubrimos que las piezas no iban a encajar correctamente. Decidimos guardar esta versión y comenzar una nueva, rehaciendo los *sketches*.

---

### ✨ Versión 3

En esta versión, replanteamos la mayoría de los elementos, aprovechando lo aprendido en las anteriores. Ajustamos las dimensiones para evitar colisiones con las orugas y dejamos espacio adicional para los cables.

<p align="center">
  <img src="https://github.com/user-attachments/assets/9e2dce04-4604-4603-a801-df25d8010339" alt="" width="370">
</p>

#### 🌀 Nuevas ideas

Incluimos rejillas para los cables de los motores y para proporcionar ventilación a la placa base. Esto mejoró tanto la funcionalidad como la estética.

<p align="center">
  <img src="https://github.com/user-attachments/assets/4148f2df-ece5-4179-aada-73eeb60eb5e7" alt="" width="370">
</p>

Primero hicimos una especie de cubo en el que entraría la placa. Levantamos este hasta una altura en la que entraban la placa y todos los cables, y además pudiese dejar hueco por si acaso. Con esto completado, quedaba hacer los detalles para que pareciese un tanque. Una vez acabado, así se veía nuestro diseño.

<p align="center">
  <img src="https://github.com/user-attachments/assets/c36fc7a1-5a43-435b-8a5d-3efb3d82b381" alt="" width="370">
  <img src="https://github.com/user-attachments/assets/cfc27dbc-bdec-48dd-bec3-c7972880e806" alt="" width="370">
  <img src="https://github.com/user-attachments/assets/168de886-3a00-4b5f-87b0-5685615578b9" alt="" width="370">
</p>


#### 🚧 Problemas técnicos

En el momento que nos ibamos a poner a imprimir, la parte central empezó a dar diferentes errores. En algunos casos desaparecían cosas y en otros, al previsualizar, no salía como queríamos. Pasaban cosas como que, teniendo todo sin visualizar, había cosas que salían. Creemos que esa fue la razón de estos errores de impresión.

<p align="center">
  <img src="https://github.com/user-attachments/assets/9f31a2a6-234a-4fcc-9f37-9b8d2cc27939" alt="" width="750">
</p>

Estos errores ocurren al borrar elementos a la hora de crear los espejos y la mejor opción que encontramos fue repetir el proceso. Decidimos guardar esta versión y empezar una nueva, arrancando desde la creación de la parte de arriba.


---

### ✨ Versión 4

Esta versión se centró exclusivamente en la parte superior. Creamos nuevamente el cubo que aloja la placa, con menor altura y mayor cuidado en los detalles. Finalmente, el resultado fue satisfactorio:

<p align="center">
  <img src="https://github.com/user-attachments/assets/49e9eb68-4d07-4a98-ada5-c3cba79067fe" alt="" width="350">
  <img src="https://github.com/user-attachments/assets/3e62b459-aada-4434-874c-240679491891" alt="" width="350">
  <img src="https://github.com/user-attachments/assets/50524e6b-3bb0-4400-8857-a8e57637f7b1" alt="" width="350">
</p>

---

### 🎉 Conclusión

A través de múltiples iteraciones, logramos un diseño funcional y optimizado para impresión 3D. Las instrucciones específicas para los ensamblajes adicionales se detallan en las siguientes páginas.
