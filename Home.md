## FastClasspathScanner API

* [See the API docs here](https://github.com/fast-classpath-scanner/fast-classpath-scanner/wiki/FastClasspathScanner-API)
* [Browse the JavaDoc](https://javadoc.io/doc/io.github.fast-classpath-scanner/fast-classpath-scanner/)

## Downloading

### Maven dependency

```xml
<dependency>
    <groupId>io.github.fast-classpath-scanner</groupId>
    <artifactId>fast-classpath-scanner</artifactId>
    <version>LATEST</version>
</dependency>
```

### Pre-built JARs

You can get pre-built JARs (usable in JRE 1.7 or later) from [Sonatype](https://oss.sonatype.org/#nexus-search;quick~io.github.fast-classpath-scanner).

### Building from source

The following commands will build the most recent version of FastClasspathScanner from git master. The compiled package will then be in the "fast-classpath-scanner/target" directory.

```
git clone https://github.com/fast-classpath-scanner/fast-classpath-scanner.git
cd fast-classpath-scanner
export JAVA_HOME=/usr/java/default   # Or similar -- Maven needs JAVA_HOME
mvn -Dmaven.test.skip=true package
```

## Use as a module

To use FastClasspathScanner as a Java module, add the jar dependency to your project's module path, then add the following to your `module-info.java`: 

```
requires io.github.fastclasspathscanner;
```

If when trying to run your code, you get the following exception, the problem is that the code you are trying to run is modular, but the FastClasspathScanner jar was added to the regular classpath, not the module path:

```
java.lang.NoClassDefFoundError: io/github/fastclasspathscanner/FastClasspathScanner
```  

In this case, if you manually added the FastClasspathScanner jar to an Eclipse project, go to *Project Properties > Java Build Path > Libraries > Classpath > fast-classpath-scanner-X.Y.Z.jar*, open the dropdown, double click on *Is not modular*, and check the box at the top, *Defines one or more modules*, then *OK*, then *Apply and Save*.

If you are launching from the commandline, make sure both your project and FastClasspathScanner are on the module path, not the classpath.  

