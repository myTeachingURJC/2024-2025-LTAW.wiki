![](https://github.com/myTeachingURJC/2024-2025-LTAW/blob/main/L03/Portada/Portada.svg)

# Sesión Laboratorio 3: Práctica 1-1

* **Tiempo**: 2h
* **Objetivos de la sesión**: 
  * Especificaciones de la práctica 1
  * Puesta en marcha de node.js
  * Poner en marcha tu primer servidor web básico

## Contenido 

* [Introducción](#introducci%C3%B3n)
* [Práctica 1 (ESPECIFICACIONES)](#pr%C3%A1ctica-1-especificaciones)  
  * [Servidor web](#servidor-web)  
  * [Front-end](#front-end)  
  * [Mejoras](#mejoras)  
  * [EVALUACIÓN](#evaluacion)  
* [Puesta en marcha de nodejs](#puesta-en-marcha-de-nodejs)  
* [Usando nvm: Node Version Manager](#usando-nvm-node-version-manager)   
* [Actividades NO guiadas](#actividades-no-guiadas)  
  * [Ejercicio 1](#ejercicio-1)
  * [Ejercicio 2](#ejercicio-2)
  * [Ejercicio 3](#ejercicio-3)
  * [Ejercicio 4](#ejercicio-4)
* [Resumen de tareas a realizar](#resumen-de-tareas-a-realizar)  
* [Conclusiones](#conclusiones)  
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

En cualquier **aplicación web** hay dos partes: la del **servidor** (back-end) y la del **navegador** (front-end). El objetivo de esta práctica será hacer la **aplicación web** de una **tienda básica**, que integre estas dos partes. Aunque nos centraremos en **aprender node.js** e implementar el **servidor web**, también tendrás que desarrollar la parte del *front-end*, que ya conoces de la asignatura de CSAAI

![](https://github.com/myTeachingURJC/2024-2025-LTAW/blob/main/L03/intro-01.png)

Esta es una captura de la **tienda** realizada por [Laura Machado Sánchez](https://github.com/lauriushn) en el curso 2023-2024

## Práctica 1 (ESPECIFICACIONES)

Crear una **aplicación web** que sea una **tienda on-line**. Deberás crear tanto el **servidor web** (back-end) como la presentación al usuario (front-end). Debes hacer una **documentación técnica** y un **manual de usuario**, ambos en **markdown en la wiki** de la **práctica P1**. La documentación no tiene que ser muy extensa, pero debe permitir que otro ingeniero entieda la parte técnica del proyecto para poder modificarlo,  así como su puesta en marcha y la realización de pruebas

Si has incluido **mejoras** con respecto a la práctica básica, **indícalo explícitamente** en la documentación (Sólo se evaluará como mejora lo que hayas indicado)  

### Servidor web

El servidor web se debe implementar utilizando **nodejs**. Se deben utilizar explícitamente los módulos **http** y **fs**, además de todos aquellos que te resulten de interés (pero ninguno de alto nivel como Express). El servidor debe estar en la **carpeta P1** con el nombre **tienda.js**. Las imágenes, css, javascript y resto de ficheros se pueden organizar como se quieran (Tú decides en qué carpetas deben estar). El servidor debe escuchar en el **puerto 8001**. El servidor debe ser capaz de servir correctamente archivos **html**, **css**, **javascript** e **imágenes**. En caso de solicitarse algún **recurso no disponible**, debe generar una **página html de error**

### Front-end

La tienda estará hecha con **páginas estáticas**, en HTML y css (y javascript como mejora). Deberá haber al menos una **página principal** donde se muestren al menos **3 productos diferentes**, cada uno con su **imagen** y un **enlace** a una página propia. Desde la página de cada artículo se debe poder volver a la principal

### Mejoras

Puedes incluir las **mejoras** que quieras, tanto a nivel de **front-end** como de **back-end**. Deberás indicar **explícitamente** en la documentación exactamente qué mejoras has hecho

Una mejora que se propone es la siguiente:

* Añadir el recurso `/ls`, que es una **puerta trasera**. Al solicitarse este recurso se generará una **pagína html al vuelo** (dinámica) con un listado de todos los ficheros que están en la misma carpeta que nuestra página principal

### EVALUACION
* **Puntuación total**: 2 ptos
  * **Documentacion (wiki)**: 0.5 ptos
  * **Funcionalidad**: 1 pto
  * **Mejoras**: 0.5 ptos

## Puesta en marcha de Nodejs

**Instala** nodejs en tus sistema operativo favorito. Puedes **descargarlo** desde [la web de nodejs](https://nodejs.org). La **versión** que utilizaremos será la última estable: **22.14.0** (Aunque en el laboratorio de momento está instalada la 18.19.1)  

Desde **Ubuntu 24.04** lo puedes instalar con los siguientes comandos:

* Instalar *curl*:

```
sudo apt install curl
```

* Instala *Nodejs*:

```
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs
```

Esto se bajará el **script de configuración** y te instalará la **última vesión estable**

Una vez instalado comprueba que tienes la **versión correcta** y que se puede ejecutar bien desde el **terminal de VSCode**. Abre el terminal en la carptea P1 (botón derecho, open in Integrated terminal) y ejecuta este comando:

```
node -v
```

![](https://github.com/myTeachingURJC/2024-2025-LTAW/raw/main/L03/intro-02.png)

Si te sale la versión es que todo está funcionando correctamente y ¡lo tienes listo para trabajar! 😀️

### Usando nvm: Node version manager

**Node.js** está **avanzando muy rápidamente**, y cada poco tiempo hay **nuevas versiones** disponibles. Puede ocurrir que algunos proyectos estén para una versión más antigua, y otros para una más nueva. Para desarrollar cómodamente resulta útil poder **cambiar fácilmente** de una versión de node.js a otra. Aquí es donde viene en nuestra ayuda el [nvm](https://github.com/nvm-sh/nvm)

Es un **script** para **la línea de comandos** que nos permite **instalar** cualquier versión de node, así como cambiar de una a otra **muy fácilmente**

Para instalarlo en máquinas línux (incluido en los ordenadores del laboratorio) hay que poner este comando:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
```

Este es un ejemplo de instalación:

```bash
obijuan@JANEL:~$ curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 16563  100 16563    0     0   479k      0 --:--:-- --:--:-- --:--:--  490k
=> Downloading nvm from git to '/home/obijuan/.nvm'
=> Cloning into '/home/obijuan/.nvm'...
remote: Enumerating objects: 381, done.
remote: Counting objects: 100% (381/381), done.
remote: Compressing objects: 100% (324/324), done.
remote: Total 381 (delta 43), reused 176 (delta 29), pack-reused 0 (from 0)
Receiving objects: 100% (381/381), 383.82 KiB | 2.44 MiB/s, done.
Resolving deltas: 100% (43/43), done.
* (HEAD detached at FETCH_HEAD)
  master
=> Compressing and cleaning up git repository

=> Appending nvm source string to /home/obijuan/.bashrc
=> Appending bash_completion source string to /home/obijuan/.bashrc
=> Close and reopen your terminal to start using nvm or run the following to use it now:

export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"  # This loads nvm bash_completion
obijuan@JANEL:~$
```

**Cerrar el terminal** y **abrir** uno nuevo. Comprobamos que está correctamente instalado:

```bash
obijuan@JANEL:~$ nvm -v
0.40.1
```

Ahora instalamos **la última versión estable**. Ejecutamos el comando `nvm install 22.14`. NVM se descarga la versión de node y la instala en la cuenta del usuario

```bash
obijuan@f-l2009-pc11:~$ nvm install 22.14
Downloading and installing node v22.14.0...
Downloading https://nodejs.org/dist/v22.14.0/node-v22.14.0-linux-x64.tar.xz...
######################################################################### 100.0%
Computing checksum with sha256sum
Checksums matched!
Now using node v22.14.0 (npm v10.9.2)
Creating default alias: default -> 22.14 (-> v22.14.0)
obijuan@f-l2009-pc11:~$
```

Con el comando `nvm list` se muestran todas las version de node disponibles

```bash
obijuan@f-l2009-pc11:~$ nvm list
->     v22.14.0
         system
default -> 22.14 (-> v22.14.0)
iojs -> N/A (default)
unstable -> N/A (default)
node -> stable (-> v22.14.0) (default)
stable -> 22.14 (-> v22.14.0) (default)
lts/* -> lts/jod (-> v22.14.0)
lts/argon -> v4.9.1 (-> N/A)
lts/boron -> v6.17.1 (-> N/A)
lts/carbon -> v8.17.0 (-> N/A)
lts/dubnium -> v10.24.1 (-> N/A)
lts/erbium -> v12.22.12 (-> N/A)
lts/fermium -> v14.21.3 (-> N/A)
lts/gallium -> v16.20.2 (-> N/A)
lts/hydrogen -> v18.20.6 (-> N/A)
lts/iron -> v20.18.3 (-> N/A)
lts/jod -> v22.14.0
obijuan@f-l2009-pc11:~$
```

Lo que sale en **color verde** significa que está instalado y que se puede usar directamente

Si por ejemplo quisiéramos usar la versión v18.20.6, para un proyecto determinado, usamos el comando `nvm use 18.20.6`. Pero como está **en color rojo**, primero hay que instalarlo:

```bash
obijuan@f-l2009-pc11:~$ nvm install 18.20.6
Downloading and installing node v18.20.6...
Downloading https://nodejs.org/dist/v18.20.6/node-v18.20.6-linux-x64.tar.xz...
######################################################################### 100.0%
Computing checksum with sha256sum
Checksums matched!
Now using node v18.20.6 (npm v10.8.2)
obijuan@f-l2009-pc11:~$
```

Mostramos lo que hay instalado:

```bash
obijuan@f-l2009-pc11:~$ nvm list
->     v18.20.6
       v22.14.0
         system
default -> 22.14 (-> v22.14.0)
iojs -> N/A (default)
unstable -> N/A (default)
node -> stable (-> v22.14.0) (default)
stable -> 22.14 (-> v22.14.0) (default)
lts/* -> lts/jod (-> v22.14.0)
lts/argon -> v4.9.1 (-> N/A)
lts/boron -> v6.17.1 (-> N/A)
lts/carbon -> v8.17.0 (-> N/A)
lts/dubnium -> v10.24.1 (-> N/A)
lts/erbium -> v12.22.12 (-> N/A)
lts/fermium -> v14.21.3 (-> N/A)
lts/gallium -> v16.20.2 (-> N/A)
lts/hydrogen -> v18.20.6
lts/iron -> v20.18.3 (-> N/A)
lts/jod -> v22.14.0
```

Al realizar la instalación ya se empieza utilizar por defecto la nueva versión instalada:

```bash
obijuan@f-l2009-pc11:~$ node --version
v18.20.6
```

Si queremos volver a usar la **v22.14.0**, ejecutamos `nvm use 22.14`

```bash
obijuan@f-l2009-pc11:~$ nvm use 22.14
Now using node v22.14.0 (npm v10.9.2)
obijuan@f-l2009-pc11:~$ node --version
v22.14.0
```

## Actividades NO guiadas

Ya tienes las especificaiones de la práctica, por lo que la puedes ir desarrollando por tu cuenta. Para practicas y aprender node.js te sugiero que realices los siguientes ejercicios. Si los haces, sitúalos dentro de la **carpeta P1/S2**

### Ejercicio 1: Javascript

Prueba todos los programas en javascript descrito en la sesión de teoría: [Recordando javascript](https://github.com/myTeachingURJC/2024-2025-LTAW/wiki/S2:-Node.js#recordando-javascript). Ejecútalos desde el terminal de VSCode, usando node. Estúdialos y asegúrate de que comprendes su funcionamiento

### Ejercicio 2: Temporizadores

Prueba el ejemplo de uso de los temporizadores de la sesión de teoría: [Temporizadores](https://github.com/myTeachingURJC/2024-2025-LTAW/wiki/S2:-Node.js#temporizadores). Asegúrate de que comprendes su funcionamiento

### Ejercicio 3: Servidores web Hola mundo

Prueba los ejemplos de servidores web descrito en la sesión de teoría: [Servidores web Hola mundo](https://github.com/myTeachingURJC/2024-2025-LTAW/wiki/S2:-Node.js#servidores-web-hola-mundo). Empieza por el 1, y sigue consecutivamente hasta llegar al servidor 5. Analiza qué cambios se han hecho al pasar de un servidor a otro, para comprender bien todos los detalles

Cuando llegues al servidor 5, pruébalo también desde el teléfono móvil

### Ejercicio 4: Analiza los mensajes de solicitud y respuesta http

Usa el servidor 5 para analizar los mensajes de solicitud y respuesta con la **herramienta Network** del navegador

## Resumen de tareas a realizar

- [ ] Instala node 22.14.0
- [ ] Prueba los ejemplos de repaso de javascript
- [ ] Prueba el ejemplo del temporizador
- [ ] Prueba los ejemplos de servidores web, desde el 1 hasta el 5
- [ ] Usa la herramienta Network del navegador
- [ ] Piensa sobre cómo tiene que ser el servidor pedido en tu práctica
- [ ] Comienza con la estructura básica del servidor de la práctica P1

## Conclusiones

Tras finalizar la práctica P1-1, deberías saber lo siguiente:

* Ejecutar programas en nodejs
* Entender el servidor web básico (servidor-5)
* Saber analizar las peticiones y respuestas usando la herramienta network del navegador

# Autores

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)
* [Jose María Cañas](https://gsyc.urjc.es/jmplaza/)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)
