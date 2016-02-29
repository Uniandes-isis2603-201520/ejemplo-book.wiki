# API RESTful Backend Paso 1

  - [Configuración para inyección de dependencias](#configuración)
  - [Configuración servicios REST](#configuración-servicios-rest)
  - [DTOs](#dtos)
  - [Servicios](#servicios)
  - [Providers](#providers)
    - [CreatedFilter](#createdfilter)
    - [EJBExceptionMapper](#ejbexceptionmapper)
    - [WebApplicationExceptionMapper](#webapplicationexceptionmapper)

Ahora haremos la implementación de los servicios RESTful con JAX-RS utilizando una implementación llamada Jersey. Estos servicios serán los encargados de recibir peticiones HTTP por parte del frontend, e invocar los métodos de la capa lógica que realicen la tarea requerida.

> Se debe evitar al máximo incluir lógica de negocio en estos servicios. La lógica de negocio debe implementarse en el proyecto de lógica que crearemos más adelante. En el API RESTful debe tenerse únicamente validaciones correspondientes a la capa web (información de autenticación, autorización, acceso a parámetros de la petición o construcción de la respuesta).

## Configuración  para inyección de dependencias
### Configuración  del Pom.xml

En el archivo Pom.xml del proyecto web debe agregar la siguiente configuración: 
```xml
           <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-war-plugin</artifactId>
                <configuration>
                    <failOnMissingWebXml>false</failOnMissingWebXml>
                </configuration>
            </plugin>
```

### Creación de beans.xml
Luego en la misma carpeta se debe crear un archivo llamado beans.xml”, cuya existencia indica que se habilitará la inyección de dependencias. Para crear este archivo se debe se ejecutar los siguientes pasos:

1.  Hacer **clic derecho** sobre el proyecto web.
2. Seleccionar la opción `New > Other...`
3. En la categoría **Context and Dependency Injection** escoger el tipo de archivo **beans.xml (CDI Configuration File)**
4. Clic en **Finalizar**

> **IMPORTANTE:** Se debe cambiar el valor del atributo `bean-discovery-mode` por "all" del archivo _beans.xml_ generado por NetBeans, de lo contrario el contenedor no podrá realizar la inyección de dependencias.

El archivo tendrá la siguiente estructura:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://xmlns.jcp.org/xml/ns/javaee"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee http://xmlns.jcp.org/xml/ns/javaee/beans_1_1.xsd"
       bean-discovery-mode="all">
</beans>
```


## Configuración servicios REST

Para poder utilizar Jersey (la implementación de JAX-RS), es necesario incluir la dependencia a éste en el POM. Esto se hace añadiendo las dependencias al POM del proyecto web:

- `jersey-bom`: Se añade esta dependencia a `dependencyManagement`, la cual permitirá obtener las dependencias compatibles con la versión especificada.
- `jersey-container-servlet`: Dependencia de Jersey. En este caso no es necesario definir la versión ya que la dependencia anterior la especifica.

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.glassfish.jersey</groupId>
      <artifactId>jersey-bom</artifactId>
      <version>2.22.1</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>org.glassfish.jersey.containers</groupId>
        <artifactId>jersey-container-servlet</artifactId>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

Ahora tenemos acceso al API de Jersey. 

Ahora para crear servicios REST, es necesario configurar la aplicación de manera que sepa en qué ruta publicarlos. Para esto, es necesario crear un nuevo paquete `co.edu.uniandes.csw.bookstore.services` (dentro del forder `src/main/java`) y dentro de etse paquete, crear una clase Java, la cual llamaremos `RestConfig`. Esta clase tendrá  la anotación `@ApplicationPath`. 

Esta clase será la encargada de:

- Definir la ruta donde se exponen los servicios REST. En este caso la ruta será `bookstore-web/api`
- Definir qué servicios exponer: serán todos los servicios que se encuentren en el paquete  `co.edu.uniandes.csw.bookstore.services`
- Definir los filtros a utilizar (como por ejemplo LoggingFilter para mostrar las peticiones en los log) (en este ejemplo no tenemos)
- Definir los provider a utilizar (Los provider son interceptores que permiten realizar tareas al recibir o responder una petición). Para este ejemplo los providers se explican más adelante. Entre estos están los providers que manejarán las Excepciones. 

La clase quedará implementada de la siguiente manera:

```java
package co.edu.uniandes.csw.bookstore.services;

import org.glassfish.jersey.server.ResourceConfig;
import javax.ws.rs.ApplicationPath;

@ApplicationPath("api")
public class RestConfig extends ResourceConfig {

    public RestConfig() {
        packages("co.edu.uniandes.csw.bookstore.services");
        packages("co.edu.uniandes.csw.bookstore.providers");
    }
}
```
[Ir API REST](https://github.com/Uniandes-isis2603-201520/ejemplo-book/wiki/Backend-Paso-1#api-restful)

## Data Transfer Objects DTOs

Cuando se desarrolla un API REST, es importante diferenciar la representación del recurso de cualquier estructura de datos al interior de la aplicación.

Por ejemplo, en una aplicación financiera podría crearse un servicio que reciba los datos de un préstamo que desea el usuario y el sistema responda las cuotas que debe pagar. Esta es información que no se encuentra en base de datos (sino que es un resultado de un cálculo) y la respuesta tiene una estructura diferente. Por esta razón se crean los DTO, los cuales definen la estructura de los datos a transmitir por el API REST.

En esta implementación, los DTO son POJO (Plain Old Java Object). Estas clases deben tener la anotación `@XmlRootElement` para que estos puedan ser serializados y transmitidos por la red utilizando una librería llamada JAX-B que viene con Jersey.  Esta anotación permite serializar y deserializar los POJO a XML o a JSON. Para crear el DTO correspondiente con Book, se debe crear primero el paquete `co.edu.uniandes.csw.bookstore.dtos` y dentro de este la clase `BookDTO`. Esta clase debe contener los atributos que tendrán los objetos que se transmitirán por la red en formato JSON. A continuación la clase completa: 

```java
package co.edu.uniandes.csw.bookstore.dtos;

import java.util.Date;
import javax.xml.bind.annotation.XmlRootElement;

@XmlRootElement
public class BookDTO {

    private Long id;
    private String name;
    private String isbn;
    private String image;
    private Date publishDate;
    private String description;

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getIsbn() {
        return isbn;
    }

    public void setIsbn(String isbn) {
        this.isbn = isbn;
    }

    public String getImage() {
        return image;
    }

    public void setImage(String image) {
        this.image = image;
    }

    public String getDescription() {
        return description;
    }

    public void setDescription(String description) {
        this.description = description;
    }

    public Date getPublishDate() {
        return publishDate;
    }

    public void setPublishDate(Date publishDate) {
        this.publishDate = publishDate;
    }
}
```

## Servicios
Ahora creamos la clase `BookResource` en el mismo paquete que la clase `RestConfig`, en esta clase se expondrán todos los servicios de **Book**.
La clase deberá tener las siguientes anotaciones:

```java
package co.edu.uniandes.csw.bookstore.services;

import javax.ws.rs.Consumes;
import javax.ws.rs.Path;
import javax.ws.rs.Produces;
import javax.ws.rs.core.MediaType;

@Path("books")
@Consumes(MediaType.APPLICATION_JSON)
@Produces(MediaType.APPLICATION_JSON)
public class BookResource{

}
```

- `@Path`: Define la URL en la cual se publicará el servicio. Esta ruta es relativa a la definida en la anotación `@ApplicationPath` de `RestConfig`. En este caso, la ruta sería `/api/books`.
- `@Consumes`: Define el tipo de dato que recibirá. Se establece el formato JSON
- `@Produces`: Define el tipo de dato que responderá. Se establece el formato JSON

Adicionalmente, Jersey provee otras anotaciones que mapean métodos HTTP a métodos Java, con el fin de poder realizar diferentes acciones dependiendo del método HTTP. Entre estas anotaciones están `@GET`, `@POST`, `@PUT` y `@DELETE`. En el siguiente ejemplo está la firma del método `getBook`, el cual debe retornar una instancia de Book a partir de un ID:
```java
    @GET
    public List<BookDTO> getBook() {
        return null; //Implementar
    }

    @GET
    @Path("{id: \\d+}")
    public BookDTO getBook(@PathParam("id") Long id) {
        return null; //Implementar
    }

    @POST
    public BookDTO createBook(BookDTO dto) {
        return null; //Implementar
    }

    @PUT
    @Path("{id: \\d+}")
    public BookDTO updateBook(@PathParam("id") Long id, BookDTO dto) {
        return null; //Implementar
    }

    @DELETE
    @Path("{id: \\d+}")
    public void deleteBook(@PathParam("id") Long id) {
        //Implementar
    }
```

> El método recibe un DTO que, como se mencionó anteriormente, puede serializarse y deserializarse gracias a JAX-B

## Providers
Hay ocasiones en las que necesitamos realizar tareas que apliquen para todas las peticiones (o un subconjunto de estas) y no queremos repetir la implementación en cada recurso. Para estos escenarios Jersey provee los **Provider**. Estos permiten crear "filtros" para los recursos REST, de manera que podamos modificar la solicitud o la respuesta. Existen dos tipos de Provider:

- **Filter:** Permite modificar la solicitud o la respuesta. Estos deben implementar la interfaz `ContainerRequestFilter` o `ContainerResponseFilter`.
- **ExceptionMapper:** Permite capturar una excepción y modificar la respuesta cuando esto suceda. Estos deben implementar la interfaz `ExceptionMapper<T>`, donde T es la excepción a capturar.

> **IMPORTANTE:** Jersey ofrece la opción de *NameBinding*, lo cual permite que los provider solo se ejecuten para ciertos recursos. Esto se logra creando una anotación que debe estar tanto en el provider como en el recurso en el cual debe aplicarse. En caso de haber varias anotaciones, se requiere que el recurso que necesite su aplicación tenga al menos todas las que tiene el provider. Para mayor información ver la [documentación](https://jersey.java.net/documentation/latest/filters-and-interceptors.html#d0e9988)
>
> La siguiente anotación se implementa con este propósito:
>
> ```java
> package co.edu.uniandes.csw.bookstore.providers;
>
> import java.lang.annotation.Retention;
> import java.lang.annotation.RetentionPolicy;
> import javax.ws.rs.NameBinding;
>
> @NameBinding
> @Retention(RetentionPolicy.RUNTIME)
> public @interface StatusCreated {}
> ```

### CreatedFilter
Este filtro permite cambiar el estado de la respuesta del servidor de `200` a `201`. Se aplica solo para peticiones POST que crean registros en base de datos. Los recursos que requieran su aplicación deben estar anotados con `@StatusCreated`.
### EJBExceptionMapper
Permite capturar las excepciones de tipo `EJBException` para manipular la respuesta del servidor. La respuesta se transforma a `Error 500` y se envía como cuerpo del mensaje la causa inicial de la excepción.
### WebApplicationExceptionMapper
Permite capturar las excepciones de tipo `WebApplicationException` para transformar la respuesta del servidor, la cual ahora lleva en el cuerpo el mensaje de la excepción, manteniendo el código de estado de la misma.