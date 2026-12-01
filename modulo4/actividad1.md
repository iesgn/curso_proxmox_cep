# ACTIVIDAD Nº 4.1

## TÍTULO DE LA ACTIVIDAD: Gestión del almacenamiento con Proxmox

## TEXTO DE LA ACTIVIDAD

En esta actividad vamos a crear una fuente de almacenamiento de tipo Directory para trabajar con imágenes de discos y vamos a añadir un nuevo disco a una máquina virtual. Para ello necesitas tener una máquina virtual ya creada, a la que añadirás el disco. Sigue los siguientes pasos:

1. Crea una nueva fuente de almacenamiento de tipo Directory. El directorio que se va a utilizar será `/var/lib/imagenes` y el nombre será `imagenes-discos`. En esta fuente de almacenamiento se podrán guardar imágenes de discos y sistemas de archivo de contenedores.
2. Añade un nuevo disco a la máquina virtual de tamaño 1 GiB, creado en la fuente de almacenamiento `imagenes-discos` como un fichero QCOW2.
3. Accede a la máquina virtual, formatea el disco y móntalo en `/mnt` como se ha mostrado en el contenido del módulo.

Para superar la actividad deberás entregar en un fichero comprimido los siguientes pantallazos:

1. Un pantallazo de las características de la fuente de almacenamiento creada. La pantalla que aparece con la opción **Edit** del almacenamiento creado (`Datacenter->Storage->imagenes-discos`).
2. Un pantallazo donde se vea el apartado **Hardware** de la máquina para comprobar que hemos añadido un nuevo disco de 1 GiB guardado en el almacenamiento `imagenes-discos`.
3. Un pantallazo donde se vea que el disco está montado en `/mnt`.

## Parte voluntaria (No hay que entregar nada)

En esta parte vamos a trabajar con el disco que hemos creado en la parte obligatoria y también vamos a crear una nueva máquina virtual cuyo disco se guarde en la fuente de almacenamiento `imagenes-discos`. Esta parte es voluntaria y no hay que entregar nada:

1. Redimensiona el disco que hemos creado en la parte obligatoria a 2 GiB (opción **Disk Action → Resize**).
2. Accede a la máquina y redimensiona el sistema de ficheros como se ha mostrado en el contenido del módulo.
3. Mueve el contenido del disco al almacenamiento `local-lvm` (opción **Disk Action → Move Storage**).
4. Cuando creas una nueva máquina virtual puedes elegir la fuente de almacenamiento donde se crea su disco: crea una nueva máquina virtual Linux y elige `imagenes-discos` como almacenamiento de su disco, en formato QCOW2.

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

Actividad 3.1: Creación de máquinas virtuales.

## TIEMPO ESTIMADO PARA REALIZAR LA ACTIVIDAD

2 horas
