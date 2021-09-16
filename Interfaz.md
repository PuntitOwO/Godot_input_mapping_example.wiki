# Descripción de la interfaz del proyecto
El proyecto corriendo se ve así:

![interfaz](https://user-images.githubusercontent.com/69210614/133680381-44c8ef85-7d6e-4621-9022-aa29b1ed3d98.png)

Como se puede ver, en la interfaz hay 5 acciones (UP, DOWN, LEFT, RIGHT, ACTION) y cada una tiene _un evento_ (una tecla) asociada por defecto, además de un espacio disponible para otro evento.<sup>[1](#explicacion)</sup>
Luego, hay rectángulos de color rojo, que cambian a verde si la acción está siendo presionada. Por último, hay 3 botones con distintas funciones.

## Botones
Existen 3 botones, que permiten las siguientes acciones:

* [[Set custom keys|Funcionamiento#set-custom-keys]]: Inicia la secuencia de personalización de controles.
* [[Clear custom keys|Funcionamiento#clear-custom-keys]]: Elimina los controles personalizados actuales.
* [[Save custom keys|Funcionamiento#save-custom-keys]]: Guarda la configuración actual de controles personalizados.

<a name="explicacion">1</a>: En configuraciones se pueden agregar muchos eventos para cada acción, esto solo se refiere a los eventos agregados por código.