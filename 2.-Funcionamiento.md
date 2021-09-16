# Set custom keys
El botón `set custom keys` llama a la función `set_custom_keys` de Main.gd, que realiza el siguiente proceso por cada acción:

1. Muestra un mensaje esperando que el usuario presione la tecla que desea asignar.
2. Cuando recibe el input, utiliza `InputEventKey` e `InputMap` para asignar el evento a la acción.
3. Envía la información guardada al nodo `InputAutoLoader` para que almacene el evento con `save_event`.
4. Actualiza el texto que muestra el nombre de la tecla asociada a la acción.

# Clear custom keys
El botón `clear custom keys` llama a la función `restore_custom_keys` de Main.gd, que realiza el siguiente proceso:

1. Elimina los eventos personalizados volviendo a cargar las acciones desde la configuración global.
2. Elimina los eventos personalizados almacenados en el nodo `InputAutoLoader`.
3. Actualiza el texto que muestra el nombre de la tecla asociada a la acción.

# Save custom keys
El botón `save custom keys` llama a la función `save_custom_keys` de Main.gd, que a su vez llama a la función `save_events_to_file` de `InputAutoLoader`.

# InputAutoLoader
Aquí es donde sucede la magia. Este es un nodo de AutoCarga (`Proyecto > Configuración del Proyecto > AutoCarga`) que se encarga de almacenar los eventos configurados en la sesión actual, guardarlos en un archivo y cargar el archivo al abrir el proyecto.

### user://
Para almacenar archivos persistentes, la [Documentación de Godot](https://docs.godotengine.org/es/stable/tutorials/io/data_paths.html#user-path-persistent-data) recomienda utilizar la ruta `user://`, por lo que la ruta del archivo con las configuraciones guardadas se encuentra ahí. Para abrir esa carpeta desde el editor, hay que utilizar la opción `Proyecto > Abrir Carpeta de Datos del Proyecto`.

## Funciones
Una breve explicación de lo que hace cada función en `InputAutoLoader.gd`

### ready
La función `ready` busca si el archivo de guardado existe en la ruta configurada, lo abre y carga su información. Con la información cargada llama a `load_inputs`.

En caso de que el archivo no exista, no ocurre nada. En caso de que el archivo no se pueda abrir, imprime el error en la consola.

### load_inputs
Esta función ordena la información cargada desde el archivo. Por cada acción encontrada guarda el nombre de la tecla asociada y llama a `set_event`.

### set_event
Esta función utiliza `InputEventKey` e `InputMap` para asignar el evento a la acción.

### save_event
Esta función almacena los datos del evento recibido para guardarlos eventualmente en el archivo.

### clear_custom_keys
Esta función limpia los eventos recibidos.

### save_events_to_file
Esta función guarda los datos almacenados de los eventos en el archivo de guardado.