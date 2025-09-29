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