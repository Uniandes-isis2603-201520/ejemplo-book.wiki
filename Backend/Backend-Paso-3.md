# Pruebas unitarias (rama pasob3)
Ahora implementaremos las pruebas unitarias para la capa de persistencia y la capa lógica, con el fin de mantener un control de calidad sobre cada uno de los componentes de las mismas.

## Dependencias
Para ejecutar las pruebas es necesario añadir las siguientes dependencias al `pom.xml`:

- **JUnit:** *Framework* para implementación de pruebas en Java.
- **Arquillian:** Plataforma para gestionar el contenedor de las pruebas, facilitando la implementación de las mismas.
- **Glassfish Embedded:** Servidor de Glassfish embebido.
- **Arquillian Glassfish Embedded:** Conector que permite a Arquillian manipular Glassfish Embedded.
- **Podam:** Herramienta de generación de datos aleatorios.

Dado que estas dependencias serán utilizadas tanto en la capa lógica como en la capa de servicios (se verá en un paso posterior), incluiremos las dependencias en el POM del proyecto padre, de manera que sean definidas en un solo lugar y los proyectos de lógica y api hereden esta configuración.

> La dependencia `arquilliam-bom` en `dependencyManagement` permite configurar la versión de Arquillian y de sus dependencias transitivas.

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.jboss.arquillian</groupId>
            <artifactId>arquillian-bom</artifactId>
            <version>1.1.11.Final</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
<dependencies>
    <dependency>
        <groupId>junit</groupId>
        <artifactId>junit</artifactId>
        <version>4.12</version>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.jboss.arquillian.junit</groupId>
        <artifactId>arquillian-junit-container</artifactId>
    </dependency>
    <dependency>
        <groupId>org.glassfish.main.extras</groupId>
        <artifactId>glassfish-embedded-all</artifactId>
        <version>4.1.1</version>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.jboss.arquillian.container</groupId>
        <artifactId>arquillian-glassfish-embedded-3.1</artifactId>
        <version>1.0.0.CR4</version>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>uk.co.jemos.podam</groupId>
        <artifactId>podam</artifactId>
        <version>6.0.2.RELEASE</version>
    </dependency>
</dependencies>
```

## Persistencia de pruebas
Dado que las pruebas van a interactuar con una base de datos, se recomienda crear un archivo `persistence.xml` que le permita acceder a la base de datos que trae por defecto Glassfish Embedded. Para esto, basta con definir el archivo sin el elemento `<jta-data-source>`. Dado que este archivo solo será usado para pruebas, debemos ubicarlo en `src/test/resources/META-INF`.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<persistence version="2.0" xmlns="http://java.sun.com/xml/ns/persistence" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://java.sun.com/xml/ns/persistence http://java.sun.com/xml/ns/persistence/persistence_2_0.xsd">
    <persistence-unit name="BookStorePU" transaction-type="JTA">
        <provider>org.eclipse.persistence.jpa.PersistenceProvider</provider>
        <exclude-unlisted-classes>false</exclude-unlisted-classes>
        <shared-cache-mode>NONE</shared-cache-mode>
        <properties>
            <property name="eclipselink.ddl-generation" value="drop-and-create-tables"/>
            <property name="eclipselink.logging.level" value="WARNING"/>
        </properties>
    </persistence-unit>
</persistence>
```

## Generación de datos
Para la generación de los datos de las pruebas se usará [Podam][podam]. Esta herramienta permite crear datos aleatorios para POJOs. Por defecto, Podam sabe generar datos aleatorios para algunos tipos de dato como `String`, `Integer`, entre otros. Sin embargo, para tipos más específicos como `Date` es necesario indicarle cómo generar los datos a través de **Estrategias**.

En el caso de nuestra aplicación, las fechas en base de datos se guardan sin hora (debido al uso de `@Temporal(TemporalType.DATE)`), además que Derby (el motor que usamos por defecto) tiene una fecha máxima de `9999/12/12`, razón por la cual se creó la estrategia `co.edu.uniandes.csw.crud.api.podam.strategy.DateStrategy`.

Para usar esta estrategia basta con anotar el atributo de tipo `Date` con `@PodamStrategyValue(DateStrategy.class)`. De esta manera, Podam la usara para ese atributo específico.

## Pruebas
Las pruebas unitarias a implementar para la capa lógica y la capa de persistencia tienen los siguientes elementos en común:

- Se crea un despliegue independiente en Glassfish embedido, en el cual se ejecutarán las pruebas. De esta manera se asegura que las pruebas utilizan únicamente aquellas clases o paquetes que se añaden explícitamente.
- Los métodos de prueba se ejecutan dentro de dicho contenedor independiente, para tener acceso al mismo contexto del contenedor. Con esto se puede preparar el ambiente antes de la ejecución de las pruebas, por ejemplo, para definir los datos iniciales en la base de datos de pruebas.

## Creación de archivo de pruebas
Para crear una nueva prueba se debe crear un nuevo archivo de JUnit:

- Clic derecho en el proyecto `bookstore-logic`
- Seleccionar el menú `New > Other...`
- En la categoría **Unit Tests** seleccionar la opción **JUnit Test**
- Escoger un nombre y ubicación para el archivo

Para ejecutar las pruebas con arquillian es necesario:

- Anotar la clase con `@RunWith(Arquillian.class)`. Esto indica a JUnit que las pruebas debe ejecutarlas Arquillian
- Crear un método `public static` y anotado con `@Deployment`. Esto indica a Arquillian que este método es el que crea el paquete a desplegar en el contenedor de pruebas (en este caso Glassfish Embedded). El objeto retornado debe retornar una instancia de  `org.jboss.shrinkwrap.api.Archive<>` o sus subclases, la cual empaqueta únicamente las clases necesarias para la ejecución de las pruebas. Adicionalmente se debe agregar todos los archivos de configuración necesarios. En este caso el persistence.xml donde se configura la unidad de persistencia y el beans.xml dado que hay inyección de dependencias.

Por ejemplo, la clase `BookPersistenceTest` tiene la siguiente configuración:

```java
@RunWith(Arquillian.class)
public class BookPersistenceTest {

    @Deployment
    public static JavaArchive createDeployment() {
        return ShrinkWrap.create(JavaArchive.class)
                .addPackage(BookEntity.class.getPackage())
                .addPackage(BookPersistence.class.getPackage())
                .addAsManifestResource("META-INF/persistence.xml", "persistence.xml")
                .addAsManifestResource("META-INF/beans.xml", "beans.xml");
    }
}
```

## Configuración y creación de los datos de prueba
Utilizamos la anotación `@Before` sobre un método `configTest` que se ejecutará antes de cada una de las pruebas. Este método borra la base de datos y luego, utilizando Podam, crea tres registros en la base de datos que serán utilizados en varias de las pruebas. .

```java
@Inject
UserTransaction utx;

@Before
public void configTest() {
    try {
        utx.begin();
        clearData();
        insertData();
        utx.commit();
    } catch (Exception e) {
        e.printStackTrace();
        try {
            utx.rollback();
        } catch (Exception e1) {
            e1.printStackTrace();
        }
    }
}
```

Los métodos `clearData()` e `insertData()` se muestran a continuación. Note que los valores de los datos de prueba se construyen con Podam.

```java
private void clearData() {
    em.createQuery("delete from BookEntity").executeUpdate();
}

private List<BookEntity> data = new ArrayList<>();

private void insertData() {
    for (int i = 0; i < 3; i++) {
        BookEntity entity = factory.manufacturePojo(BookEntity.class);
        em.persist(entity);
        data.add(entity);
    }
}
```
## Creación de una prueba
Cada una de las pruebas debe estar en un método independiente que está anotado con `@Test` y tener al menos una invocación a `Assert`.
El siguente fragmento muestra la estructura del método `BookPersistence.create`. Primero hay una creación de datos, luego la invocación al método que se va aprobar y luego la comparación utilizando un manejador de persistencia distinto (no un método de los que se está probando).

```java
@Test
public void createBookTest() {
    BookEntity newEntity = factory.manufacturePojo(BookEntity.class);
    BookEntity result = bookPersistence.create(newEntity);

    Assert.assertNotNull(result);

    BookEntity entity = em.find(BookEntity.class, result.getId());

    Assert.assertEquals(newEntity.getName(), entity.getName());
    Assert.assertEquals(newEntity.getIsbn(), entity.getIsbn());
    Assert.assertEquals(newEntity.getImage(), entity.getImage());
    Assert.assertEquals(newEntity.getDescription(), entity.getDescription());
    Assert.assertEquals(newEntity.getPublishDate(), entity.getPublishDate());
}
```

Los demás métodos siguen una estructura parecida y pueden verse en el archivo `BookPersistence.java`.

[podam]: https://github.com/mtedone/podam "Podam"

> Las pruebas de lógica y persistencia se crean con la misma estructura, y solo se diferencian en la capa que evaluan. Las pruebas de persistencia inyectan los *bean* de persistencia para verificar sus métodos, mientras que las pruebas de lógica inyectan los *bean* de lógica para probar los métodos de estos (los cuales también afectan relaciones entre las clases). de igual manera, se debe revisar atentamente que el método de *deployment* de cada prueba contenga los archivos necesarios para su ejecución.