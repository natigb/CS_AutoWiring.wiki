# Nuevo diagrama
1. Para crear un diagrama nuevo, ir a File en la barra de menú
<img alt="image" src="https://github.com/user-attachments/assets/257fe054-e84c-4c2c-aa10-1aa3bffc5fe1" />


2. Se tienen 2 posibles opciones para seleccionar el cableado:
* **New wiring:** Si se quiere crear un nuevo diagrama y seleccionar los sensores y protocolos. Al seleccionar "New Wiring" la pestaña aparece una ventana para seleccionar el datalogger y los sensores. Se selecciona el datalogger. Se van agregando sensores con los botones de "Add Selection +". Para eliminar alguno se selecciona en el cuadro blanco de la derecha y se elimina con el botón "Delete Selected -". Una vez que se agregan todos los sensores se guarda la información con el botón "Save & Close"
<img width="700" alt="image" src="https://github.com/user-attachments/assets/0bd19c69-9a12-46ba-b76b-ce80dfc0acd2" />

* **Open from Shorcut:** Si se quiere crear un diagrama a partir de los archivos generados por ShortCut. Se selcciona un archivo .DEF

3. Una vez seleccionado el cableado, dar click al botón "Draw Wiring" para que aparezca la imagen del datalogger y los sensores seleccionados
<img width="582" height="590" alt="image" src="https://github.com/user-attachments/assets/42a0635f-e338-4419-a0f2-42681f2703d9" />

4. Si se quiere que aparezca un cajetín, seleccionar el checkbox "Show Title Block".
<img width="652" height="422" alt="image" src="https://github.com/user-attachments/assets/e73a4234-629e-4509-9789-f31daa69d4ff" />
<img width="600" alt="image" src="https://github.com/user-attachments/assets/22b0e728-eb4d-45a7-a127-b849b9745df2" />

5. Si se quiere agregar el diagrama de conexión de un regulador, panel solar y batería, seleccionar el checkbox "Show regulator"
<img width="600" alt="image" src="https://github.com/user-attachments/assets/4691ec2b-3de2-47f7-a4c8-27d1ef6fafe2" />

6. Para guardar el diagrama como una imagen (.png), dar click al botón "Save as image"

7. Si se quieren agregar labels adicionales, ir a Tools > Add Tag. Estas se pueden arrastrar para moverlas y se borran con click derecho

<img width="250" height="200" alt="image" src="https://github.com/user-attachments/assets/d6a218dc-7af4-4652-83bb-e10fc5f32c40" />

8. El diagrama se puede realizar en modo compacto en caso que existan muchos sensores y se necesite una representación más perqueña. PAra esto se marca el checkbox "Compact Mode" y aparecerán solo las descripciones de cada cable. 

<img width="800" alt="image" src="https://github.com/user-attachments/assets/6f5a2fbb-dd0a-46fe-bbc1-06a02318df72" />



# Editar diagrama

En caso de que se requiera cambiar la conexión de algún cable a otro puerto, ir a "Tools" en la barra de menú y "Edit". El nombre de los puertos tienen la convención TipoDePuerto_NúmeroDePuerto. Click [aquí](https://github.com/natigb/CS_AutoWiring/wiki/D.-Pin-Names) para ver el nombre de los pines.

<img width="233" height="201" alt="image" src="https://github.com/user-attachments/assets/954395b2-2ac2-4c97-9a2e-bacaa993ccf5" />

# Agregar nuevo sensor
Para agregar un nuevo sensor, dar click en Tools > Add Sensor. Por cada sensor se pueden agregar protocolos de conexión con el datalogger y por cada protocolo se agregan los cables con su color y el respectivo puerto al que está conectado. 
<img width="800" alt="image" src="https://github.com/user-attachments/assets/0e40e3ab-964e-46d1-8852-efe132253030" />

Para que se actualicen los sensores, es necesario reiniciar el programa por medio de File > Restart Program.

<img width="396" height="370" alt="image" src="https://github.com/user-attachments/assets/4d12a8b6-afde-45a1-b9a4-1377c50d9f30" />

# Dibujo manual de cables

Para ver las instrucciones del dibujo manual de cables click [aquí](https://github.com/natigb/CS_AutoWiring/wiki/E.-Dibujo-manual-de-cables)
