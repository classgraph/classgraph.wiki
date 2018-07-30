There are several different ways to perform build-time scanning. Build-time scanning can be used to achieve faster startup times at runtime, or to support Android, which does not use the standard Java bytecode format (and does not actually even have a runtime classpath).

## Option 1: Serializing ScanResult to JSON

You can scan at build time, then serialize the `ScanResult` to your resource directory, and read the result back in at runtime without running a full scan. This is useful for Android builds, since the Android runtime does not have a notion of a classpath, and the Dalvik bytecode format is not supported under ClassGraph. (You can also use the serialized JSON as a debugging method, to see details for all the classes that were found during scanning.)

```java
// AT BUILD TIME:

// To serialize a ScanResult:
String jsonStr = scanResult.toJSON();
// or, to prettyprint/indent the JSON, e.g. using indentWidth = 2
String jsonStr = scanResult.toJSON(indentWidth);

// AT RUNTIME:

// To deserialize a ScanResult:
ScanResult scanResult = ScanResult.fromJSON(jsonStr);
```

Create a build-time scanning class like the following:

```java
public class BuildTimeScan {
    private static final String SCAN_ROOT = "com.xyz";
    private static final boolean INDENT_JSON = true;
    private static final String OUTPUT_FILENAME = "scanresult.json";

    public static void main(String[] args) throws Exception {
        if (args.length != 1) {
            throw new RuntimeException("Please specify output directory");
        }
        String dir = args[0];
        File jsonFile = new File(dir, OUTPUT_FILENAME);
        try (PrintWriter writer = new PrintWriter(jsonFile)) {
            String json =
                new ClassGraph()
                    .whitelistPackages(SCAN_ROOT)
                    .enableAllInfo()
                    .scan()
                    .toJSON(INDENT_JSON ? 2 : 0);
            writer.print(json);
        }
    }
}
```

Then see the Maven configuration below for how to run this class at build-time.

### Option 2: (The lightweight option) -- save only matching classnames

Serialization and deserialization is generally faster than classpath scanning. However, if all you need is a list of classes matching certain criteria (e.g. the names of classes annotated with a given annotation), then there's no point in serializing the whole `ScanResult` -- you should probably just save the list of names of matching classes instead. For example:

```java
public class BuildTimeScan {
    private static final String SCAN_ROOT = "com.xyz";
    private static final String OUTPUT_FILENAME = "annotated-classes.txt";
    
    public static void main(String[] args) throws Exception {
        if (args.length != 1) {
            throw new RuntimeException("Please specify output directory");
        }
        String dir = args[0];
        File jsonFile = new File(dir, OUTPUT_FILENAME);
        try (PrintWriter writer = new PrintWriter(jsonFile)) {
            for (String className :
                new ClassGraph()
                    .whitelistPackages(SCAN_ROOT)
                    .enableClassInfo()
                    .enableAnnotationInfo()
                    .ignoreClassVisibility()
                    .scan()
                    .getClassesWithAnnotation("com.xyz.MyAnnotation")
                    .getNames()) {
                writer.println(className);
            }
        }
    }
}
```

### Maven configuration of build-time scanning

Once you have a build-time scanning class, put the following in your `pom.xml` file to actually run the scanner at build-time:

```xml
<project>
  <build>
    <plugins>
      <plugin>
        <groupId>org.codehaus.mojo</groupId>
        <artifactId>exec-maven-plugin</artifactId>
        <version>1.6.0</version>
        <executions>
          <execution>
            <phase>process-classes</phase>
            <goals>
              <goal>java</goal>
            </goals>
          </execution>
        </executions>
        <configuration>
          <!-- The main class of your build-time scanning code -->
          <mainClass>com.xyz.BuildTimeScan</mainClass>
          <!-- Pass the build output directory as a commandline param -->
          <commandlineArgs>${project.build.outputDirectory}</commandlineArgs>
          <!-- Make resources visible to build-time scanner -->
          <addResourcesToClasspath>true</addResourcesToClasspath>
          <!-- Avoid IllegalThreadStateException if you use 
               ForkJoinPool.commonPool() -- see:
                   https://stackoverflow.com/a/25166013/3950982
                   https://github.com/classgraph/classgraph/issues/221
          -->
          <cleanupDaemonThreads>false</cleanupDaemonThreads>
        </configuration>
      </plugin>
    </plugins>
  </build>
  <dependencies>
    <dependency>
      <groupId>io.github.classgraph</groupId>
      <artifactId>classgraph</artifactId>
      <version>LATEST</version>
    </dependency>
  </dependencies>
</project>
```
As an alternative to the `exec-maven-plugin`, as shown above, you could use the `gmaven-plugin` to put the build-time classpath scanning code directly into your `pom.xml` file as a Groovy script, as shown in [this example](https://stackoverflow.com/questions/19813097/is-it-possible-to-use-reflections-maven-to-scan-for-classes-inside-jars-in-web-i/20772596#20772596) for build-time scanning with Reflections.

**Notes:**

1. For serialization at build time and deserialization at runtime to be useful and accurate, the classpath at buildtime should be the same as the classpath expected at runtime.
2. The mapping between classes and ClassLoaders is not preserved by serialization to JSON, so if you try to load classes based on a serialized/deserialized `ScanResult`, your mileage may vary (after deserialization, ClassGraph will try to create a single unified `URLClassLoader` that will try to load classes from the original jar and directory paths that the classes were found in, and failing that working, the context ClassLoader will be called to try to load classes).



