ClassGraph (formerly known as FastClasspathScanner) is a fast classpath and module path scanner for JVM languages.

## ClassGraph API

* [See the API docs here](https://github.com/classgraph/classgraph/wiki/ClassGraph-API)
* [Browse the JavaDoc](https://javadoc.io/doc/io.github.classgraph/classgraph/)
* [View the code examples](https://github.com/classgraph/classgraph/wiki/Code-examples)
* [See these notes on porting from the FastClasspathScanner v3 API to the ClassGraph v4 API](https://github.com/classgraph/classgraph/wiki/Porting-FastClasspathScanner-code-to-ClassGraph)

## Downloading

### Maven dependency

```xml
<dependency>
    <groupId>io.github.classgraph</groupId>
    <artifactId>classgraph</artifactId>
    <version>LATEST</version>
</dependency>
```

### Pre-built JARs

You can get pre-built JARs (usable in JRE 1.7 or later) from [Sonatype](https://oss.sonatype.org/#nexus-search;quick~io.github.classgraph).

## Use as a module

To use ClassGraph as a Java module, add the jar dependency to your project's module path, then add the following to your `module-info.java`: 

```
requires io.github.classgraph;
```

If when trying to run your code, you get the following exception, the problem is that the code you are trying to run is modular, but the ClassGraph jar was added to the regular classpath, not the module path:

```
java.lang.NoClassDefFoundError: io/github/classgraph/ClassGraph
```  

In this case, if you manually added the ClassGraph jar to an Eclipse project, go to *Project Properties > Java Build Path > Libraries > Classpath > classgraph-X.Y.Z.jar*, open the dropdown, double click on *Is not modular*, and check the box at the top, *Defines one or more modules*, then *OK*, then *Apply and Save*.

If you are launching from the commandline, make sure both your project and ClassGraph are on the module path, not the classpath.  


### Building from source

The following commands will build the most recent version of ClassGraph from git master. The compiled package will then be in the "classgraph/target" directory.

```
git clone https://github.com/classgraph/classgraph.git
cd classgraph
export JAVA_HOME=/usr/java/default   # Or similar -- Maven needs JAVA_HOME
mvn -Dmaven.test.skip=true package
```
