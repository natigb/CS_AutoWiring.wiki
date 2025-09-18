# Lógica
En cuanto a lógica, se encuentra en el archivo wiring_functions.py que contiene las funciones que retornan el cableado que se va a dibujar utilizando el Frame creado con wiring_gui.py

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

<img width="1585" alt="image" src="https://github.com/user-attachments/assets/152e2792-0752-48fd-a3a9-3734f1ccbfb3" />

* wiring_gui.py: 

<img width="1323" height="621" alt="image" src="https://github.com/user-attachments/assets/7cf131ee-74d7-482f-9504-c8abbce3d7de" />

# Wiring Functions (wiring_functions.py)

## 📌 Descripción
Procesamiento de Cableado y Auto-Wiring
Este módulo se encarga de:

- **Normalizar nombres de puertos** (por ejemplo: `GND`, `G`, `VX1`, `1H`).
- **Leer archivos de cableado** y generar un diccionario de conexión.
- **Asignar puertos automáticamente** según disponibilidad del datalogger.

---

## ⚙️ Funciones Principales

### `normalize_port_name(port, ground_counter, g_counter, sensor)`
Normaliza nombres de puerto según reglas comunes:

- `GND` se convierte en `GND_1`, `G` en `G_1`.  
- `VX1` se convierte en `VX_1`, `P1` en `P_1`, `C3` en `C_3`.  
- `1H` se convierte en `H_1`, `2L` en `L_2`.  
- `SW12V` se convierte en `SW_12`.  

**Entrada:**  
- `port`: nombre original del puerto.  
- `ground_counter`, `g_counter`: contadores para puertos repetidos.  
- `sensor`: nombre del sensor.  

**Salida:**  
- Puerto normalizado.

---

### `get_wiring_from_SC(filename)`
Lee un archivo de cableado y devuelve dos elementos:  

- `wiring`: un diccionario con la forma `{sensor: {puerto: color}}`.  
- `image_name`: nombre de la imagen del datalogger detectada en el archivo.  

**Formato esperado del archivo:**  

- Una cabecera con `-Cableado para <Datalogger>`.  
- Una lista de sensores, cada uno con sus puertos y colores de cable.  
- El bloque de cableado finaliza al encontrar `-Measurement`.

---

### `get_auto_wiring(datalogger_ports, sensors)`
Genera automáticamente un **mapeo de puertos** según la disponibilidad del datalogger.

**Entrada:**  
- `datalogger_ports`: diccionario de puertos del datalogger.  
- `sensors`: diccionario con la forma `{sensor: {color: [puertos]}}`.  

**Salida:**  
- Un diccionario con la forma `{sensor: {puerto_asignado: color}}`.  
- Si un puerto no está disponible, se marca como `(unavailable)`.

---

### `get_port_type(port)`
Extrae el **tipo de puerto** a partir de un nombre de puerto normalizado.  
Ejemplo: `"GND_1"` devuelve `"GND"`.

---

### `find_port_match_index(port_list, port)`
Busca un puerto compatible en la lista de puertos disponibles y devuelve su índice.  

- Si no encuentra coincidencias, devuelve `-1`.

---

## 📖 Ejemplo de Uso

1. Leer un archivo de cableado y obtener el wiring.  
2. Preparar la definición de sensores con sus cables y puertos posibles.  
3. Generar un wiring automático con `get_auto_wiring`.  
4. Usar el resultado para visualizar conexiones o integrarlo con `WiringFrame`.

**Salida esperada:**  
Un diccionario donde cada sensor está mapeado a un puerto del datalogger con su color correspondiente.  

---

## 📝 Notas
- Los contadores globales `count_gnd` y `count_g` aseguran numeración única para puertos repetidos.  
- Compatible con múltiples formatos de puerto (`VX1`, `1H`, `C3`, `RG1`, etc.).  
- Pensado para integrarse con `WiringFrame` y mostrar las conexiones gráficamente.  