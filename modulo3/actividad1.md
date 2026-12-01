# ACTIVIDAD Nº 3.1

## TÍTULO DE LA ACTIVIDAD: Creación de máquinas virtuales

## TEXTO DE LA ACTIVIDAD

En esta actividad vamos a crear nuestra primera máquina virtual. Para ello:

1. Sube una imagen ISO de tu distribución preferida de Linux.
2. Crea una nueva máquina virtual en Proxmox, e instala el sistema operativo a partir de la imagen ISO que has subido anteriormente. Al configurar los recursos de la máquina ten en cuenta los recursos que tiene tu host, para una máquina linux sin entorno gráfico serían suficientes 512 MiB de RAM.
3. Una vez instalada la máquina accede a ella desde una consola de Proxmox VE.
4. Instala (si es necesario) el programa Qemu-guest-agent en la máquina virtual que has creado. En Debian 13 el agente ya se instala con el sistema; en ese caso solo tienes que configurar la máquina para que utilice la comunicación con el agente. Recuerda que debes activar la opción **QEMU Guest Agent** en el apartado **Options** de la máquina (o marcarla en la pestaña **System** al crearla).

Para superar la actividad deberás entregar en un fichero comprimido los siguientes pantallazos:

1. Un pantallazo donde se vea el apartado **Hardware** de la máquina que has creado.
2. Un pantallazo donde se vea el acceso a la máquina virtual una vez instalada usando la consola de Proxmox VE.
3. Un pantallazo donde se vea la dirección IP configurada en la máquina.

## Parte voluntaria (No hay que entregar nada)

Si quieres practicar también con Windows, puedes crear una máquina virtual con el sistema operativo Windows. Para ello:

1. Sube una imagen ISO de **Windows 11 Pro**.
    * **Nota 1**: Asegúrate de instalar la versión Pro para tener posibilidad de acceso remoto (la edición Home no lo permite).
    * **Nota 2**: Windows 11 exige UEFI, TPM 2.0 y Secure Boot, y al menos 4 GiB de RAM y 64 GiB de disco. En un Proxmox anidado con 8 GB de RAM y 100 GB de disco puede ser lento y ocupar mucho espacio; si no dispones de recursos suficientes, puedes omitir esta parte.
2. Sube la imagen ISO de los drivers VirtIO.
3. Crea una nueva máquina virtual en Proxmox con la configuración que hemos indicado en el contenido del módulo: q35, OVMF (UEFI), disco EFI, TPM v2.0, 4 GiB de RAM y un disco de 64 GiB. No olvides elegir VirtIO SCSI para el disco y VirtIO para la interfaz de red.
4. Marca la casilla **Add additional drive for VirtIO drivers** para añadir un CDROM con los drivers VirtIO y configura la máquina para que arranque de forma adecuada con el instalador de Windows.
5. Instala de forma adecuada los drivers VirtIO para detectar el disco duro durante la instalación: carga el controlador `vioscsi\w11\amd64` desde el CD de VirtIO y termina la instalación de la máquina.
6. Una vez instalada la máquina, accede a ella desde un terminal de Proxmox VE. En la configuración inicial sin red, crea una cuenta local con `start ms-cxh:localonly`.
7. Instala `virtio-win-guest-tools.exe` desde el CD de VirtIO para configurar de forma adecuada los drivers de la tarjeta de red y tener acceso a internet.
8. Configura el acceso remoto y accede a la máquina usando un cliente RDP (Remmina o Conexión a Escritorio remoto).

## RECURSOS

* Conexión a Internet

## ¿ES OBLIGATORIO HACER ESTA ACTIVIDAD PARA SUPERAR EL CURSO? (S/N)

Sí

## ¿ES UNA ACTIVIDAD INDIVIDUAL O DE GRUPO?

Individual

## ¿ES UNA ACTIVIDAD CALIFICABLE?

Sí

### ¿Tiene que ser calificada por el tutor/a? (S/N)

Sí

### ¿Es de calificación automática?

No

### ¿Es calificada por el resto de compañeros/as del curso? (S/N)

No

## EVALUACIÓN

* Se entregan los documentos, contienen lo solicitado y los contenidos son originales.

## ¿ES NECESARIO TENER TERMINADA ALGUNA ACTIVIDAD O RECURSO ANTERIOR? Indique cuáles.

Actividad 2.1: Instalación y acceso a Proxmox VE.

## TIEMPO ESTIMADO PARA REALIZAR LA ACTIVIDAD

2 horas
