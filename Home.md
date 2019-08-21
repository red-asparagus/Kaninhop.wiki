Welcome to the Kaninhop wiki!

### Usage:

#### data.xml

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no" ?>
<data>
    <workspace name="test-workspace">
        <node name="node1" type="jcr:contentNode">
            <node name="subnode1" type="zxc:contentType">
                <node name="value1" value="The quick brown fox jumps over the lazy dog" type="String"/>
            </node>
        </node>
    </workspace>
</data>
```

#### Java test:

```java
public class JCRRepoDataImportTest {

    private final String TEST_WORKSPACE = "test-workspace";

    private JCRRepoDataImport dataImport = new JCRRepoDataImport();

    @BeforeClass
    public static void beforeClass() throws RepositoryException, IOException, URISyntaxException {
        AbstractParser parser = new SimpleXmlParser("/data.xml");
        repository = dataImport.createRepositoryFromModel(parser.getModel());
    }

    @Test
    public void testQuery() {
        Session blogSession = repository.login(ADMIN_CREDENTIALS, TEST_WORKSPACE);
        QueryManager queryManager = blogSession.getWorkspace().getQueryManager();

        Query query = queryManager.createQuery("select p.* from [jcr:contentNode] as p");

        /////////////////
        /// your code
        /////////////////
    }

    @AfterClass
    public static void afterClass() {
        // you must close repo
        repository.close();
    }
}
```