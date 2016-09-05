By default XSLTUnit search all resources under **src/main/resources** folder.

If you have your XSLT, XSD and XMLs located in other folder, you can specify that adding the property _xsltunit.root_ to your *pom.xml*.

```xml
  <properties>
  	<xsltunit.root>C:\anotherPath\xsltunit-prj1</xsltunit.root>
  </properties>
```