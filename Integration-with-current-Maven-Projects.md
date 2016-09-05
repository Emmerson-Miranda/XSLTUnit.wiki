Follow next steps:

* Open your pom.xml and:
* * Configure the root/base folder when the tool starts to search the resources.
* * Add the xsltunit build extension.
* Create the file xsltunit-definition.xml inside folder src/main/resources.

```xml
  <properties>
  	<xsltunit.root>C:\someFolder\xsltunit-prj1</xsltunit.root>
  </properties>

  <build>
  	<extensions>
  	   <extension>
              <groupId>org.emmerson.xsltunit</groupId>
              <artifactId>xsltunit-maven-lifecycle</artifactId>
              <version>1.0.0</version>
           </extension>
  	</extensions>
  </build>
```
