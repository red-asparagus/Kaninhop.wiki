This is example of default xml structure for Kaninhop.

**workspace**
* name : name of workspace to create in repo

**node**
* name : name of node to create 
* type : type of node
* value : if node is with value, then this node will processed as property  

Remark: in future type attribute will define other types: Date, boolean etc.

### data.xml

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

JUnit test:
Using specific for your file parser (xml/yaml), you create DataModel object, which you can modify (change workspace name, change structure etc.), then you should pass this model to JCRRepoDataImport:createRepositoryFromModel. Voila! You have JAckrabbit repo.

Remark: you must close() report after test.

### Java test:

```java
public class JCRRepoDataImportTest {

    private final String TEST_WORKSPACE = "test-workspace";

    private JCRRepoDataImport dataImport = new JCRRepoDataImport();

    private static InMemoryJcrRepository repository;

    @BeforeClass
    public static void beforeClass() throws RepositoryException, IOException, URISyntaxException {
        AbstractParser parser = new SimpleXmlParser("/data.xml");
        repository = dataImport.createRepositoryFromModel(parser.getModel());
    }

    @Test
    public void testQuery() {
        Session session = repository.login(ADMIN_CREDENTIALS, TEST_WORKSPACE);
        QueryManager queryManager = session.getWorkspace().getQueryManager();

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
