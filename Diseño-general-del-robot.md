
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
# Montaje paso a paso

## Planos y diseño

Todo el diseño del robot se ha realizado en la plataforma de FreeCad.

Para empezar, nos inspiramos en una mezcla de diferentes tanques reales y bocetos, ya que buscábamos algo realista pero que no fuese excesivamente complejo, dado que los reales poseen muchísimos detalles que podrían complicar nuestro trabajo.

<p align="center">
  <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSRSNq7ZiGQAVwOj98IlsaGanaIwZhD9CdBCw&s" alt="" width="300">
  <img src="https://github.com/user-attachments/assets/92d6b9b8-428d-40f7-984e-83b21792b252" alt="" width="370">
</p>

### Versión 1

El diseño se iba a hacer partiendo del siguiente esqueleto diseñado por el usuario de la plataforma [Thingiverse](https://www.thingiverse.com/) llamado [timmiclark](https://www.thingiverse.com/timmiclark). El proyecto es concretamente el [PROTOTANK](https://www.thingiverse.com/thing:972768/files).

Nuestro trabajo consistiría en diseñar la armadura exterior para que recubriese esta estructura, además de guardar la batería y los demás componentes hardware.

<p align="center">
  <img src="https://github.com/user-attachments/assets/18f7021c-7365-4513-8706-128ca1b4a8f8" alt="" width="370">
</p>

Lo primero que había que hacer era el recubrimiento de los laterales. Para ello, creamos un *sketch* teniendo de referencia las medidas del esqueleto.

<p align="center">
  <img src="https://github.com/user-attachments/assets/c55b7e34-22a1-44ad-9acb-3ed2e7dd96d7" alt="" width="370">
</p>

Una vez creado este *sketch*, solo había que darle grosor. Decidimos darle grosor de 3 mm ya que queríamos que fuese resistente, pero no demasiado pesado ni que usase mucho filamento.

Después había que recubrir la parte de arriba de las ruedas. Para ello, pusimos una tabla arriba de las ruedas. Para unirlo al *sketch* anterior, estuvimos investigando hasta que encontramos este video con el que puedes aprender a crear caras y luego darles grosor: [YouTube](https://youtu.be/d-JAkkMnHYI?si=C_pCLhjM0jRdwYi8). 

El resumen del video es que existe una herramienta llamada Generador de Forma en *Part* con la que primero debes generar bordes desde vértices y, una vez tengas estos bordes generados, puedes crear la cara y luego simplemente extruyes esta cara.

Tras agregar diferentes tablas para recubrir la rueda completamente, tocaba crear los agujeros para que estos laterales se uniesen al esqueleto. Esto se realizó simplemente con la opción de cortar unos cilindros que tenían el mismo diámetro que los agujeros del esqueleto inicial.

<p align="center">
  <img src="https://github.com/user-attachments/assets/e6bd45d0-15bf-4a19-82e2-360935b51dde" alt="" width="370">
</p>

Después de tener un lateral, lo único que tenía que hacer era copiar la pieza pero en el otro lado del esqueleto. Para ello, usé la función reflejar en el plano XZ, que lo dejó perfecto.

<p align="center">
  <img src="https://github.com/user-attachments/assets/87067e38-25dc-4102-a0ba-9e2e05ace71f" alt="" width="370">
</p>

Aunque parecía que todo estaba muy bien, había muchas partes que no estaban unidas, lo que supondría un problema a la hora de imprimir todo. Por ello, tomamos la decisión de guardar esta versión por si acaso y empezar una nueva, corrigiendo los errores.

### Versión 2

La versión dos comenzó realizando los cambios anteriores. Tras esto, creamos la parte de abajo. Es únicamente un cubo con 3 mm de grosor. Hicimos agujeros para más tarde meter ahí los tornillos, de la misma manera que en los laterales, usando corte con cilindros.

<p align="center">
  <img src="https://github.com/user-attachments/assets/652f4359-5350-4e28-b821-bfbf3c0c247c" alt="" width="370">
</p>

Íbamos a empezar a imprimir estas tres piezas por separado cuando nos dimos cuenta de un problema: una vez puestas las orugas, tanto los laterales como el centro no encajaban como queríamos. Así que tuvimos que rehacer ambas estructuras, comenzando por el *sketch*. Aquí decidimos guardar esta versión y comenzar la tercera.

### Versión 3

Aunque para esta versión tocaba rehacer la gran mayoría de los elementos, todo sería más fácil esta vez, ya que ya nos habíamos enfrentado a muchos de los problemas y teníamos las ideas más claras sobre el diseño.

Lo primero que había que hacer era medir las nuevas dimensiones del robot y con ello generar el *sketch*. Pusimos un poco de espacio para que no hubiese posibilidad de colisión con las orugas.

<p align="center">
  <img src="https://github.com/user-attachments/assets/9e2dce04-4604-4603-a801-df25d8010339" alt="" width="370">
</p>

Una vez hecho esto, continuamos realizando los mismos pasos de las versiones anteriores, intentando esta vez dejar más espacio. En esta ocasión, se nos ocurrió dejar también una serie de rejillas por las que pasarían los diferentes cables que más tarde conectaríamos con los motores. Además, estas rejillas proporcionaban un poco de ventilación a la propia placa.

<p align="center">
  <img src="https://github.com/user-attachments/assets/4148f2df-ece5-4179-aada-73eeb60eb5e7" alt="" width="370">
</p>

Ahora tocaba hacer la parte central, que es la más importante de todas, ya que tiene que tener el espacio suficiente para que entre la placa y todos los cables.

Primero hicimos una especie de cubo en el que entraría la placa. Levantamos este hasta una altura en la que entraban la placa y todos los cables, y además pudiese dejar hueco por si acaso. Con esto completado, quedaba hacer los detalles para que pareciese un tanque. Una vez acabado, así se veía nuestro diseño.

<p align="center">
  <img src="https://github.com/user-attachments/assets/c36fc7a1-5a43-435b-8a5d-3efb3d82b381" alt="" width="370">
  <img src="https://github.com/user-attachments/assets/cfc27dbc-bdec-48dd-bec3-c7972880e806" alt="" width="370">
  <img src="https://github.com/user-attachments/assets/168de886-3a00-4b5f-87b0-5685615578b9" alt="" width="370">
</p>

Nos íbamos a poner a imprimir las cosas, pero la parte central empezó a dar diferentes errores. En algunos casos desaparecían cosas y en otros, al previsualizar, no salía como queríamos. Pasaban cosas como que, teniendo todo sin visualizar, había cosas que salían. Creemos que esa fue la razón de estos errores de impresión.

<p align="center">
  <img src="https://github.com/user-attachments/assets/9f31a2a6-234a-4fcc-9f37-9b8d2cc27939" alt="" width="750">
</p>

Como no sabíamos qué hacer, decidimos guardar esta versión y empezar una nueva, arrancando desde la creación de la parte de arriba.

### Versión 4

Como he dicho anteriormente, esta versión era únicamente para la parte de arriba. Repetimos el cubo donde entraría la placa, aunque esta vez de menor altura. Hicimos los diseños otra vez para que pareciese un tanque, pero esta vez con más cuidado y observando cuándo ocurrían los errores.

Finalmente, quedó así:

<p align="center">
  <img src="https://github.com/user-attachments/assets/49e9eb68-4d07-4a98-ada5-c3cba79067fe" alt="" width="350">
  <img src="https://github.com/user-attachments/assets/3e62b459-aada-4434-874c-240679491891" alt="" width="350">
  <img src="https://github.com/user-attachments/assets/50524e6b-3bb0-4400-8857-a8e57637f7b1" alt="" width="350">
</p>

La parte de arriba y demás estructuras agregadas después se mencionan en otras páginas.

Tú dijiste:
mete si quieres alguna cosa para que quede el readme mas bonito
ChatGPT Plus
ChatGPT

# 🛠️ Montaje paso a paso

# 📐 Planos y diseño

Todo el diseño del robot se ha realizado en la plataforma **FreeCad**.

Para empezar, nos inspiramos en una mezcla de diferentes tanques reales y bocetos, ya que buscábamos algo realista pero no excesivamente complejo. Los tanques reales poseen muchísimos detalles que podrían complicar nuestro trabajo.

<p align="center">
  <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSRSNq7ZiGQAVwOj98IlsaGanaIwZhD9CdBCw&s" alt="" width="300">
  <img src="https://github.com/user-attachments/assets/92d6b9b8-428d-40f7-984e-83b21792b252" alt="" width="370">
</p>

---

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

Posteriormente, creamos una cubierta para la parte superior de las ruedas. Investigando, encontramos [este video](https://youtu.be/d-JAkkMnHYI?si=C_pCLhjM0jRdwYi8) que explica cómo generar caras y darles grosor utilizando la herramienta **Generador de Forma** en *Part*. ¡Muy útil!

<p align="center">
  <img src="https://github.com/user-attachments/assets/e6bd45d0-15bf-4a19-82e2-360935b51dde" alt="" width="370">
</p>

#### 🔄 Copia simétrica

Con un lateral terminado, usamos la función **Reflejar en el plano XZ** para duplicarlo al otro lado del esqueleto. Así quedó perfectamente alineado.

<p align="center">
  <img src="https://github.com/user-attachments/assets/87067e38-25dc-4102-a0ba-9e2e05ace71f" alt="" width="370">
</p>

Sin embargo, notamos varios problemas con las uniones, lo que podría complicar la impresión. Decidimos guardar esta versión y empezar de nuevo.

---

### ✨ Versión 2

Incorporamos los ajustes de la versión anterior y añadimos la parte inferior, un simple cubo de **3 mm de grosor**. Creamos agujeros para los tornillos utilizando cilindros cortados.

<p align="center">
  <img src="https://github.com/user-attachments/assets/652f4359-5350-4e28-b821-bfbf3c0c247c" alt="" width="370">
</p>

#### ⚠️ Problemas inesperados

Al colocar las orugas, descubrimos que las piezas no encajaban correctamente. Decidimos guardar esta versión y comenzar una nueva, rehaciendo los *sketches*.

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

#### 🚧 Problemas técnicos

Aunque la estructura central parecía adecuada, aparecieron errores al previsualizar para imprimir: piezas desaparecían o no se visualizaban correctamente. Esto nos obligó a guardar la versión y empezar desde cero otra vez.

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

A través de múltiples iteraciones, logramos un diseño funcional y optimizado para impresión 3D. El proyecto se detalla en otras páginas, con instrucciones específicas para los ensamblajes adicionales.
