## Detalles importantes
Hemos creado una propuesta que se explica a detalle en la página del Wiki: [Pruebas Beta](https://github.com/labexp/osmtracker-fork/wiki/Pruebas-Beta). Esta funcionalidad permite la descarga e instalación de disposiciones personalizadas desde la aplicación. Actualmente, dichas disposiciones son alojadas en el repositorio [osmtracker-android-layouts](https://github.com/labexp/osmtracker-android-layouts) (el cual es tratado como el repositorio por defecto), no obstante, cualquier otro repositorio que cumpla con la estructura que se describe a continuación serviría para tal propósito.  

Si usted desea aprender a cómo crear una disposición personalizada puede visitar la página de la [Wiki de OSMTracker](https://github.com/labexp/osmtracker-android/wiki/), especialmente la sección de [Custom buttons layouts](https://github.com/labexp/osmtracker-android/wiki/Custom-buttons-layouts).

## Estructura de archivos y carpetas dentro del Repositorio  
El Layout creado por los usuarios se cargará en este repositorio (o en otro repositorio de Github que cumpla con las indicaciones). La estructura del repositorio se describe a continuación.  

**Nota:** En la siguiente representación agregamos unos Layouts de ejemplo (`nombre` y `nombre_2`) para así poder explicar mejor la estructura. 
~~~
layouts/...
        nombre/...
               es.xml
        	 en.xml
               nombre_icons/...   <-- contiene todas la imagenes del layout (opcional)
                     icon_1.png
                     icon_2.png
                     icon_3.png
               readme.md   <-- Explicación de iconos, uso, étc.
        nombre_2/...
               fr.xml
               ge.xml
               nombre2_icons/...
                     icon_1.png
                     icon_2.png
                     icon_3.png
               readme.md
        metadata/...
                nombre.xml
                nombre_2.xml
README.md <-- este readme es del repositorio en general              
~~~  
La carpeta `layouts` es el directorio raíz donde todos los demás elementos se guardan (Layouts, imágenes, metadatas, étc).
- Carpetas `nombre/nombre_2`: Estas carpetas representan cada uno de los distintos layouts, el nombre de estas carpetas está determinado por el nombre qué cada usuario le coloque a su Layout. Dentro de ella esta el archivo layout (es.xml, en.xml. étc), la carpeta con los iconos (icons) y el `readme.md`.  

- Archivos `es.xml/en.xml/fr.xml/ge.xml`: Estos archivos son el layout en sus diferentes idiomas, su nombre proviene del código de [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) del idioma en que el Layout se encuentre: Español (es), Inglés (en), Francés (fr), entre otros.

- La carpeta `icons`: Como su nombre lo dice contiene los iconos/imágenes de los Layouts (sin importar los diferentes idiomas). Se recomienda que los iconos sean de 250x250 pixéles.

- Archivo `readme.md`: Este archivo contiene una descripción del archivo (para efectos del repositorio únicamente) dónde se explica brevemente el propósito del Layout y cada uno de sus botones (junto con los iconos y su significado). Puede ver un ejemplo `aquí`(insertar link una vez alguno de los layouts este con la estructura actual).

- Carpeta `metadata`: Carpeta que contiene archivos de metadata (información) de cada Layout.

- Archivo `nombre.xml/nombre_2.xml`: Es un archivo de información de cada Layout (idiomas, descripción, lugar dónde está almacenado), aclarar que solo es un `metadata` para cada Layout (independientemente de la cantidad de idiomas). 

Los datos que contiene son los siguientes:

~~~ 
<metadata>
    <option iso="es" name="Español"> descripción de los objetos que se pueden mapear </option>
    <option iso="en" name="English"> description of the objects you can map with it </option>
    <github username="miusuario" repo="repo_ejemplo" branch="branch_ejemplo" />
</metadata>
~~~  
- `username` es el nombre de usuario `Github` propietario del repositorio en donde se almacena el Layout.
- `repo` es el nombre del repositorio donde se almacena el Layout.
- `branch` es la `rama` donde se encuentra la estructura explicada con anterioridad.

Por último, el archivo `README.md` describe al repositorio y su propósito, además, contiene un índice que apunta a cada uno de los `readme.md` de cada Layout dentro del repositorio. 