# ACTIVIDAD Nº 7.1

## TÍTULO DE LA ACTIVIDAD: Configuración de una red interna y del cortafuegos

## TEXTO DE LA ACTIVIDAD

En esta actividad vamos a crear una red interna, conectar una máquina virtual y un contenedor LXC a ella, y configurar el cortafuegos de la máquina virtual. Para ello:

1. Crea un bridge llamado `vmbr100` y configúralo con la IP `10.0.0.100/24`.
2. Crea una máquina virtual llamada `router`, con una interfaz conectada a `vmbr0` y otra a `vmbr100`. Puedes crearla a partir de un clon o de una plantilla de Debian 13.
3. Configura la interfaz conectada a `vmbr100` de forma estática con la dirección `10.0.0.1/24`.
4. Crea un contenedor LXC llamado `cliente`, conectado a `vmbr100`. Configura su interfaz de forma estática con la IP `10.0.0.2/24` y gateway `10.0.0.1`.
5. Ejecuta un `ping` desde la máquina `router` al contenedor `cliente` para comprobar la conectividad.
6. Instala un servidor web en la máquina `router`.
7. Activa el cortafuegos a nivel de Datacenter y en la máquina `router` (**Firewall - Options**), y comprueba que la interfaz conectada a `vmbr0` tiene marcada la casilla **Firewall**.
8. Comprueba que no tienes acceso al servidor web desde el exterior.
9. Crea una regla de cortafuegos de entrada para permitir el puerto 80 del protocolo TCP.
10. Comprueba que ya tienes acceso al servidor web desde el exterior.

Para superar la actividad deberás entregar en un fichero comprimido los siguientes pantallazos:

1. Un pantallazo de la salida del comando `ip a` en la máquina `router`, para comprobar las direcciones IP de las interfaces.
2. Un pantallazo del apartado **Networks** del contenedor `cliente`.
3. Un pantallazo de la salida del comando `ping` desde `router` a `cliente`.
4. Un pantallazo de las reglas del cortafuegos de `router`, donde se vea la regla del puerto 80.
5. Un pantallazo del acceso al servidor web desde un navegador web.

**Notas:**

* Al activar el cortafuegos del Datacenter no pierdes el acceso a la interfaz web ni por SSH desde tu red local: Proxmox deja abiertos esos puertos.
* No actives la opción **nftables (tech preview)** del nodo.

## Parte voluntaria (No hay que entregar nada)

En esta parte vamos a configurar el router/NAT para que el contenedor `cliente` tenga acceso a Internet. Esta parte es voluntaria y no hay que entregar nada:

1. En `router`, activa el forwarding: crea el fichero `/etc/sysctl.d/99-forward.conf` con la línea `net.ipv4.ip_forward=1` y ejecuta `sysctl --system`.
2. Instala `iptables` y añade la regla de SNAT en `/etc/network/interfaces`: `post-up iptables -t nat -A POSTROUTING -s 10.0.0.0/24 -o ens18 -j MASQUERADE` (cambia `ens18` por el nombre de la interfaz conectada a `vmbr0`).
3. Reinicia la interfaz conectada a `vmbr100` (por ejemplo, `ifdown ens19` y `ifup ens19`) y comprueba la regla con `iptables -L -n -t nat`.
4. Desde `cliente`, comprueba el acceso a Internet con `ping 1.1.1.1`.

**Nota:** si tienes problemas, puedes desactivar el cortafuegos de `router`.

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

Actividad 3.1: Creación de máquinas virtuales y Actividad 6.1: Creación y almacenamiento de un contenedor LXC.

## TIEMPO ESTIMADO PARA REALIZAR LA ACTIVIDAD

2 horas
