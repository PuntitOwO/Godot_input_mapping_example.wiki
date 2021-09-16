# Set custom keys
El botón `set custom keys` llama a la función `set_custom_keys` de Main.gd, que realiza el siguiente proceso por cada acción:

1. Muestra un mensaje esperando que el usuario presione la tecla que desea asignar.
2. Cuando recibe el input, utiliza `InputEventKey` e `InputMap` para asignar el evento a la acción.
3. Envía la información guardada al nodo `InputAutoLoader` para que almacene el evento.
4. Actualiza el texto que muestra el nombre de la tecla asociada a la acción.

# Clear custom keys
El botón `clear custom keys` llama a la función `restore_custom_keys` de Main.gd, que realiza el siguiente proceso:

1. Elimina los eventos personalizados volviendo a cargar las acciones desde la configuración global.
2. Elimina los eventos personalizados almacenados en el nodo `InputAutoLoader`.
3. Actualiza el texto que muestra el nombre de la tecla asociada a la acción.

# Save custom keys
El botón `save custom keys` llama a la función `save_custom_keys` de Main.gd, que a su vez llama a la función `save_events_to_file` de `InputAutoLoader`.