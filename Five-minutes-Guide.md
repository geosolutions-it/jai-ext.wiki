JAI-EXT Maven artifacts can be found at the following [link](http://maven.geosolutions.it/it/geosolutions/jaiext/) inside the GeoSolutions Maven repository. 

For downloading the JAI-EXT artifacts directly into another project the user must follow 2 simple steps:

* Add the GeoSolutions Maven repository to the **pom.xml** file:
```xml
  <repositories>
    <repository>
      <id>geosolutions</id>
      <name>GeoSolutions Repository</name>
      <url>http://maven.geo-solutions.it</url>
    </repository>
  </repositories>
```

* Add the Jai-Ext dependency to the **pom.xml**:
```xml
<dependencies>
     <dependency>
        <groupId>it.geosolutions.jai-ext</groupId>
       <artifactId>jai-ext</artifactId>
       <version>${project.version}</version>
     </dependency>
</dependencies>
```