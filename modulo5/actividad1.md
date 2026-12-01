# ACTIVIDAD Nº 5.1

## TÍTULO DE LA ACTIVIDAD: Clonación, plantillas, instantáneas y copias de seguridad

## TEXTO DE LA ACTIVIDAD

En esta actividad vamos a clonar una máquina virtual, convertirla en plantilla y crear una nueva máquina a partir de ella. Para que las capturas sean más sencillas de revisar, vamos a usar nombres fijos:

- `vm-base`: la máquina virtual que vamos a clonar y que después convertiremos en plantilla.
- `clon-completo`: el clon completo de `vm-base`.
- `clon-ligero`: el clon ligero creado a partir de la plantilla.

Para ello:

1. Prepara una máquina virtual llamada `vm-base` (puedes usar una que ya tengas y renombrarla).
2. Realiza una clonación completa de `vm-base`, con la máquina apagada, para crear `clon-completo`.
3. Convierte `vm-base` en una plantilla.
4. A partir de la plantilla `vm-base`, crea una nueva máquina llamada `clon-ligero` utilizando la clonación ligera.

Para superar la actividad deberás entregar en un fichero comprimido los siguientes pantallazos:

1. Un pantallazo de la parte inicial del log de la tarea de clonación completa, donde se vea `create full clone of drive ...`.
2. Un pantallazo del apartado **Hardware** de `vm-base` mostrando el disco como `base-...`, o del menú contextual de la plantilla (donde no aparece *Start*).
3. Un pantallazo de la parte inicial del log de la tarea de clonación ligera, donde se vea `create linked clone of drive ... (base-...)`.
4. Un pantallazo del árbol de recursos donde se vean `vm-base` (con el icono de plantilla), `clon-completo` y `clon-ligero`.

**Nota:** los logs de las tareas se pueden volver a abrir desde el panel **Tasks** de la parte inferior: doble clic sobre la tarea o **Task History** para buscarla. No hace falta hacer el pantallazo en el momento.

## Parte voluntaria (No hay que entregar nada)

En esta parte vamos a trabajar con instantáneas y copias de seguridad. Esta parte es voluntaria y no hay que entregar nada:

1. Crea un fichero de texto en una máquina con cualquier información.
2. Crea un snapshot de la máquina.
3. Modifica el contenido del fichero creado.
4. Restaura el estado de la máquina con el snapshot creado.
5. Crea una copia de seguridad de una máquina.
6. Muestra la lista de copias de seguridad realizadas.
7. Crea una nueva máquina a partir de la copia de seguridad realizada.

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
