# Pruebas funcionales
La interfaz de usuario es el medio por el cual el usuario final accederá la aplicación, por lo cual se debe asegurar en todo momento que esta funcione correctamente. Para lograr esto se implementan las pruebas funcionales, las cuales permiten automatizar el proceso de interacción con el navegador, asegurando que los escenarios probados se mantengan disponibles. Para estas pruebas se hace uso de **Selenium**, una herramienta que permite controlar el navegador a partir de código.

## Dependencias
Para implementar estas pruebas usaremos:

- **Arquillian Drone:** Extensión de Arquillian que permite inyectar una instancia de Selenium sin necesidad de configuración extensiva.
- **Arquillian Graphene:** Extensión de Arquillian que ofrece anotaciones que permiten encontrar elementos web, crear abstracciones de páginas y darle mejor estructura a las pruebas funcionales.

Para poder usar estas extensiones debemos añadir lo siguiente al POM del proyecto web:

```xml
<dependencyManagement>
    <dependencies>
        <!-- Manejo de dependencias de Arquillian Drone -->
        <dependency>
            <groupId>org.jboss.arquillian.extension</groupId>
            <artifactId>arquillian-drone-bom</artifactId>
            <version>2.0.0.CR1</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
        <!-- Manejo de dependencias de Selenium -->
        <dependency>
            <groupId>org.jboss.arquillian.selenium</groupId>
            <artifactId>selenium-bom</artifactId>
            <version>2.53.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
<dependencies>
    <!-- Dependencia a Graphene -->
    <dependency>
        <groupId>org.jboss.arquillian.graphene</groupId>
        <artifactId>graphene-webdriver</artifactId>
        <version>2.0.3.Final</version>
        <type>pom</type>
        <scope>test</scope>
    </dependency>
</dependencies>
```

## Configuración del navegador
Es necesario crear el archivo `src/test/resources/arquillian.xml` para especificar qué navegador será usado para las pruebas (por defecto PhantomJS). En nuestro caso le indicamos que se usará **firefox**:

```xml
<?xml version="1.0"?>
<arquillian xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xmlns="http://jboss.org/schema/arquillian"
            xsi:schemaLocation="http://jboss.org/schema/arquillian http://www.jboss.org/schema/arquillian/arquillian_1_0.xsd">
    <extension qualifier="webdriver">
        <property name="browser">firefox</property>
    </extension>
</arquillian>
```

## Creación de páginas abstractas
Arquillian Graphene nos permite abstraer comportamiento de las diferentes páginas de la aplicación en clases Java. De esta manera podemos reutilizar comportamiento. Por ejemplo, en el siguiente fragmento de código abstraemos los elementos importantes de la interfaz de editoriales a través de las anotaciones `@FindBy`. Adicionalmente, creamos métodos públicos que permiten interactuar con estos elementos para completar procesos como crear una editorial.

```java
package co.edu.uniandes.csw.bookstore.selenium.pages;

import co.edu.uniandes.csw.bookstore.dtos.EditorialDTO;
import static org.jboss.arquillian.graphene.Graphene.waitAjax;
import static org.jboss.arquillian.graphene.Graphene.waitGui;
import org.jboss.arquillian.graphene.page.Location;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.support.FindBy;

@Location("#/editorial") //Ruta de la página
public class EditorialPage {

    /* La anotación FindBy permite buscar elementos a partir
     * de diferentes estrategias. En este caso todos los buscamos
     * por atributo id
     */
    @FindBy(id = "create-editorial")
    private WebElement createButton;

    @FindBy(id = "refresh-editorial")
    private WebElement refreshButton;

    @FindBy(id = "save-editorial")
    private WebElement saveButton;

    @FindBy(id = "name")
    private WebElement nameInput;

    @FindBy(id = "0-edit-btn")
    private WebElement editFirstButton;

    @FindBy(id = "0-delete-btn")
    private WebElement deleteFirstButton;

    //Abstracción de pasos para crear editorial
    public void createEditorial(EditorialDTO dto) {
        createButton.click();
        saveEditorial(dto);
    }

    //Abstracción de pasos para editar editorial
    public void editFirstEditorial(EditorialDTO dto) {
        waitGui().until().element(editFirstButton).is().visible();
        editFirstButton.click();
        waitAjax().until().element(saveButton).is().visible();

        saveEditorial(dto);
    }

    // Abstracción de pasos para borrar editorial
    public void deleteFirstEditorial() {
        waitGui().until().element(deleteFirstButton).is().visible();
        deleteFirstButton.click();
        waitAjax().until().element(deleteFirstButton).is().not().present();
    }

    //Abstracción de pasos para guardar editorial
    private void saveEditorial(EditorialDTO dto) {
        waitGui().until().element(saveButton).is().visible();

        nameInput.clear();
        nameInput.sendKeys(dto.getName());

        saveButton.click();
        waitAjax().until().element(refreshButton).is().visible();
    }
}
```

### Creación de pruebas
Habiendo definido las páginas abstractas, es hora de crear los archivos de prueba. Estos deben tener como nombre `**IT.java`, `IT**.java` o `**ITCase.java` para que la extensión **Failsafe** de maven los tenga en cuenta.

En estos archivos, como en las pruebas anteriores, creamos un método anotado con `@Deployment` que crea el paquete a desplegar en Glassfish Embedded. También es necesario usar la anotación `@ArquillianResource` para saber la dirección en la cual se desplegó la aplicación, tal como se hizo en las pruebas REST.

Un aspecto adicional que tienen las pruebas funcionales es el uso de la anotación `@Drone` para la inyección del WebDriver (controlador de Selenium). De esta manera, Arquillian se encarga de la creación de esta instancia, teniendo en cuenta el navegador configurado en `arquillian.xml`.

Finalmente, en las pruebas hacemos uso de las páginas abstractas creadas para validar que la interfaz cumpla con

```java
@RunWith(Arquillian.class)
public class EditorialIT {

    // testable = false evita que las pruebas se ejecuten en el contenedor
    @Deployment(testable = false)
    public static WebArchive createDeployment() {
        return ShrinkWrap.create(WebArchive.class)
                // Se agrega la dependencia a la logica con el nombre groupid:artefactid:version (GAV)
                .addAsLibraries(Maven.resolver()
                        .resolve("co.edu.uniandes.csw.bookstore:bookstore-logic:1.0-SNAPSHOT")
                        .withTransitivity().asFile())
                // Se agregan los compilados de los paquetes de servicios
                .addPackage(EditorialResource.class.getPackage())
                .addPackage(EditorialDTO.class.getPackage())
                .addPackage(EditorialConverter.class.getPackage())
                .addPackage(EJBExceptionMapper.class.getPackage())
                .addPackage(DateAdapter.class.getPackage())
                .addPackage(CreatedFilter.class.getPackage())
                // El archivo que contiene la configuracion a la base de datos.
                .addAsResource("META-INF/persistence.xml", "META-INF/persistence.xml")
                // El archivo beans.xml es necesario para injeccion de dependencias.
                .addAsWebInfResource(new File("src/main/webapp/WEB-INF/beans.xml"))
                // El archivo web.xml es necesario para el despliegue de los servlets
                .setWebXML(new File("src/main/webapp/WEB-INF/web.xml"))
                // Inclusión de archivos web como *.html *.js y *.css
                .merge(ShrinkWrap.create(GenericArchive.class).as(ExplodedImporter.class)
                        .importDirectory("src/main/webapp").as(GenericArchive.class), "/");
    }

    @Drone //Inyección del WebDriver
    private WebDriver browser;

    @ArquillianResource //Inyección de la ruta de despliegue
    private URL deploymentURL;

    //Instancia de Podam
    private static PodamFactory factory = new PodamFactoryImpl();

    @Before //Navegación a la aplicación desplegada antes de cada prueba
    public void loadPage() throws InterruptedException {
        browser.get(deploymentURL.toExternalForm());

        /* Se hace una pausa de 5 segundos para dar tiempo a que termine la carga
         * inicial de registros
         */
        Thread.sleep(5000);
    }

    @Test
    @InSequence(1) // Anotación para definir orden de ejecución
    public void createEditorial(@InitialPage EditorialPage editorialPage) {
        // Generación de datos con PODAM
        EditorialDTO editorial = factory.manufacturePojo(EditorialDTO.class);

        //Uso de lógica de páginas abstractas
        editorialPage.createEditorial(editorial);

        // Validación del resultado de la prueba
        WebElement name1 = browser.findElement(By.id("0-name"));
        Assert.assertTrue(name1.isDisplayed());
        Assert.assertEquals(editorial.getName(), name1.getText());
    }

    // ...
}
```