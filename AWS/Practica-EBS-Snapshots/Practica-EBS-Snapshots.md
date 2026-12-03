---
layout: default

---
# Práctica AWS — EBS y Snapshots

## 1. Objetivo

En esta práctica he trabajado con **Amazon EBS (Elastic Block Store)** para crear un volumen de almacenamiento, asociarlo a una instancia EC2, formatearlo y montarlo en Linux.

Después he creado un **Snapshot** del primer volumen y he utilizado esa copia para crear un segundo volumen de mayor capacidad. Finalmente, he comprobado que los datos se conservan y he ampliado el sistema de archivos para aprovechar todo el espacio disponible.

## 2. Conexión a la instancia EC2 mediante SSH

La práctica se ha realizado desde Windows, utilizando CMD y SSH para conectarme a la instancia EC2 de Amazon Linux 2023.

Primero comprobé que OpenSSH estaba disponible en Windows:

```bash
ssh -V
```

Después generé un par de claves SSH:

```bash
ssh-keygen -t ed25519
```

Se creó una clave privada (`id_ed25519`) y una clave pública (`id_ed25519.pub`). La clave privada permanece en el ordenador y la pública se utiliza para autorizar la conexión.

Como la instancia no tenía una clave SSH asociada al crearla, preparé el acceso añadiendo mi clave pública al archivo `authorized_keys` del usuario `ec2-user`.

Una vez configurado el acceso, me conecté desde CMD con:

```bash
ssh -i "%USERPROFILE%\.ssh\id_ed25519" ec2-user@54.83.168.214
```

Con este comando indiqué la clave privada que debía utilizar SSH y la dirección IP pública de la instancia.

Una vez conectada, los comandos siguientes se ejecutaron directamente en la terminal Linux de la instancia.

## 3. Crear el primer volumen EBS (EBS1)

Desde la consola de AWS entré en **EC2 → Volumes → Create volume** y configuré el primer volumen:

- **Nombre:** EBS1
- **Tipo:** gp3 (SSD de uso general)
- **Tamaño:** 10 GiB
- **Zona de disponibilidad:** us-east-1a

Es importante crear el volumen en la misma zona de disponibilidad que la instancia EC2 para poder asociarlo.

<img src="img/01-ebs1-creado.png" alt="Primer volumen EBS1 creado con una capacidad de 10 GiB" width="600">

### Asociar EBS1 a la instancia

Seleccioné EBS1 y utilicé **Actions → Attach volume**.

Elegí la instancia Lab Instance y el nombre de dispositivo `/dev/sdf`.

Cuando terminó la operación, el volumen pasó al estado **In-use**, lo que indica que está asociado a la instancia.

<img src="img/02-ebs1-asociado.png" alt="Volumen EBS1 asociado a la instancia EC2" width="600">

## 4. Identificar y preparar el primer volumen

### Identificar el dispositivo

Una vez dentro de la instancia mediante SSH, ejecuté:

```bash
lsblk
```

Este comando muestra los dispositivos de almacenamiento y sus puntos de montaje.

También utilicé:

```bash
lsblk -f
```

Este segundo comando permite consultar el sistema de archivos de cada dispositivo.

En mi instancia, el disco raíz era `nvme0n1` y el nuevo volumen EBS1 aparecía como `nvme1n1`.

Es importante identificar correctamente el disco antes de formatearlo para no modificar el disco principal de la instancia.

<img src="img/03-identificar-ebs1.png" alt="Identificación del volumen EBS1 como dispositivo nvme1n1 sin sistema de archivos" width="600">

### Formatear EBS1

El volumen estaba vacío y todavía no tenía ningún sistema de archivos. Por eso creé uno de tipo ext4:

```bash
sudo mkfs -t ext4 /dev/nvme1n1
```

Este comando prepara el volumen para poder almacenar archivos.

**Importante:** `mkfs` crea un sistema de archivos y puede borrar los datos existentes. Solo debe utilizarse cuando el volumen está vacío o cuando se quiere borrar su contenido.

<img src="img/04-ebs1-formateado.png" alt="Creación del sistema de archivos ext4 en EBS1" width="600">

### Crear el punto de montaje

Creé el directorio donde quería acceder al volumen:

```bash
sudo mkdir -p /mnt/data-store1
```

El directorio funciona como punto de montaje: es la carpeta desde la que se podrá acceder al contenido del volumen.

### Montar el volumen

A continuación, monté el dispositivo:

```bash
sudo mount /dev/nvme1n1 /mnt/data-store1
```

Con `mount` se conecta el sistema de archivos del volumen a un directorio de Linux.

Para comprobar que estaba montado, ejecuté:

```bash
df -h
```

Este comando muestra el tamaño, el espacio utilizado y el espacio disponible en los sistemas de archivos montados. En el resultado aparecía EBS1 en `/mnt/data-store1`, con un tamaño aproximado de 9,8 GiB.

<img src="img/05-ebs1-montado.png" alt="Comprobación de EBS1 montado en /mnt/data-store1 mediante df -h" width="600">

### Crear una carpeta de prueba

Para comprobar posteriormente que el Snapshot conservaba los datos, creé una carpeta:

```bash
sudo mkdir /mnt/data-store1/carpeta-lab
```

Después comprobé que existía:

```bash
ls -la /mnt/data-store1
```

El resultado mostraba la carpeta `carpeta-lab`.

<img src="img/06-carpeta-lab-creada.png" alt="Carpeta carpeta-lab creada dentro del volumen EBS1" width="600">

## 5. Crear un Snapshot de EBS1

Un **Snapshot** es una copia de seguridad de un volumen EBS en un momento determinado.

Desde la consola de AWS seleccioné EBS1 y elegí **Actions → Create snapshot**.

Añadí la descripción `Snapshot de EBS1` y creé la copia.

Después entré en **EC2 → Snapshots** y comprobé que el estado había cambiado a **Completed** y que el progreso era del 100 %.

El Snapshot creado fue:

- **ID:** `snap-0d755e2afef1abefd`
- **Volumen de origen:** EBS1
- **Tamaño:** 10 GiB
- **Estado:** Completed

Los Snapshots permiten conservar los datos de un volumen y utilizarlos posteriormente para crear otro volumen o recuperar información.

<img src="img/07-snapshot-ebs1-completado.png" alt="Snapshot de EBS1 completado al 100 por ciento" width="600">

## 6. Crear el segundo volumen EBS2 desde el Snapshot

Una vez completado el Snapshot, lo seleccioné y utilicé **Actions → Create volume from snapshot**.

Configuré el nuevo volumen con estos datos:

- **Nombre:** EBS2
- **Tipo:** gp3
- **Tamaño:** 15 GiB
- **Zona de disponibilidad:** us-east-1a
- **Snapshot de origen:** `snap-0d755e2afef1abefd`

La diferencia principal es que EBS2 tiene una capacidad de 15 GiB, mientras que EBS1 tenía 10 GiB.

Al crear un volumen desde un Snapshot se recuperan los datos y el sistema de archivos que contenía el volumen original.

<img src="img/08-ebs2-creado.png" alt="Segundo volumen EBS2 creado desde el Snapshot con 15 GiB" width="600">

### Asociar EBS2 a la instancia

Seleccioné EBS2 y elegí **Actions → Attach volume**.

Lo asocié a la misma instancia EC2 utilizando el nombre de dispositivo `/dev/sdg`.

Una vez asociado, su estado pasó a **In-use**.

<img src="img/09-ebs2-asociado.png" alt="Volumen EBS2 de 15 GiB asociado a la instancia EC2" width="600">

## 7. Montar y comprobar EBS2

### Identificar el nuevo dispositivo

Volví a la terminal SSH y ejecuté:

```bash
lsblk
```

El resultado mostraba los siguientes dispositivos:

- `nvme0n1`: disco principal de la instancia.
- `nvme1n1`: EBS1 de 10 GiB.
- `nvme2n1`: EBS2 de 15 GiB.

Aunque en la consola de AWS había indicado `/dev/sdg`, Linux identificó el segundo volumen como `/dev/nvme2n1`.

Por eso es importante comprobar siempre el nombre real del dispositivo desde Linux.

<img src="img/10-identificar-ebs2.png" alt="Identificación de EBS2 como dispositivo nvme2n1 con 15 GiB" width="600">

### Crear el punto de montaje y montar EBS2

Primero creé el directorio:

```bash
sudo mkdir -p /mnt/data-store2
```

Después monté el volumen:

```bash
sudo mount /dev/nvme2n1 /mnt/data-store2
```

No fue necesario formatearlo porque EBS2 ya contenía el sistema de archivos ext4 procedente del Snapshot.

### Comprobar que los datos se habían conservado

Ejecuté:

```bash
ls -la /mnt/data-store2
```

El resultado mostró la carpeta `carpeta-lab`, que había creado anteriormente en EBS1.

Esto confirma que el Snapshot conservó los datos y que se recuperaron correctamente en el nuevo volumen.

También ejecuté:

```bash
df -h
```

En ese momento EBS2 aparecía con un tamaño aproximado de 9,8 GiB, aunque el volumen tenía una capacidad de 15 GiB.

Esto ocurre porque el Snapshot conserva el tamaño del sistema de archivos original, que era de 10 GiB. Por tanto, aunque el volumen nuevo sea mayor, todavía hay que ampliar el sistema de archivos.

## 8. Ampliar el sistema de archivos de EBS2

Para aprovechar toda la capacidad del segundo volumen utilicé:

```bash
sudo resize2fs /dev/nvme2n1
```

El comando `resize2fs` permite ampliar un sistema de archivos ext2, ext3 o ext4 para utilizar el espacio disponible en el dispositivo.

En este caso, amplié el sistema de archivos de EBS2 sin formatearlo ni borrar los datos.

Finalmente, volví a ejecutar:

```bash
df -h
```

El resultado mostró:

- **EBS1:** aproximadamente 9,8 GiB de tamaño en `/mnt/data-store1`.
- **EBS2:** aproximadamente 15 GiB de tamaño en `/mnt/data-store2`.

De esta forma comprobé que el segundo volumen ya aprovechaba toda su capacidad.

<img src="img/11-ebs2-despues-resize.png" alt="Comprobación de EBS2 ampliado a 15 GiB después de ejecutar resize2fs" width="600">

## 9. Cuestiones de análisis

### 1. Al ejecutar `df -h`, ¿cuántos GiB indica el sistema que tiene disponibles el volumen EBS2?

Antes de ampliar el sistema de archivos, `df -h` mostraba un tamaño de aproximadamente **9,8 GiB** para EBS2. El espacio realmente disponible para guardar archivos era de unos **9,3 GiB**, ya que una pequeña parte estaba ocupada por el propio sistema de archivos.

### 2. ¿Por qué el sistema operativo sigue mostrando el tamaño antiguo (10 GiB) en lugar de los 15 GiB asignados en AWS, y qué comando hay que ejecutar en Linux para redimensionar el sistema de archivos sin perder datos?

Al crear EBS2 desde el Snapshot, el nuevo volumen tiene 15 GiB, pero conserva el sistema de archivos ext4 del volumen original, que tenía un tamaño de 10 GiB. Por eso Linux sigue mostrando inicialmente unos 9,8 GiB.

Para aprovechar el espacio adicional hay que ampliar el sistema de archivos con el comando:

```bash
sudo resize2fs /dev/nvme2n1
```

Después de ejecutarlo, `df -h` mostró un tamaño aproximado de 15 GiB y unos 14 GiB disponibles. Así pude aprovechar la capacidad del nuevo volumen sin formatearlo ni perder los datos.

## 10. Importante para el examen

- **EBS:** almacenamiento persistente que se puede asociar a una instancia EC2.
- **Volumen:** dispositivo de almacenamiento que se utiliza para guardar datos.
- **Zona de disponibilidad:** un volumen EBS debe estar en la misma zona que la instancia a la que se quiere asociar.
- **gp3:** tipo de volumen SSD de uso general.
- **Sistema de archivos ext4:** estructura que permite organizar y almacenar archivos en un volumen.
- **`mkfs`:** crea un sistema de archivos en un dispositivo.
- **`mkdir`:** crea directorios.
- **`mount`:** monta un sistema de archivos en un directorio.
- **`lsblk`:** muestra los dispositivos de almacenamiento.
- **`lsblk -f`:** muestra los dispositivos y sus sistemas de archivos.
- **`df -h`:** muestra el tamaño, el espacio utilizado y el disponible en los sistemas de archivos montados.
- **Snapshot:** copia de seguridad de un volumen EBS en un momento determinado.
- **`resize2fs`:** amplía un sistema de archivos ext2, ext3 o ext4 para aprovechar el espacio disponible.

**Diferencia importante:** aumentar el tamaño del volumen EBS en AWS no significa que el sistema de archivos aumente automáticamente. También hay que ampliar el sistema de archivos desde Linux con la herramienta correspondiente.