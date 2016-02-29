- [Introducción](#introducción)
- [API RESTful Backend Paso 1](api-restful-backend Paso 1)
- [Implementación de API lógica Backend Paso 1](#implementación-de-api-lógica-backend Paso 1)
- [Implementación de lógica](#implementación-de-lógica)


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



# Implementación de lógica
  - [Persistencia](#persistencia)
  - [EJBs de lógica](#ejbs-de-lógica)
## Persistencia
En el paquete `co.edu.uniandes.csw.bookstore.persistence` crearemos las clases encargadas de realizar las tareas de persistencia, las cuales implementan la funcionalidad para persistir en base de datos a partir de un `EntityManager` de JPA.

Para obtener el `EntityManager` se usa la anotación `@PersistenceContext`, la cual crea una instancia del mismo a partir del nombre de la unidad de persistencia pasada por parámetro. Este nombre debe empatar con el que asignamos en el archivo `persistence.xml`.

> **IMPORTANTE:** La clase debe estar anotada con `@Stateless` para que pueda ser inyectada con `@Inject`

```java
package co.edu.uniandes.csw.bookstore.persistence;

import co.edu.uniandes.csw.bookstore.entities.BookEntity;
import java.util.List;
import javax.ejb.Stateless;
import javax.persistence.EntityManager;
import javax.persistence.PersistenceContext;
import javax.persistence.Query;

@Stateless
public class BookPersistence {

    @PersistenceContext(unitName = "BookStorePU")
    protected EntityManager em;

    public BookEntity find(Long id) {
        return em.find(BookEntity.class, id);
    }

    public List<BookEntity> findAll() {
        Query q = em.createQuery("select u from BookEntity u");
        return q.getResultList();
    }

    public BookEntity create(BookEntity entity) {
        em.persist(entity);
        return entity;
    }

    public BookEntity update(BookEntity entity) {
        return em.merge(entity);
    }

    public void delete(Long id) {
        BookEntity entity = em.find(BookEntity.class, id);
        em.remove(entity);
    }
}
```

## EJBs de lógica
Finalmente, creamos la implementación de la lógica en el paquete `co.edu.uniandes.csw.bookstore.ejbs`. Las clases de este paquete son EJBs anotados con `@Stateless` que implementan la interfaz correspondiente a su entidad y definen la lógica de negocio. Es en estas clases que debe incluirse toda clase de validaciones de negocio, y en caso de necesitar persistir datos, usar los EJB creados para persistencia a través de la anotación `@Inject`.

> **IMPORTANTE:** Para poder usar la inyección de dependencias, debe agregarse un archivo `beans.xml` en la misma carpeta que `persistence.xml`. Dado que solo es necesario que exista el archivo, se puede copiar el creado para el proyecto web.

```java
package co.edu.uniandes.csw.bookstore.ejbs;

import co.edu.uniandes.csw.bookstore.api.IBookLogic;
import co.edu.uniandes.csw.bookstore.entities.BookEntity;
import co.edu.uniandes.csw.bookstore.persistence.BookPersistence;
import java.util.List;
import javax.ejb.Stateless;
import javax.inject.Inject;

@Stateless
public class BookLogic implements IBookLogic {

    @Inject
    private BookPersistence persistence;

    @Override
    public List<BookEntity> getBooks() {
        return persistence.findAll();
    }

    @Override
    public BookEntity getBook(Long id) {
        return persistence.find(id);
    }

    @Override
    public BookEntity createBook(BookEntity entity) {
        persistence.create(entity);
        return entity;
    }

    @Override
    public BookEntity updateBook(BookEntity entity) {
        BookEntity newEntity = entity;
        return persistence.update(newEntity);
    }

    @Override
    public void deleteBook(Long id) {
        persistence.delete(id);
    }
}
```