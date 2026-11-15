
---
layout: default

---

# Práctica: Despliegue de Apache en Docker sobre AWS EC2

## 1. Introducción

En esta práctica he desplegado un servidor web Apache dentro de un contenedor Docker utilizando una instancia EC2 de Amazon Web Services (AWS).

El objetivo ha sido crear una máquina virtual en la nube, instalar Docker, ejecutar Apache y publicar una página web propia para poder acceder a ella desde Internet.

Además, he creado una imagen Docker personalizada mediante un Dockerfile, incluyendo directamente mi página web.

## 2. Creación de la instancia EC2

En primer lugar, he accedido a AWS Academy Learner Lab y he iniciado el laboratorio. Después, he entrado en el servicio EC2 para crear una nueva instancia.

La he configurado con las siguientes características:

- **Nombre:** apache-docker.
- **Sistema operativo:** Ubuntu Server 24.04 LTS.
- **Tipo de instancia:** t2.micro.
- **Región:** us-east-1 (Norte de Virginia).
- **Par de claves:** vockey.

He utilizado el par de claves que proporciona AWS Academy Learner Lab para poder conectarme posteriormente a la instancia.

<img src="img/02-configuracion-ubuntu.png" alt="Selección de Ubuntu Server 24.04 LTS y tipo de instancia t2.micro" width="600">

### 2.1. Configuración del grupo de seguridad

Durante la creación de la instancia he configurado un grupo de seguridad para controlar las conexiones entrantes.

He añadido dos reglas:

- **SSH (puerto 22):** para poder acceder remotamente a la máquina.
- **HTTP (puerto 80):** para permitir el acceso a la página web desde cualquier navegador.

<img src="img/03-grupo-seguridad.png" alt="Configuración inicial de las reglas SSH y HTTP del grupo de seguridad" width="600">

Una vez creada la instancia, he comprobado que aparecía con el estado Running (en ejecución).

<img src="img/04-instancia-running.png" alt="Instancia apache-docker en estado Running" width="600">

## 3. Conexión a la instancia mediante SSH

Para acceder a la máquina virtual he utilizado AWS CloudShell, desde donde he establecido una conexión SSH con la instancia EC2.

El comando utilizado ha sido:

```bash
ssh -i ~/.ssh/labsuser.pem ubuntu@IP_PUBLICA
```

He sustituido IP_PUBLICA por la dirección IPv4 pública que AWS había asignado a la instancia.

Una vez establecida la conexión, he podido trabajar directamente desde el terminal de Ubuntu.

<img src="img/05-conexion-ssh.png" alt="Conexión SSH establecida con la instancia Ubuntu" width="600">

## 4. Instalación de Docker

Una vez dentro de Ubuntu, he actualizado los paquetes del sistema e instalado Docker.

Primero he ejecutado:

```bash
sudo apt update
```

Después he instalado Docker:

```bash
sudo apt install -y docker.io
```

A continuación, he iniciado el servicio y configurado su inicio automático:

```bash
sudo systemctl enable --now docker
```

También he añadido el usuario ubuntu al grupo docker para poder ejecutar los comandos sin tener que utilizar sudo:

```bash
sudo usermod -aG docker ubuntu
```

Para aplicar este cambio, he cerrado la sesión SSH y he vuelto a conectarme.

Por último, he comprobado que Docker se había instalado correctamente con:

```bash
docker --version
```

La versión instalada ha sido Docker 29.1.3.

<img src="img/06-version-docker.png" alt="Comprobación de la versión de Docker instalada" width="600">

## 5. Creación de la página web

Después de instalar Docker, he creado una carpeta llamada web para guardar los archivos de la página.

Para ello, he ejecutado:

```bash
mkdir -p ~/web && cd ~/web
```

Dentro de esta carpeta he creado un archivo llamado index.html con un mensaje de bienvenida:

```bash
echo "<h1>Hola desde Apache en Docker en AWS</h1>" | sudo tee index.html
```

Esta será la página que servirá Apache cuando el servidor esté funcionando.

<img src="img/07-creacion-pagina-html.png" alt="Creación de la carpeta web y del archivo index.html" width="600">

## 6. Despliegue de Apache mediante Docker

Para poner en marcha el servidor web he utilizado la imagen oficial de Apache, llamada httpd:2.4, disponible en Docker Hub.

He ejecutado el siguiente comando:

```bash
docker run -d \
  --name mi-apache \
  -p 80:80 \
  -v ~/web:/usr/local/apache2/htdocs/ \
  --restart unless-stopped \
  httpd:2.4
```

Con este comando he creado un contenedor llamado mi-apache y he configurado el puerto 80 para que se pueda acceder al servidor desde Internet.

También he conectado la carpeta web de Ubuntu con el directorio donde Apache almacena sus páginas. De esta forma, Apache puede mostrar el archivo index.html que he creado anteriormente.

Además, he añadido la opción `--restart unless-stopped` para que el contenedor pueda reiniciarse automáticamente cuando sea necesario, siempre que no se haya detenido manualmente.

Durante el proceso, Docker ha descargado la imagen oficial de Apache y ha creado el contenedor.

<img src="img/08-lanzamiento-apache.png" alt="Descarga de la imagen httpd:2.4 y creación del contenedor Apache" width="600">

Para comprobar que el contenedor estaba funcionando, he ejecutado:

```bash
docker ps
```

En el resultado he podido comprobar que el contenedor mi-apache estaba activo y que el puerto 80 se encontraba publicado correctamente.

<img src="img/09-contenedor-activo.png" alt="Comprobación del contenedor mi-apache en ejecución" width="600">

También he comprobado que Apache respondía desde la propia máquina virtual utilizando:

```bash
curl localhost
```

El comando ha devuelto el contenido HTML de mi página web.

<img src="img/10-prueba-curl.png" alt="Respuesta de Apache al ejecutar curl localhost" width="600">

Por último, he abierto la dirección IP pública de la instancia en el navegador. Así he podido comprobar que la página se mostraba correctamente desde Internet.

<img src="img/11-web-apache-navegador.png" alt="Página web de Apache funcionando en el navegador" width="600">

## 7. Creación de una imagen Docker propia

Después de comprobar que Apache funcionaba correctamente, he creado una imagen Docker personalizada que incluye directamente mi página web.

Para ello, he creado un archivo llamado Dockerfile dentro de la carpeta web.

Su contenido es el siguiente:

```dockerfile
FROM httpd:2.4
COPY ./index.html /usr/local/apache2/htdocs/
```

La primera instrucción indica que voy a utilizar la imagen oficial de Apache como base.

La segunda copia el archivo index.html al directorio donde Apache almacena las páginas web.

<img src="img/12-dockerfile.png" alt="Contenido del Dockerfile con las instrucciones FROM y COPY" width="600">

### 7.1. Construcción de la imagen

Una vez creado el Dockerfile, he construido mi propia imagen utilizando el comando:

```bash
docker build -t mi-apache-img .
```

Con este comando Docker ha leído las instrucciones del Dockerfile y ha generado una nueva imagen llamada mi-apache-img.

La construcción ha finalizado correctamente y se ha creado la imagen con la etiqueta latest.

<img src="img/13-construccion-imagen.png" alt="Resultado de la construcción de la imagen personalizada mi-apache-img" width="600">

### 7.2. Ejecución del nuevo contenedor

Como el contenedor anterior estaba utilizando el puerto 80, primero lo he eliminado para poder crear el nuevo:

```bash
docker rm -f mi-apache
```

Después he iniciado otro contenedor utilizando la imagen que acababa de construir:

```bash
docker run -d --name mi-apache -p 80:80 --restart unless-stopped mi-apache-img
```

De esta forma, Apache ya no depende de una carpeta externa para mostrar la página, porque el archivo index.html está incluido directamente dentro de la imagen.

Para comprobar que el nuevo contenedor estaba funcionando, he vuelto a ejecutar:

```bash
docker ps
```

He comprobado que aparecía mi-apache-img como imagen utilizada, que el contenedor estaba activo y que el puerto 80 seguía publicado correctamente.

<img src="img/14-contenedor-imagen-propia.png" alt="Contenedor mi-apache funcionando a partir de la imagen personalizada" width="600">

Finalmente, he vuelto a abrir la dirección IP pública de la instancia en el navegador para comprobar que la página seguía funcionando después de sustituir el contenedor inicial por el nuevo.

<img src="img/15-web-imagen-propia.png" alt="Página web de Apache funcionando con la imagen Docker personalizada" width="600">

## 8. Seguridad y apagado de la instancia

Una vez terminadas las pruebas, he vuelto a revisar las reglas del grupo de seguridad para dejar el acceso SSH más restringido.

He cambiado el origen de la regla SSH para que solo permita conexiones desde mi propia dirección IP. En cambio, he mantenido la regla HTTP abierta a cualquier origen, ya que es necesario para que la página web pueda consultarse desde Internet.

Por último, he detenido la instancia EC2 para no mantener la máquina encendida cuando no la estoy utilizando.

He elegido la opción Stop (Detener instancia) en lugar de Terminate (Terminar instancia), ya que de esta forma se conserva la máquina virtual y puedo volver a utilizarla más adelante.

<img src="img/16-instancia-detenida.png" alt="Instancia apache-docker detenida al finalizar la práctica" width="600">

