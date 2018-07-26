There are several different ways to perform build-time scanning. Build-time scanning can be used to achieve faster startup times at runtime, or to support Android, which does not use the standard Java bytecode format (and does not actually even have a runtime classpath).

## Serializing ScanResult to JSON

You can scan at build time, then serialize the `ScanResult` to your resource directory, and read the result back in at runtime without running a full scan. This is useful for Android builds, since the Android runtime does not have a notion of a classpath, and the Dalvik bytecode format is not supported under FastClasspathScanner (the Dalvik bytecode format is very different from the Java classfile format.) You can also use the serialized JSON as a debugging method, to see details for all the classes that were found during scanning.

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

### Maven configuration of build-time scanning

For serialization at build time and deserialization at runtime to be useful and accurate, the classpath at buildtime should be the same as the classpath expected at runtime. Also, the mapping between classes and ClassLoaders is not preserved by serialization to JSON, so if you try to load classes based on a serialized/deserialized `ScanResult`, your mileage may vary (the default context ClassLoader will be used to load classes after deserialization).

To run a scan at build time using Maven, put the following in your `pom.xml` file:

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
                    <commandlineArgs>
                        ${project.build.outputDirectory}
                    </commandlineArgs>
                    <addResourcesToClasspath>true</addResourcesToClasspath>
                </configuration>
            </plugin>
        </plugins>
    </build>
    <dependencies>
        <dependency>
            <groupId>io.github.lukehutch</groupId>
            <artifactId>fast-classpath-scanner</artifactId>
            <version>LATEST</version>
        </dependency>
    </dependencies>
</project>
```

Then create a build-time scanning class like the following:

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
                new FastClasspathScanner()
                    .whitelistPackages(SCAN_ROOT)
                    .enableAllInfo()
                    .scan()
                    .toJSON(INDENT_JSON ? 2 : 0);
            writer.print(json);
        }
    }
}
```

As an alternative to the `exec-maven-plugin`, as shown above, you could use the `gmaven-plugin` to put the build-time classpath scanning code directly into your `pom.xml` file as a Groovy script, as shown in [this example](https://stackoverflow.com/questions/19813097/is-it-possible-to-use-reflections-maven-to-scan-for-classes-inside-jars-in-web-i/20772596#20772596) for build-time scanning with Reflections.

### Even faster runtime loading of build-time ScanResults

Serialization and deserialization is generally faster than classpath scanning, though deserialization is 25% slower than serialization because the FastClasspathScanner deserializer looks up all generic type parameters to properly reconstruct the object graph. However, if startup performance is an issue at runtime, and if all you need is a list of classes matching a certain criterion (e.g. the names of classes annotated with a given annotation), then you should probably just save the list of names of matching classes at build time, rather than serializing the whole ScanResult to disk. For example, call a ScanResult summarization class like the following, using the same `exec-maven-plugin` Maven rule as shown above:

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
                new FastClasspathScanner()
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
