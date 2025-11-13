# Requerimientos de instalación
* Python 3
* Bibliotecas externas: PIL, pyautogui

# Interfaz gráfica

El repositorio tiene los siguientes archivos de interfaz gráfica. El principal es main_gui.py, a partir de esta se llaman a los diferentes frames o ventanas toplevels de la siguiente forma:

<img height="600" alt="Diagrama en blanco - Página 2" src="https://github.com/user-attachments/assets/6265b8b6-1a45-42d3-b54b-ca890c8b7153" />


* add_sensor_gui.py:

<img width="600" alt="image" src="https://github.com/user-attachments/assets/3f98a393-bf28-47e7-9a4d-c00331e899dd" />

* auto_gui.py:

<img width="600" alt="image" src="https://github.com/user-attachments/assets/cd13b296-8b15-430d-a51b-c8f5f8e75336" />

* edit_gui.py:

<img width="600" alt="image" src="https://github.com/user-attachments/assets/811c28d4-411b-4556-84df-3ea76ccabf0c" />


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
Los posibles datalogger_pin_name se pueden ver [aquí](https://github.com/natigb/CS_AutoWiring/wiki/D.-Pin-Names).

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
Esta función retorna una lista en la cual el primer elemento es el objeto del cableado y el segundo elemento es el nombre de la imagen. Tiene la siguiente forma:
`
{
sensor_name(1):{
datalogger_pin_name(1) : color(1),
datalogger_pin_name(2) : color(2),...},
sensor_name(1):{
datalogger_pin_name(1) : color(1),
datalogger_pin_name(2) : color(2),...}
}
`
El parámetro port_name se refiere al nombre de los puertos indicados en el archivo ports_coordenates.py. Se pueden ver [aquí](https://github.com/natigb/CS_AutoWiring/wiki/D.-Pin-Names).

# Mejoras por hacer

* Al realizar un diagrama, se puede entrar a la pantalla en Tools->Edit. Cuando se edita el cableado de un sensor y se pasa a otro, no se guardan los datos a menos que se edite por medio del dropdown. Si se escribe el dato con el teclado se debe guardar cada vez que se cambia entre sensores.
* Cuando se agrega un sensor o dispositivo nuevo, se debe reiniciar la aplicación, esto se debe a que los imports se hace cuando inicia el main y si se cambia el archivo de dictionary.py no se va a ver reflejado en los sensores hasta que se reinicie.
* Cada vez que se edita el diagrama, se agrega un sensor, o se cambia a la configuración "Compact Mode" el diagrama vuelve a autogenerar las posiciones y no guarda las anteriores.
* Para guardar el diagrama se toma un screenshot del frame de wiring por lo que se debe ver el diagrama completo al guardar la imagen.