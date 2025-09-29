# Requerimientos de instalación
* Python 3
* Bibliotecas externas: PIL, pyautogui

# Interfaz gráfica

El repositorio tiene los siguientes archivos de interfaz gráfica. El principal es main_gui.py, a partir de esta se llaman a los diferentes frames o ventanas toplevels de la siguiente forma:

<img height="600" alt="Diagrama en blanco - Página 2" src="https://github.com/user-attachments/assets/6265b8b6-1a45-42d3-b54b-ca890c8b7153" />


* add_sensor_gui.py:

<img height="600" alt="image" src="https://github.com/user-attachments/assets/cfccb570-c051-4ccf-ba50-d089a4102309" />

* auto_gui.py:

<img height="600" alt="image" src="https://github.com/user-attachments/assets/74e65670-b79d-4909-b63f-88ff89eb0c37" />

* edit_gui.py:

<img width="613" height="455" alt="image" src="https://github.com/user-attachments/assets/f4f27157-fe5f-44a4-a613-a0180f167293" />

* title_block.py:

<img width="900" alt="image" src="https://github.com/user-attachments/assets/152e2792-0752-48fd-a3a9-3734f1ccbfb3" />

* wiring_gui.py: 

<img width="900" alt="image" src="https://github.com/user-attachments/assets/7cf131ee-74d7-482f-9504-c8abbce3d7de" />

# Agregar un nuevo datalogger o dispositivo principal
Si se quiere agregar un nuevo dispositivo, ya sea un datalogger, o un multiplexor, se deben realizar por medio de código, siguiendo los siguientes pasos:

1. Agregar la imagen en la carpeta img
2. Mapear los puertos de la imagen. Las coordenadas de cada puerto se deben agregar en el archivo ports_coordenates.py y son relativas a la imagen. Se puede usar el archivo coordinates.py para obtener las coordenadas del puerto y se copiar automáticamente haciendo click derecho.
3. Agregar el dispositivo al diccionario. Esto se agrega a dataloggers en dictionary.py


# Lógica
En cuanto a lógica, se encuentra en el archivo wiring_functions.py que contiene las funciones que retornan el cableado que se va a dibujar utilizando el Frame creado con wiring_gui.py

## wiring_functions.py
En este archivo hay 2 funciones principales, get_wiring_from_SC y get_auto_wiring 

### get_wiring_from_SC(filename)
Esta función convierte los datos tomados de un archivo autogenerado por ShortCut a datos que pueden ser graficados utilizando el WiringFrame.

**Input:** 
* filename: un string con la ruta del archivo .DEF auto generado por ShortCut.

**Output:** [wiring, image_name]
* wiring: Son los datos que pueden ser interpretados por el WiringFrame. Tiene la siguiente forma:
`{
sensor_name(1):{
datalogger_pin_name(1) : color,
datalogger_pin_name(2) : color,...},
sensor_name(2):{
datalogger_pin_name(1) : color,
datalogger_pin_name(2) : color,...}
}
`
* image_name: El nombre de la imagen del datalogger que se interpretó del archivo de ShortCut

### get_auto_wiring(datalogger_ports, sensors)
**Input:**

* datalogger_ports: Son los puertos y coordenadas del datalogger. Se utilizan para asignar los puertos a los sensores conectados. Se toman del archivo ports_coordenates.py. Tienen la siguiente forma:
`
{"image": (width, lenght), 
"datalogger_pin_name(1)": (x, y),
"datalogger_pin_name(2)": (x, y),...}
`
Los posibles datalogger_pin_name se pueden ver [aquí](https://github.com/natigb/CS_AutoWiring/wiki/D.-Anexo:-Nomenclatura-de-los-pines-de-los-Dataloggers).

* sensors: Son los sensores de los que se quiere realizar el diagrama. En el programa este objeto viene como resultado del Frame de auto_gui.py. Tienen la siguiente forma:
`
{
sensor_name(1):{
color(1) : (generic_pin(1), generic_pin(2), generic_pin(3),
color(2) : (generic_pin(1), generic_pin(2), generic_pin(3)...}
sensor_name(2):{
color(1) : (generic_pin(1), generic_pin(2), generic_pin(3),
color(2) : (generic_pin(1), generic_pin(2), generic_pin(3)...}
}
`
Los generic_pin se refiere a todos los posibles tipos de pin a los que se podría conectar cada cable, pueden ser: C, VX, H, L, P, etc.

**Output:**
