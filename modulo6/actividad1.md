# ACTIVIDAD Nº 6.1

## TÍTULO DE LA ACTIVIDAD: Creación y almacenamiento de un contenedor LXC

## TEXTO DE LA ACTIVIDAD

En esta actividad vamos a crear un contenedor LXC y añadirle un volumen de almacenamiento. Para ello:

1. Descarga una plantilla de tu distribución preferida de Linux.
2. Crea un nuevo contenedor LXC en Proxmox a partir de la plantilla descargada.
3. Configura la interfaz de red por DHCP.
4. Una vez creado el contenedor, accede desde una consola de Proxmox VE.
5. Añade un volumen de 2 GiB como punto de montaje en el contenedor, en el directorio `/srv`.

Para superar la actividad deberás entregar en un fichero comprimido los siguientes pantallazos:

1. Un pantallazo del apartado **Resources** del contenedor, donde se vean el rootfs y el punto de montaje.
2. Un pantallazo del apartado **Networks** del contenedor que has creado.
3. Un pantallazo del acceso al contenedor una vez creado y con el login hecho, usando la consola de Proxmox VE.
4. Un pantallazo donde se vea el punto de montaje en el contenedor, como se muestra en el contenido del módulo.

**Notas:**

* En la lista de plantillas, algunas distribuciones aparecen dos veces (por ejemplo, *debian-13-standard*): elige la de procesadores `amd64`, no la de `arm64`.
* En la pestaña **Disks**, elige *local-lvm* como almacenamiento del disco raíz.
* En la pestaña **Network**, la configuración IPv4 es **Static** por defecto: selecciona **DHCP**.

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
