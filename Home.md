# Bienvenidos a la wiki del proyecto CitasMedicas

## Tabla de contenidos
* [Descripción](#Descripción)
* [Requerimientos](#Requerimientos)
* [Instalación](#Instalación)
* [Configuración](#Configuración)
* [Uso](#Uso)
* [Contribución](#Contribución)
* [Roadmap](#Roadmap)

## Descripción
El proyecto consiste en una aplicación para dispositivos android desarollada en java en la cual, el cliente pueda tener un listado de sus proximos eventos en su calendario al igual como un pequeño espacio para notas rapidas, dicha información estaria respaldada de forma local en el dispositivo y de forma remota en los servidores de Google.

## Requerimientos
1. Servidor de aplicación: AndroidStudio
2. Base de datos: SQLite
3. API: Google Calendar
4. Java version: JDK 8 version 172
5. Android version: Android 4.0 o superior
6. Requerimientos especiales: Se requiere una conexión estable a internet y una cuenta de Google

## Instalación

Para la correcta realizacion de este repositorio se instalaron los siguientes componentes:

+ JDK 8 en la version mas reciente (en este caso fue la 172 para windows x64)

+ GitHub para escritorio o Git en linea de comando

+ Un IDE con el cual podamos manejar el repositorio de GitHub (en este caso usaremos AndroidStudio)

Para la instalación de la aplicación se puede clonar el repositorio e importarlo para obtener el archivo APK o descargar directamente el archivo APK en la sección de "Relase" de la barra superior o en siguiente enlace https://goo.gl/9vQpJ7.

**Instalación usando codigo fuente** 
+ **Clonar el repositorio**  
```
git clone https://github.com/hjcasasv/CitasMedicas.git
```
+ **Importar a AndroidStudio**  
1. Dar clic en `File -> Open`.
2. Se deberá seleccionar la carpeta donde está el proyecto ya clonado.

+ **Exportar .APK**  
1. Dirigirse a la barra de herramientas de AndroidStudio.
2. Dar click en `Build -> Generate Signed APK`.
3. Crear nueva llave para firmar el APK `Create New` o usar una llave ya existente `Choose existing`.
4. Dar click en `Next` para seleccionar la carpeta de destino y si se producira APK final o en estado Beta.
5. Seleccionar *V2 Full APK Signature*.
6. Dar click en `Finish`.

+ **Ejecutar .APK**  
1. Abrir la carpeta previamente seleccionada y copiar el archivo APK en el dispositivo android en el cual se instalara la aplicación.
2. Abrir el archivo APK directamente en el dispositivo android (*habilitar fuentes desconocidas antes de abrir el archivo*).
3. Tocar `Abrir` al finalizar la instalación del archivo APK en el dispositivo android.

## Configuración
**Instalar ambiente desarrollo**
1. Ir a la pagina de AndroidStudio en el siguiente enlace y descargar la AndroidStudio en su version mas reciente https://goo.gl/v5r6GZ 
2. Seguir los pasos en el instalador
3. Seguir los pasos indicados en la sección de [Instalación](#Instalación) para poder importar el proyecto.

**Realizar pruebas**
1. En el dispositivo android activar modo desarollador
2. Permitir la depuración USB
3. En AndroidStudio ir a `Run-> Run App` y elegir el dispositivo conectado
4. en el dispositivo android aceptar la conexión para la depuración USB tocando la opcion `Permitir`
5. AndroidStudio instalara un APK en estado _debug_ para realizar las pruebas necesarias

## Uso
**Vincular cuenta Google**
1. Abrir aplicación
2. Seleccionar `Citas`
3. Tocar `Permitir` a los pop-up cuando se le soliciten los permisos de lectura
4. Agregar nueva cuenta google o seleccionar una existente

**Actualizar calendario**
1. Abrir aplicación
2. Seleccionar `Citas`
3. Tocar `Sincronizar eventos`

**Agregar notas**
1. Abrir aplicación
2. Seleccionar `Notas`
3. Tocar `+` en la esquina inferior derecha
4. Escribir nota
5. tocar `guardar`

**Modificar nota**
1. Abrir Aplicación
2. Seleccionar `Notas`
3. Tocar nota a modificar
4. Modificar nota
5. Tocar `Guardar`

**Borrar notas**
1. Abrir Aplicación
2. Seleccionar `Notas`
3. Tocar `Seleccionar`
4. Elegir nota a borrar
5. Tocar `Borrar`

## Contribución
**Clonar repositorio**
Usar el siguiente comando para clonar el repositorio
```
git clone https://github.com/hjcasasv/CitasMedicas.git
```
**Crear nuevo branch**

En AndroidStudio ir a `VCS -> Git -> Branches -> New branch`
Ingresar nombre para el nuevo branch
CLick en `Ok`

**Cambiar entre branch**

En AndroidStudio ir a `VCS -> Git -> Branches`
Escoger el branch deseado
Dar click en `Checkout`

**Commit y push request**

En AndroidStudio ir a `VCS -> Commit`
Elegir las carpetas a las que se realizara el commit
Ingresar comentarios del commit
Click en `Commit and push
Confirmar la branch a la que se hara push dando click en `Push request`

**Pull request**

En AndroidStudio ir a `VCS -> Git -> Pull Request`
Dejar las opciones predefinidas y elegir el branch en el cual se hara el pull
Dar click en `Pull`

**Merge Request**

En AndroidStudio ir a `VCS -> Git -> Merge changues`
Elegir la branch con la que se hara merge
Dar click en `Merge`

## Roadmap
**Futuros requerimientos**
1. Conexión con diferentes servidores de calendario (outlook, icloud, etc).
2. Integración con dispositivos iOS
