# Estructura de archivos
Polka-php básicamente se conforma de 2 capetas principales, la de nombre `aplicacion` y `sistema`.
![imágen estructura de archivos](https://www.dropbox.com/sc/913ojvlj788o7uz/AABkaR9q5Qhzt3ruFf3o6GWra)
Como indican sus nombres, la de `aplicacion` contiene todos los archivos/ficheros necesarios para realizar la aplicación en curso y la de `sistema`, ésta última es la más importante, ya que en ella se encuentran los ficheros que hacen funcionar al Marco de desarrollo Polka-php.
A continuación se describen mejor cada uno de los componentes del directorio.

## Aplicación
La carpeta `aplicación` es dónde se encuentra la aplicación del usuario, en ella se encuentran otros directorios especializados para cada tarea

### Descripción de carpetas dentro de `aplicación`

**ayudas**: Dentro se deben alojar los ficheros que su vez contienen las funciones públicas para su posterior utilización por el sistema.

**configuracion**: Contiene los ficheros de configuraciones, como ser configuración de la aplicación desarrollándose, la configuración de base de datos, la de vistas, etc.

**controladores**: Como su nombre indica, contiene todos los controladores de la aplicación en curso.

**ganchos**: Aquí se alojaran las clases que se ejecutarán antes que la propia aplicación (si así lo desea).

**librerias**: En ella se deben alojar la/s librería/s construída/s por el usuario.

**modelos**: Es dónde debe alojarse el/los modelo/s que utilizará la aplicación en cuestión.

**seguimiento**: En ésta se guardará el reporte de seguimiento (éste reporte es un archivo .txt que contendrá un informe sobre la ejecución de la aplicación).

**vistas**: Debe/Contiene todas las secciones, temas y elementos que conforman las vistas, tenga en cuenta que las vistas están clasificadas en Secciones->Temas->(img,js,css,etc...), por ejemplo puede haber una sección publica o delantera y otra de administración. cada una de estas secciones tiene sus propios temas y elementos tales como img, js, css, etc..., todo esto es configurado en su propio archivo de configuración de la carpeta configuración..