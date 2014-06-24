JAI-EXT Maven artifacts can be found at the following [link](http://maven.geo-solutions.it/it/geosolutions/jaiext/) inside the GeoSolutions Maven repository. 

For using the JAI-EXT artifacts directly into another project the user must follow 2 simple steps:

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

* Add then add the Jai-Ext dependency required to the **pom.xml**. For example for the *mosaic* operation:
```xml
<dependencies>
     <dependency>
        <groupId>it.geosolutions.jaiext.mosaic</groupId>
       <artifactId>jt-mosaic</artifactId>
       <version>${project.version}</version>
     </dependency>
</dependencies>
```