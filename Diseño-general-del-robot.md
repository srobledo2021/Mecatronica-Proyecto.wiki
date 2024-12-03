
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

# Planos y diseño

Todo el diseño del robot se ha realizado en la plataforma de FreeCad.

Para empezar, nos inspiramos en una mezcla de diferentes tanques reales y bocetos ya que buscamos algo realista pero que no fuese excesivamente complejo ya que los reales poseen muchisimos detalles que podian hacer que nuestro trabajo se complicase. 

<p align="center">
  <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSRSNq7ZiGQAVwOj98IlsaGanaIwZhD9CdBCw&s" alt="" width="300">
  <img src="https://github.com/user-attachments/assets/92d6b9b8-428d-40f7-984e-83b21792b252" alt="" width="370">
</p>


### Version 1

La primera version consistia en dibujar el boceto a papel y comenzar a diseñar.

* Boceto: 

El diseño se iba a hacer partiendo del siguiente esqueleto diseñado por el usuario de la plataforma [Thingiverse](https://www.thingiverse.com/) llamado [timmiclark](https://www.thingiverse.com/timmiclark). EL proyecto es concretamente el [PROTOTANK](https://www.thingiverse.com/thing:972768/files).

Nuestro trabajo consistiria en diseñar la armadura exterior para que recubriese esta estructura ademas de guardar la bateria y los demas componentes hardware.

<p align="center">
  <img src="https://github.com/user-attachments/assets/18f7021c-7365-4513-8706-128ca1b4a8f8" alt="" width="370">
</p>

Lo primero que habia que hacer era el recubrimiento de los laterales. Para ello, creamos un sketch teniendo de referencia las medidas del esqueleto. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/c55b7e34-22a1-44ad-9acb-3ed2e7dd96d7" alt="" width="370">
</p

Una vez creado este sketch, solo habia que darle grosor. Decidimos darle grosor a todo de 3 mm ya que queriamos que fuese resistente, pero no demasiado pesado y que usase mucho filamento.

Después habia que recubrir la parte de arriba de las ruedas. Para ello pusimos una tabla arriba de las ruedas. Para unirlo a el sketch anterior estuvimos investigando hasta que encontramos este video con el que puedes aprender a crear caras y luego darles grosor.
(https://youtu.be/d-JAkkMnHYI?si=C_pCLhjM0jRdwYi8). 
El resumen del video es que existe una herramienta llamada Generador de forma en Part con la que primero debes generar bordes desde vertices y una vez tengas estos bordes generados, puedes crear ya la cara y luego simplemente extruyes esta cara. 

Tras agregar diferentes tablas para recubrir la rueda completamente tocaba crear los agujeros para que estos laterales se uniesen al esqueleto. Esto se realizo simplementet con la opcion de cortar unos cilindros los cuales tenian el mismo diametro que los agujeros del esqueleto que partiamos.

<p align="center">
  <img src="https://github.com/user-attachments/assets/e6bd45d0-15bf-4a19-82e2-360935b51dde" alt="" width="370">
</p>

Después de tener un lateral, lo único que tenia que hacer es copiar la pieza pero en el otro lado del esqueleto. Para ello use la función reflejar en el plano XZ que lo dejó perfecto.

<p align="center">
  <img src="https://github.com/user-attachments/assets/87067e38-25dc-4102-a0ba-9e2e05ace71f" alt="" width="370">
</p>

Aunque parecia que todo estaba muy bien, habia muchas partes que no estaban unidas y esto supondria un problema a la hora de imprimir todo, por lo que tomamos la decision de guardar esta version por si acaso y empezar una nueva corrigiendo pero con esos errores correguidos.

### Version 2

La versión dos comenzó realizando los cambios anteriores. Tras esto creamos la parte de abajo. Es unicamente un cubo con 3 mm de grosor. Hicimos agujeros para mas tarde meter ahi los tornillos de la misma manera que los laterales, usando corte con cilindros. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/652f4359-5350-4e28-b821-bfbf3c0c247c" alt="" width="370">
</p>

Ibamos a empezar a imprimir estas tres piezas por separado cuando nos dimos cuenta de un problema, una vez puestas las orugas,tanto los laterales como el centro no entraban donde queriamos, así que tuvimos que rehacer ambas estruturas, comenzando por el stekch. Aquí decidimos guardar esta versión y comenzar la tercera.


### Versión 3

Aunque para esta versión tocaba rehacer la gran mayoría de los elementos, todo sería mas facil esta vez ya que ya nos habiamos enfrentado a muchos de los problemas y ya teniamos las ideas mas claras sobre el diseño.

Lo primero que había que hacer era medir las nuevas dimensiones del robot y con ello generar el sketch. Pusimos un poco de espacio para que no hubiese posibilidad de colisión con las orugas.

<p align="center">
  <img src="https://github.com/user-attachments/assets/9e2dce04-4604-4603-a801-df25d8010339" alt="" width="370">
</p>

Una vez esto, continuamos realizando los mismos pasos de las versiónes anteriores, intentando esta vez dejar mas espacio.
En esta ocasión, se nos ocurrió dejar también una serie de reguillas por las que iban a pasar los diferentes cables que más tarde conectariamos con los motores y, además, proporcionaban un poco de ventilación a la propia placa. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/4148f2df-ece5-4179-aada-73eeb60eb5e7" alt="" width="370">
</p>

Ahora tocaba hacer la parte central, la cual es la mas importante de todas, ya que tiene que tener el espacio suciciente para que entre la placa y todos los cables. 

Primero hicimos una especie cubo en el que entraría la placa. Levantamos este hasta una altura en la que entraba la placa y todos los cables y además pudiese dejar hueco por si acaso. Con esto completado quedaba hacer los detalles para que parezca un tanque. Una vez acabado esto asi se veía nuestro diseño. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/c36fc7a1-5a43-435b-8a5d-3efb3d82b381" alt="" width="370">
  <img src="https://github.com/user-attachments/assets/cfc27dbc-bdec-48dd-bec3-c7972880e806" alt="" width="370">
  <img src="https://github.com/user-attachments/assets/168de886-3a00-4b5f-87b0-5685615578b9" alt="" width="370">
</p>

Nos hibamos a poner a imprimir las cosas pero la parte central nos empezo a dar diferentes errores. En algunos casos desaparecian cosas y en otros, al previsualizar, no salía como queriamos. Pasaban cosas como que, teniendo todo sin visualizar, había cosas que salían y creemos que esa es la razón de estos errores de impresión. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/9f31a2a6-234a-4fcc-9f37-9b8d2cc27939" alt="" width="750">
</p>

Como no sabiamos que hacer, decidimos guardar esta versión y empezar una nueva, arrancando desde la creación de la parte de arriba.

### Versión 4

Como he dicho anteriormente, esta versión era unicamente para la parte de arriba. Repetimos el cubo donde entraría la placa, aunque esta vez de menor altura. Hicimos los diseños otra vez para que pareciese un tanque, pero esta vez con mas cuidado y viendo cuando ocurrian los errores.

Finalmente quedó así 

<p align="center">
  <img src="https://github.com/user-attachments/assets/49e9eb68-4d07-4a98-ada5-c3cba79067fe" alt="" width="350">
  <img src="https://github.com/user-attachments/assets/3e62b459-aada-4434-874c-240679491891" alt="" width="350">
  <img src="https://github.com/user-attachments/assets/50524e6b-3bb0-4400-8857-a8e57637f7b1" alt="" width="350">
</p>

La parte de arriba y demás estructuras agregadas después se mencionan en otras páginas.
