# ACTIVIDAD Nº 8.1

## TÍTULO DE LA ACTIVIDAD: Gestión de usuarios

## TEXTO DE LA ACTIVIDAD

Elige uno de los dos ejemplos que se han presentado en los contenidos, configúralo en tu entorno de Proxmox y comprueba su funcionamiento.

Para superar la actividad deberás entregar en un fichero comprimido los siguientes pantallazos:

Si has elegido el **Ejemplo 1: Especificar tipos de usuarios** entrega:

1. Un pantallazo accediendo con el usuario `user1` y comprobando que puedes ver las estadísticas (opción **Summary**) del nodo del clúster.
2. Un pantallazo accediendo con el usuario `user2` y comprobando que no es posible visualizar las estadísticas (opción **Summary**) del nodo del clúster.
3. Un pantallazo accediendo con el usuario `user3` y comprobando que no puede crear máquinas virtuales.

Si has elegido el **Ejemplo 2: Aislamiento de usuarios** entrega:

1. Un pantallazo de los permisos de red de `alumno1` (o `alumno2`) en `localnetwork`, donde se vea el rol **`PVESDNUser`**.
2. Un pantallazo accediendo con el usuario `alumno1` y donde se vea que ha creado una máquina (no hace falta instalarla) en su pool de recursos.
3. Un pantallazo accediendo con el usuario `alumno2` y donde se vea que ha creado una máquina (no hace falta instalarla) en su pool de recursos.
4. Un pantallazo accediendo con el usuario `profesor1` y donde se vean los pools de recursos de los dos usuarios alumnos.

**Notas:**

* Los usuarios que no son administradores ven un menú *Datacenter* reducido (**Search**, **Users**, **API Tokens** y **Two Factor**). Es normal.
* En el Ejemplo 2, sin el rol `PVESDNUser` sobre `localnetwork`, el asistente de creación de la máquina deja el campo **Bridge** vacío y no deja continuar.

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

No

## TIEMPO ESTIMADO PARA REALIZAR LA ACTIVIDAD

2 horas
