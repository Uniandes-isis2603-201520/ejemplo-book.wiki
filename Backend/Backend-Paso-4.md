# Pruebas del API REST
El API REST es el punto de contacto con el cliente web. El API define el contrato con el cual los clientes van a utilizar el backend de la aplicación.  Por esta razón es de gran importancia asegurarse que los cambios al interior de la aplicación no impacten deliberadamente la funcionalidad acordada a través del API. Para esto se crean las pruebas de integración, en las que se valida con pruebas de _caja negra_ que los recursos REST funcionen correctamente.

## Configuración de dependencias
Para poder usar las pruebas de integración aprovecharemos las dependencias de Arquillian implementadas en el paso anterior en el POM del proyecto padre. Sin embargo, se necesitamos unas herramientas extra para las pruebas de integración:

- **ShrinkWrap Resolver:** Permite resolver dependencias usando identificadores de Maven. De esta manera evitamos agregar uno por uno los archivos de las dependencias y podemos agragar un jar completo, en este caso, el jar de la lógica. 
- **Maven Failsafe Plugin:** Este plugin es el encargado de ejecutar las pruebas de integración.

Estas dependencias se agregar al POM del proyecto *web*:
```xml
</dependencies>
    <!-- ... -->
    <dependency>
        <groupId>org.jboss.shrinkwrap.resolver</groupId>
        <artifactId>shrinkwrap-resolver-depchain</artifactId>
        <scope>test</scope>
        <type>pom</type>
    </dependency>
</dependencies>
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-failsafe-plugin</artifactId>
            <version>2.19.1</version>
            <executions>
                <execution>
                    <goals>
                        <goal>integration-test</goal>
                        <goal>verify</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

## Configuración de generación de datos
Cuando estabamos haciendo las pruebas unitarias para la capa lógica y persistencia, añadimos a las entidades anotaciones de Podam que permitían definir la estrategia para la generación de fechas, al igual que las anotaciones para excluir la generación de datos de las relaciones.

En las pruebas de integración se usa los DTO en vez de las entidades, razón por la cual es necesario añadir a estos las anotaciones de Podam pertinentes:

```java
@XmlRootElement
public class BookDTO {

    private Long id;
    private String name;
    private String isbn;
    private String image;
    @PodamStrategyValue(DateStrategy.class) //Generación de fechas sin hora
    private Date publishDate;
    private String description;

    @PodamExclude // Excluir generación de datos
    private EditorialDTO editorial;

    private List<ReviewDTO> reviews = new ArrayList<>();
}
```

## Persistencia en pruebas de integración
Igual que en las pruebas unitarias, en las de integración es necesario crear un archivo `src/test/resources/META-INF/persistence.xml` que permita a la aplicación acceder a la base de datos que tiene por defecto Glassfish Embedded. De esta manera evitamos que la manipulación de datos altere el ambiente de producción.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<persistence version="2.0" xmlns="http://java.sun.com/xml/ns/persistence" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://java.sun.com/xml/ns/persistence http://java.sun.com/xml/ns/persistence/persistence_2_0.xsd">
    <persistence-unit name="BookStorePU" transaction-type="JTA">
        <provider>org.eclipse.persistence.jpa.PersistenceProvider</provider>
        <class>co.edu.uniandes.csw.bookstore.entities.BookEntity</class>
        <class>co.edu.uniandes.csw.bookstore.entities.ReviewEntity</class>
        <class>co.edu.uniandes.csw.bookstore.entities.AuthorEntity</class>
        <class>co.edu.uniandes.csw.bookstore.entities.EditorialEntity</class>
        <exclude-unlisted-classes>true</exclude-unlisted-classes>
        <shared-cache-mode>NONE</shared-cache-mode>
        <properties>
            <property name="eclipselink.ddl-generation" value="drop-and-create-tables"/>
            <property name="eclipselink.logging.level" value="FINE"/>
        </properties>
    </persistence-unit>
</persistence>
```

## Configuración de las pruebas
Las pruebas de integración son similares a las unitarias del paso anterior en los siguientes aspectos:

- Cada clase de pruebas debe anotarse con `@RunWith(Arquillian.class)` para indicarle a JUnit que Arquillian hará la ejecución de las pruebas.
- Cada clase de pruebas debe tener un método público, estático, anotado con `@Deployment` y que devuelva una instancia de `Archive<>`.
- Cada método de pruebas debe estar anotado con `@Test`

Sin embargo, también se presenta las siguientes diferencias:

- Las pruebas son de caja negra.
- No se tiene acceso al `EntityManager` de la aplicación, por lo que no se puede insertar datos iniciales en la aplicación.
- Las pruebas de integración pueden dependen unas de otras, por lo cual se define un orden de ejecución.

### Despliegue de caja negra
Las pruebas de integración son pruebas de caja negra, es decir, no se tiene acceso al interior de la aplicación. Para lograr esto, la anotación `@Deployment` debe llevar el parámetro `testable=false`, quedando finalmente como `@Deployment(testable=false)`. De esta manera, Arquillian ejecuta las pruebas en una JVM diferente a la que usa para desplegar la aplicación.

```java
@Deployment(testable = false)
public static WebArchive createDeployment() {
    return ShrinkWrap.create(WebArchive.class)
            // Se agrega la dependencia a la logica con el nombre groupid:artifactid:version (GAV)
            .addAsLibraries(Maven.resolver()
                    .resolve("co.edu.uniandes.csw.bookstore:bookstore-logic:1.0-SNAPSHOT")
                    .withTransitivity().asFile())
            // Se agregan los compilados de los paquetes de servicios
            .addPackage(BookResource.class.getPackage())
            .addPackage(BookDTO.class.getPackage())
            .addPackage(BookConverter.class.getPackage())
            .addPackage(EJBExceptionMapper.class.getPackage())
            .addPackage(DateAdapter.class.getPackage())
            .addPackage(CreatedFilter.class.getPackage())
            // El archivo que contiene la configuracion a la base de datos.
            .addAsResource("META-INF/persistence.xml", "META-INF/persistence.xml")
            // El archivo beans.xml es necesario para injeccion de dependencias.
            .addAsWebInfResource(new File("src/main/webapp/WEB-INF/beans.xml"))
            // El archivo web.xml es necesario para el despliegue de los servlets
            .setWebXML(new File("src/main/webapp/WEB-INF/web.xml"));
}
 ```

### Creación del cliente REST
Para la ejecución de estas pruebas es necesario crear un cliente REST que permita hacer peticiones HTTP a la aplicación deplegada. Esto se hace mediante el API de JAX-RS:

```java
private WebTarget target; //Instancia de cliente apuntando al API
private final String apiPath = "api"; // Ruta relativa del API REST

@ArquillianResource // Carga automáticamente la ruta donde está desplegado el servidor de pruebas
private URL deploymentURL;

@Before // Se ejecuta antes de cada prueba
public void setUpTest() {
    target = ClientBuilder.newClient().target(deploymentURL.toString()).path(apiPath); // Construcción del cliente
}
```

## Creación de datos de prueba
Antes de iniciar cada clase de pruebas, se crea en memoria una colección de datos aleatorios a usar para la ejecución de las mismas, esto se logra gracias a la anotación `@BeforeClass`

```java
@BeforeClass
public static void setUp() {
    insertData();
}

public static void insertData() {
    for (int i = 0; i < 5; i++) {
        BookDTO book = factory.manufacturePojo(BookDTO.class);
        book.setPublishDate(getMaxDate());
        book.setId(i + 1L);
        List<ReviewDTO> reviewsList = new ArrayList<>();
        for (int j = 0; j < 5; j++) {
            ReviewDTO reviews = factory.manufacturePojo(ReviewDTO.class);
            reviews.setId(i + 1L);
            reviewsList.add(reviews);
        }

        book.setReviews(reviewsList);

        oraculo.add(book);

        AuthorDTO authors = factory.manufacturePojo(AuthorDTO.class);
        authors.setId(i + 1L);
        oraculoAuthors.add(authors);
    }
}
```

### Ejecución de las pruebas
Como mencionamos anteriormente, las pruebas de integración pueden ser dependientes entre ellas. Por ejemplo, para poder consultar un registro primero hay que crearlo. Por esta razón, las pruebas creadas para el API REST llevan cada una la anotación `@InSequence`. Esta anotación permite establecer el orden en que se ejecutará cada tarea a través de la asignación de prioridad.

```java
@Test
@InSequence(1) // Se ejecuta esta prueba primero
public void createBookTest() {
    // Se consulta dato en memoria de un objeto book
    BookDTO book = oraculo.get(0);

    // Se hace petición POST /api/books enviando un objeto book
    Response response = target.path(bookPath).request()
            .post(Entity.entity(book, MediaType.APPLICATION_JSON));

    // Se lee la respuesta del servidor
    BookDTO bookTest = (BookDTO) response.readEntity(BookDTO.class);

    // Se valida que el código HTML de respuesta sea 201
    Assert.assertEquals(CREATED, response.getStatus());

    /* Se valida que el objeto recibido tenga un ID asignado y los atributos correspondan
     * a los datos enviados
     */
    Assert.assertEquals(book.getId(), bookTest.getId());
    Assert.assertEquals(book.getName(), bookTest.getName());
    Assert.assertEquals(book.getDescription(), bookTest.getDescription());
    Assert.assertEquals(book.getIsbn(), bookTest.getIsbn());
    Assert.assertEquals(book.getImage(), bookTest.getImage());
}
```