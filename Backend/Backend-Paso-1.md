- [Introducción](#introducción)
- [API RESTful Backend Paso 1](api-restful-backend Paso 1)
- [Implementación de API lógica Backend Paso 1](implementación-de-api-lógica-backend Paso 1)
- [Implementación de Persistencia](implementación-de-persistencia)


# Introducción
> **IMPORTANTE:** Este tutorial parte del proyecto construido en el paso 2. Para iniciar el taller por favor tenga en su espacio de trabajo el ejemplo-book la rama paso2. En esa rama tenemos un front-end y a ese proyecto le vamos a agregar el api-rest y el back-end a la entidad _Book _para tener una aplicación completa. 

En este tutorial haremos la construcción del backend para realizar operaciones CRUD de la entidad **Book**. Al finalizar se tendrá tres proyectos que consisten en:

- **Proyecto Logic:** Es el proyecto que contendrá la lógica y persistencia de la aplicación.
- **Proyecto Web:** Es el proyecto que se ha trabajado hasta ahora con el frontend. Adicional a esto, tendrá la implementación de los servicios RESTful y tendrá dependencia al proyecto Logic.
- **Proyecto Padre:** Agrupa los dos anteriores, almacenando información común de ellos y permitiendo realizar acciones en ellos en conjunto.

En el transcurso de este tutorial estaremos trabajando ambos proyectos iterativamente, con el fin de dejar claro el propósito de cada componente.

## Crear proyecto padre
Maven ofrece la posibilidad de realizar [herencia][mvn_inheritance] entre proyectos, de manera que de un proyecto tipo POM, otros puedan usar sus propiedades sin necesidad de redefinirlos: manejo de dependencias, plugins, etc..

En este taller, tenemos la necesidad de crear un proyecto independiente para la capa lógica, el cual tiene algunos elementos en común con el proyecto web. Para asegurar la mantenibilidad de estos aspectos comunes haremos uso de la herencia de POM, creando un proyecto que contenga estos elementos y del cual se pueda heredar.

Para esto, se debe crear un proyecto tipo _Maven/POM Project_ llamado **BookStore** con el mismo `GroupId` que el proyecto web. Verifique que la carpeta destino de su proyecto nuevo quede donde está el proyecto web paso2.

## Agregación de POM
Otra característica útil de maven es permitir la creación de proyectos de [agregación o multimódulo][mvn_aggregation]. Esta característica permite agrupar diferentes proyectos para ejecutar acciones sobre todos los módulos a partir de un único proyecto agrupador. De esta manera, se puede ejecutar tareas como `clean and build` para todos los proyectos automáticamente.

> Para configurar la agregación, es necesario añadir al POM padre los proyectos a agrupar. Esto se puede hacerse desde la interfaz gráfica de NetBeans haciendo clic derecho sobre la carpeta **Modules** y seleccionando la opción `Add Existing Module...` y seleccionando el proyecto web.  Verifique que en el archivo Pom.xml quedó:

```xml
<modules>
    <module>../bookstore-web</module>
</modules>
```


