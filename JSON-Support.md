Edit the file xsltunit-definition.xml inside folder src/main/resources.

Use the properties _json-sources_ and _json-xml-root_ inside test element. 

**Note:** If you use _json-sources_ the system ignores xml-sources.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<xsltunit version="1.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="https://raw.githubusercontent.com/Emmerson-Miranda/XSLTUnit/master/xsltunit-definition-1.0.0.xsd">

	<suite key="test-suite-1" description="Fist suite">
		<test key="t01-first.xslt" 
                      xslt="xslt/mozilla/first.xslt" 
                      xsd="xsd/mozilla/f*.xsd" 
                      json-sources="json/**/f*.json" 
                      json-xml-root="jsonObject" 
                      description="Test one" />
	</suite>

</xsltunit>
```
Example:
![JSON to XML output](https://github.com/Emmerson-Miranda/XSLTUnit/blob/master/images/json2xml-output.png)

# How it works
The system generate a new XML file for each json file that match with the expression in the property _json-sources_ and use that XMLfile to transform with the XSLT and finally validate against the XSD.

**Note:** If the XML file exists, the tool doesn't generate other again. If you make changes in your JSON file, delete the XML file associated.