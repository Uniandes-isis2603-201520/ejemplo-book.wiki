# Introducción
En este paso se implementará tres entidades nuevas con relaciones hacia Book. El diagrama de clases resultante es:

![diagrama de clases](https://www.dropbox.com/s/26b2jxc3z9yatk5/BookBasico.png?dl=1)

# Capa de persistencia
## Entidades
Se deben crean las nuevas entidades en el paquete “entities” con sus respectivos atributos y sus respectivas relaciones entre las entidades. Para explicar los nuevos conceptos vamos a realizar el ejemplo con “BookEntity”.

> **IMPORTANTE:** En JPA existe el concepto de **dueño de la relación** para las relaciones bidireccionales. En este tipo de relaciones, una entidad es la dueña de la relación y la otra entidad define la navegación inversa de la misma (a través del atributo `mappedBy` en la anotación, el cual debe tener como valor el nombre del atributo dueño de la relación).

> Cuando la relación es bidireccional y *uno a muchos* únicamente aquella entidad que hace referencia a un elemento de la otra (es decir, la anotada con `@ManyToOne`) puede ser dueña de la relación.

### Relación con Review
La relación entre **Book** y **Review** es bidireccional de uno a muchos, donde **Book** tiene muchos **Review** y **Review** tiene un **Book**. Esto implica que en ambas entidades debe realizarse la configuración, de manera que se conozcan entre ellas.

Primero debemos crear la entidad `ReviewEntity` incluyendo la referencia a `BookEntity` con la anotación `@ManyToOne`:

```java
package co.edu.uniandes.csw.bookstore.entities;

import co.edu.uniandes.csw.crud.spi.entity.BaseEntity;
import java.io.Serializable;
import javax.persistence.ManyToOne;

public class ReviewEntity extends BaseEntity implements Serializable{

    private String source;

    private String description;

    @ManyToOne
    private BookEntity book;

    // getters y setters
}
```

> Se sabe que `ReviewEntity` es el dueño de la relación con `BookEntity` porque la anotación `@ManyToOne` no tiene (ni podría tener) el parámetro `mappedBy`

Para indicar que **Book** tiene muchos **Review** creamos un atributo de lista de `ReviewEntity` anotada con `@OneToMany`:

```java
@OneToMany(mappedBy = "book", cascade = CascadeType.ALL, orphanRemoval = true)
private List<ReviewEntity> reviews;
```

Los parámetros de la anotación son los siguientes:
- `mappedBy`: indica que no es una relación nueva, sino que corresponde a una relación ya existente desde `ReviewEntity` y este atributo la hace bidireccional.
- `cascade`: indica que todas las operaciones realizadas sobre `BookEntity` deben propagarse a los elementos de la relación. Se implementa dado que es una relación **composite**, por lo que el ciclo de vida de `ReviewEntity` está sujeto al de `BookEntity`.
- `orphanRemoval`: indica que se debe eliminar toda instancia de `ReviewEntity` que no exista en algún `BookEntity`.

### Relación con Author
La relación entre `AuthorEntity` y `BookEntity`, a diferencia de la anterior, es una relación muchos a muchos (también bidireccional). Además de esto la relación no es *composite*, por lo que se omite el parámetro `cascade`.

```java
package co.edu.uniandes.csw.bookstore.entities;

import co.edu.uniandes.csw.crud.spi.entity.BaseEntity;
import java.io.Serializable;
import java.util.Date;
import java.util.List;
import javax.persistence.ManyToMany;
import javax.persistence.Temporal;
import javax.persistence.TemporalType;

public class AuthorEntity extends BaseEntity implements Serializable {

    @Temporal(TemporalType.DATE)
    private Date birthDate;

    @ManyToMany(mappedBy = "authors")
    private List<BookEntity> books;

    // getters y setters
}
```

con `mappedBy` le indicamos a JPA que la relación corresponde a la misma definida en el atributo `authors` de `BookEntity`, sin embargo este atributo no existe, por lo que debemos crearlo:

En `BookEntity` se crea una lista de `AuthorEntity` con la anotación `@ManyToMany`:

```java
@ManyToMany
private List<AuthorEntity> authors;
```

### Relación con Editorial
Finalmente creamos la relación entre `BookEntity` y `EditorialEntity`. Esta relación es similar a la primera, con la excepción de que no es *composite*. Dado que un Book solo puede tener una Editorial se debe crear un objeto de tipo `EditorialEntity` con su respectiva anotación.

```java
@ManyToOne
private EditorialEntity editorial;
```

Este tipo de relación crea en la tabla “BookEntity” una llave foránea hacia “EditorialEntity”. Igualmente se debe crear la clase `EditorialEntity` con la relación inversa:

```java
package co.edu.uniandes.csw.bookstore.entities;

import co.edu.uniandes.csw.crud.spi.entity.BaseEntity;
import java.io.Serializable;
import java.util.List;
import javax.persistence.OneToMany;

public class EditorialEntity extends BaseEntity implements Serializable{

    @OneToMany(mappedBy = "editorial")
    private List<BookEntity> books;

    // getters y setters
}

```
## Persistencia
Para manejar las tareas de persistencia crearemos *beans* que ejecuten estas tareas por cada entidad, al igual que la clase `BookPersistence` creada en el paso anterior. Para su implementación tener en cuenta:

- Inyectar el `EntityManager` con la anotación `@PersistenceContext`, asignando el nombre de la unidad de persistencia al parámetro `unitName`.
- Implementar una función por cada operación *CRUD*:
  - Obtener un registro a partir de su ID
  - Listar registros
  - Crear un registro
  - Actualizar un registro
  - Borrar un registro

Por ejemplo, la clase `EditorialPersistence` quedaría así:

```java
package co.edu.uniandes.csw.bookstore.persistence;

import co.edu.uniandes.csw.bookstore.entities.EditorialEntity;
import java.util.List;
import javax.ejb.Stateless;
import javax.persistence.EntityManager;
import javax.persistence.PersistenceContext;
import javax.persistence.Query;

@Stateless
public class EditorialPersistence {

    @PersistenceContext(unitName = "BookStorePU")
    protected EntityManager em;

    public EditorialEntity find(Long id) {
        return em.find(EditorialEntity.class, id);
    }

    public List<EditorialEntity> findAll() {
        Query q = em.createQuery("select u from EditorialEntity u");
        return q.getResultList();
    }

    public EditorialEntity create(EditorialEntity entity) {
        em.persist(entity);
        return entity;
    }

    public EditorialEntity update(EditorialEntity entity) {
        return em.merge(entity);
    }

    public void delete(Long id) {
        EditorialEntity entity = em.find(EditorialEntity.class, id);
        em.remove(entity);
    }
}
```

> La entidad `ReviewEntity` no tendrá *bean* de persistencia, ni implementación alguna de aquí en adelante dado que su ciclo de vida se gestiona desde `BookEntity`.

## Interface
Dado que ahora hay relaciones entre entidades, es necesario incluir en las interfaces, métodos que permitan consultar dichas relaciones, además de crear las interfaces para las nuevas entidades.

En el caso de `IBookLogic`, agregamos los siguientes métodos que permiten consultar la relación con editorial:

```java
public AuthorEntity addAuthor(Long authorId, Long bookId);

public void removeAuthor(Long authorId, Long bookId);

public List<AuthorEntity> replaceAuthors(List<AuthorEntity> authors, Long bookId);

public List<AuthorEntity> getAuthors(Long bookId);

public AuthorEntity getAuthor(Long bookId, Long authorId);
```

> Se puede ver que no se agregan métodos para su otras dos relaciones con Editorial y Review, esto se debe a que la relación con  Editorial no es una colección y ya está  incluida dentro del objeto Book. Review no se incluye porque como se mencionó anteriormente, es una relación *composite* y su información ya está incluida en Book.

Se debe realizar este ejercicio con todas las entidades y sus relaciones **Uno a muchos** o **Muchos a muchos**.

## Lógica
Una vez definidos los nuevos métodos para administrar las relaciones, debemos crear la lógica de los métodos en los EJB que implementan las interfaces.

> **Importante tener en cuenta quién es el dueño de la relación** para la implementación de la lógica. JPA solo tiene en cuenta los cambios realizados al dueño de la relación.

> Por ejemplo, la implementación en `BookLogic` para el método `replaceAuthors` es sencilla, ya que basta con remplazar la lista asignada por una lista nueva:

> ```java
@Override
public List<AuthorEntity> replaceAuthors(Long bookId, List<AuthorEntity> list) {
    BookEntity bookEntity = persistence.find(bookId);
    bookEntity.setAuthors(list);
    return bookEntity.getAuthors();
}
```

> Sin embargo, el método `replaceBooks` en `AuthorEntity` (que realiza la misma tarea para el inverso de la relación) debe recorrer la lista de nuevos *book*, y validar uno por uno si debe añadir o quitar el *author* actual del libro que se está iterando:

> ```java
@Override
public List<BookEntity> replaceBooks(Long authorId, List<BookEntity> list) {
    AuthorEntity authorEntity = persistence.find(authorId);
    List<BookEntity> bookList = bookLogic.getBooks();
    for (BookEntity book : bookList) {
        if (list.contains(book)) {
            if (!book.getAuthors().contains(authorEntity)) {
                bookLogic.addAuthors(book.getId(), authorId);
            }
        } else {
            bookLogic.removeAuthors(book.getId(), authorId);
        }
    }
    authorEntity.setBooks(list);
    return authorEntity.getBooks();
}
```

# API REST
## DTOs
Como vimos en el paso 1, para poder serializar en formato JSON los datos de las entidades, es necesario crear DTO para cada una de estas. Este proceso es similar al del paso anterior, con la única diferencia que ahora incluiremos las relaciones. Para esto basta con incluir un atributo por cada relación, cuyo tipo sea la clase DTO de la entidad deseada, y si es una colección, una lista de dicha clase.

> Recordar que las clases DTO deben estar anotadas con `@XmlRootElement`

Por ejemplo, en la clase `BookDTO` agregamos las relaciones a las demás clases de la siguiente manera:

```java
private EditorialDTO editorial;

// Las siguientes colecciones se inicializar para que nunca sean nulas
private List<AuthorDTO> authors = new ArrayList<>();
private List<ReviewDTO> reviews = new ArrayList<>();
```

### Configuración de fechas en DTOs
JAX-B no tiene implementado un método para serializar y deserializar fechas (específicamente `java.util.Date`. Por esta razón, es necesario implementar un *adapter* que le indique cómo hacer esta tarea.

Primero debemos crear una clase que herede de `XmlAdapter<String, Date>` y sobreescribir los métodos `marshall` y `unmarshall`, los cuales se encargar de serializar y deserializar respectivamente. Dentro de cada uno de estos métodos debemos incluir la lógica para realizar la conversión entre los dos tipos.

> En el siguiente ejemplo se usa `ThreadLocal` ya que `SimpleDateFormat` no es *thread-safe*. La clase `DateAdapter` se crea en el paquete `co.edu.uniandes.csw.bookstore.adapters`:

```java
package co.edu.uniandes.csw.bookstore.adapters;

import java.text.DateFormat;
import java.text.SimpleDateFormat;
import java.util.Date;
import javax.xml.bind.annotation.adapters.XmlAdapter;

public class DateAdapter extends XmlAdapter<String, Date> {

    /**
     * Thread safe {@link DateFormat}.
     */
    private static final ThreadLocal<DateFormat> DATE_FORMAT_TL = new ThreadLocal<DateFormat>() {

        @Override
        protected DateFormat initialValue() {
            return new SimpleDateFormat("yyyy-MM-dd");
        }
    };

    @Override
    public Date unmarshal(String v) throws Exception {
        return DATE_FORMAT_TL.get().parse(v);
    }

    @Override
    public String marshal(Date v) throws Exception {
        if (v == null) {
            return null;
        }
        return DATE_FORMAT_TL.get().format(v);
    }
}
```

Después de esto, debemos indicar a JAX-B que debe usar dicho adaptador para poder manejar fechas con la anotación `@XmlJavaTypeAdapter`. Existe dos maneras de usar esta anotación:

- En cada atributo en el que se desee aplicar el *adapter*
- En el paquete que contiene los DTO, con lo cual se aplica a todos los atributos de POJO que estén anotados con `@XmlJavaTypeAdapter` y `java.util.Date`.

En nuestro caso, aplicaremos la anotación en el paquete. Para esto, se debe crear un **Archivo de información de paquete**:

1. Hacer clic derecho en el paquete `co.edu.uniandes.csw.bookstore.dtos`
2. Seleccionar `New > Other...`
3. En la categoría **Java** seleccionar el tipo **Java Package Info**
4. Seleccionar `Next` y luego `Finish`
5. Finalmente, añadir la anotación `@XmlJavaTypeAdapter` con `value = DateAdapter.class` y `type = Date.class`

```java
@XmlJavaTypeAdapter(value = DateAdapter.class, type = Date.class)
package co.edu.uniandes.csw.bookstore.dtos;

import co.edu.uniandes.csw.bookstore.adapters.DateAdapter;
import java.util.Date;
import javax.xml.bind.annotation.adapters.XmlJavaTypeAdapter;
```

## Converters
En el paquete `converters` se deben agregar las nuevas clases como se hizo en el paso anterior, con la diferencia que ahora se deben agregar las relaciones a los respectivos métodos. Para convertir DTO de otras entidades se debe usar su respectivo *converter*. Por ejemplo, este sería el método `fullDTO2Entity` para convertir todo un BookDTO a un BookEntity, haciendo uso de `basicDTO2Entity` que convierte todos los atributos a excepción de las colecciones:

```java
private static BookEntity basicDTO2Entity(BookDTO dto) {
    if (dto != null) {
        BookEntity entity = new BookEntity();
        entity.setId(dto.getId());
        entity.setName(dto.getName());
        entity.setDescription(dto.getDescription());
        entity.setIsbn(dto.getIsbn());
        entity.setImage(dto.getImage());
        entity.setEditorial(EditorialConverter.refDTO2Entity(dto.getEditorial()));

        return entity;
    } else {
        return null;
    }
}

public static BookEntity fullDTO2Entity(BookDTO dto) {
    if (dto != null) {
        BookEntity entity = basicDTO2Entity(dto);
        entity.setAuthors(AuthorConverter.listDTO2Entity(dto.getAuthors()));
        entity.setReviews(ReviewConverter.childListDTO2Entity(dto.getReviews(), entity));
        return entity;
    } else {
        return null;
    }
}
```

## Servicios
En el paquete `services` se deben agregar las nuevas clases con sus respectivos métodos como se realizó en el paso anterior, con la diferencia que se deben agregar los nuevos métodos de acuerdo a las relaciones existentes en cada entidad. Para estas relaciones se debe armar la *URI* con el siguiente formato (se usa como ejemplo la entidad *book* y su relación con *author*):

Método|URI|Descripción
:--:|:--:|:--:
**GET**|`{bookId: \\d+}/authors`| Consulta todos los *author* asociados a un *book*
**GET**|`{bookId: \\d+}/authors/{authorId: \\d+}`|Consulta un *author* asociado a un *book*
**POST**|`{bookId: \\d+}/authors/{authorId: \\d+}`|Asocia un *author* ya existente a un *book*
**PUT**|`{bookId: \\d+}/authors`|Remplaza la colección de *author* asociada a un *book*
**DELETE**|`{bookId: \\d+}/authors/{authorId: \\d+}`|Desasocia un *author* de un *book*

En estos recursos se debe implementar un llamado al método del API de lógica creado para la funcionalidad correspondiente. por ejemplo, el método para asociar un *author* a un *book* quedaría así:

```java
@POST
@Path("{bookId: \\d+}/authors/{authorId: \\d+}")
public AuthorDTO addAuthors(@PathParam("bookId") Long bookId, @PathParam("authorId") Long authorId) {
    return AuthorConverter.fullEntity2DTO(bookLogic.addAuthor(bookId, authorId));
}
```