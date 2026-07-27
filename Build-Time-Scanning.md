There are several different ways to perform build-time scanning. Build-time scanning can be used to achieve faster startup times at runtime, or to support Android, which does not use the standard Java bytecode format (and does not actually even have a runtime classpath), or GraalVM, which does not work like a traditional JVM platform at runtime.

### Contents

* [Build-time scanning in Maven](#build-time-scanning-in-maven)
  * [Option 0: Run the scan from within a unit test](#option-0-run-the-scan-from-within-a-unit-test)
  * [Option 1: Saving names of classes of interest](#option-1-saving-names-of-classes-of-interest)
  * [Maven configuration for build-time scanning](#maven-configuration-for-build-time-scanning)
  * [Option 2: Serializing ScanResult to JSON](#option-2-serializing-scanresult-to-json)
  * [Including scanning code directly in `pom.xml`](#including-scanning-code-directly-in-pomxml)
* [Build-time scanning in Gradle for Android](#build-time-scanning-in-gradle-for-android)
  * [Gradle code](#gradle-code)
  * [Android code](#android-code)
* [Build-time scanning for GraalVM](#build-time-scanning-for-graalvm)
  * [Why scanning must be done at build time](#why-scanning-must-be-done-at-build-time)
  * [Why a build-time scan finds nothing by default](#why-a-build-time-scan-finds-nothing-by-default)
  * [The fix: `overrideClasspath`](#the-fix-overrideclasspath)
  * [Scanning at image runtime](#scanning-at-image-runtime)
  * [Summary of what works under `native-image`](#summary-of-what-works-under-native-image)

## Build-time scanning in Maven

### Option 0: Run the scan from within a unit test

The simplest way to run a build-time scan is to simply run the scan in a unit test. Typically unit tests are run only at build-time, and the test classes are never placed into the final target.

However, there are a couple of caveats:

1. Unit tests can be disabled during build, which would mean it may be possible to build the target without running the scan.
2. It is possible that any metadata file (containing scan metadata) that you write to the target directory from the unit test may not be incorporated into the final build, depending on the relative order of running tests vs. enumerating and assembling the final build target.

### Option 1: Saving names of classes of interest

At build time, you can scan the classpath, then save the names of classes that match some criterion (or the names of other objects of interest -- methods, fields etc.). For example, you can find classes annotated with a specific annotation, and write their names out to a resource file that is stored in the built jarfile. You can then load this list at runtime without having to perform another scan, and the resulting behavior should be the same as a runtime scan as long as the classpath doesn't change between build time and runtime.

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
        try (ScanResult scanResult = new ClassGraph()
                    .acceptPackages(SCAN_ROOT)
                    .enableAllInfo()
                    .scan()) {
            try (PrintWriter writer = new PrintWriter(jsonFile)) {
                for (String className :
                        scanResult.getClassesWithAnnotation("com.xyz.MyAnnotation")
                                .getNames()) {
                    writer.println(className);
                }
            }
        }
    }
}
```

This code is then run from Maven (or Gradle), as shown below.

### Maven configuration for build-time scanning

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

You could also try `gmavenplus-plugin`:

```xml
<project>
  <build>
    <plugins>
      <plugin>
        <groupId>org.codehaus.gmavenplus</groupId>
        <artifactId>gmavenplus-plugin</artifactId>
        <version>1.8.0</version>
        <executions>
          <execution>
            <phase>generate-resources</phase>
            <goals>
              <goal>execute</goal>
            </goals>
            <configuration>
              <scripts>
                <script><![CDATA[com.xyz.BuildTimeScan.main()]]>
                </script>
              </scripts>
            </configuration>
          </execution>
        </executions>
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

### Option 2: Serializing ScanResult to JSON

You can scan at build time, then serialize the `ScanResult` to your resource directory, and read the result back in at runtime without running a full scan.

Serializing the entire `ScanResult` (as opposed to just the names of classes matching certain criteria) is useful when you need to preserve multiple different types of metadata from the scan.

The serialized JSON is also useful for debugging, since it contains all information obtained by the scan.

(Note that the generated JSON file is much larger than just a custom generated list of matching classes/fields/methods.)

```java
// AT BUILD TIME:

// To serialize a ScanResult:
String jsonStr = scanResult.toJSON();
// or, to prettyprint/indent the JSON
String jsonStrIndented = scanResult.toJSON(/* indentWidth = */ 2);

// AT RUNTIME:

// To deserialize a ScanResult:
try (ScanResult scanResult = ScanResult.fromJSON(jsonStr)) {
    // ...
}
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
        try (ScanResult scanResult = new ClassGraph()
                    .acceptPackages(SCAN_ROOT)
                    .enableAllInfo()
                    .scan()) {
            String scanResultJson = scanResult.toJSON(INDENT_JSON ? 2 : 0);
            try (PrintWriter writer = new PrintWriter(jsonFile)) {
                writer.print(scanResultJson);
            }
        }
    }
}
```

See [Maven configuration of build-time scanning](#maven-configuration-for-build-time-scanning) above for how to run this class at build-time.

#### Notes:

1. For serialization at build time and deserialization at runtime to be useful and accurate, the classpath at buildtime should be the same as the classpath expected at runtime.
2. The mapping between classes and ClassLoaders is not preserved by serialization to JSON, so if you try to load classes based on a serialized/deserialized `ScanResult`, your mileage may vary (after deserialization, ClassGraph will try to create a single unified `URLClassLoader` that will try to load classes from the original jar and directory paths that the classes were found in, and failing that working, the context ClassLoader will be called to try to load classes).

### Including scanning code directly in `pom.xml`

As an alternative to the `exec-maven-plugin`, as shown above, you could use the `gmaven-plugin` to put the build-time classpath scanning code directly into your `pom.xml` file as a Groovy script, as shown in [this example](https://stackoverflow.com/questions/19813097/is-it-possible-to-use-reflections-maven-to-scan-for-classes-inside-jars-in-web-i/20772596#20772596) for build-time scanning with Reflections.

## Build-time scanning in Gradle for Android

Build-time scanning can be performed for Android projects using the following Gradle code. You will need to customize the lines following the comments in square brackets.

### Gradle code

```groovy
buildscript {
    repositories {
        jcenter()
    }
    dependencies {
        // [Put latest ClassGraph version number here]
        classpath 'io.github.classgraph:classgraph:4.2.12'
    }
}

afterEvaluate { project ->
    // Get some task references
    def compileTask = project.tasks.compileDebugJavaWithJavac
    def mergeTask = project.tasks.mergeDebugResources

    compileTask.doLast {
        // [Set your parameters here]
        def packageToScan = "com.example.myapplication"
        def annotationName = "com.example.myapplication.annotations.MyAnnotation"
        def scanResultFilename = "scan_result.txt"

        // Create a temporary raw resource directory for saving the scan result to
        def scanResultDir = compileTask.temporaryDir.toString() +
                File.separator + "res" + File.separator + "raw" + File.separator
        new File(scanResultDir).mkdirs()
        def scanResultPath = scanResultDir + scanResultFilename

        // Get location where .class files were compiled to
        def classPackageRoot = compileTask.destinationDir

        println "Scanning " + classPackageRoot
        new io.github.classgraph.ClassGraph()
                // [Configure your ClassGraph instance here]
                .overrideClasspath(classPackageRoot)
                .acceptPackages(packageToScan)
                .enableAllInfo()
                 // .verbose()
                .scan()
                .withCloseable { scanResult ->
            // [Get the scan results you're interested in here]
            def resultList = scanResult.getClassesWithAnnotation(annotationName)
            // Write the results to the output file
            def outputFile = new File(scanResultPath)
            outputFile.withWriter { writer ->
                resultList.each { ci ->
                    // Write name of annotated class to output file
                    writer.println ci.getName()
                }
            }
            println "Wrote scan result to " + outputFile
                    + " ; size = " + outputFile.length()
        }

        // Run AAPT2 to convert the raw resource file into a .flat file
        def aapt2Path = android.getSdkDirectory().toPath().resolve("build-tools")
                .resolve(android.buildToolsVersion).resolve("aapt2")
        def flatFileOutputPrefix = mergeTask.outputDir.get().toString() + "/"
        def cmd = [aapt2Path, "compile", "-o", flatFileOutputPrefix, scanResultPath]
        println "Executing: " + cmd.join(" ")
        def exec = cmd.execute()
        exec.in.eachLine {line -> println line}
        exec.err.eachLine {line -> System.err.println "ERROR: " + line}
        exec.waitFor()
        println "Wrote compiled resource as a .flat file to " + flatFileOutputPrefix
    }
}
```

In case the names of properties of one of the build tasks changes, the following code snippet was useful in finding out the properties supported by the two Gradle tasks `compileDebugJavaWithJavac` and `mergeDebugResources` (substitute a task name for `TASK_NAME`, or leave out `.TASK_NAME` altogether to list all the available tasks as properties of `project.tasks`):

```groovy
println project.tasks.TASK_NAME.properties.entrySet()*.toString()
        .sort().toString().replaceAll(", ","\n")
```

### Android code

The scan results (consisting of a list of names of classes that have the annotation `@com.example.myapplication.annotations.MyAnnotation`, in this example) can be read in an Android app as follows:

```java
String scanResultFilename = "scan_result";  // Drop the filename extension, if any

List<String> annotatedClassNames = new ArrayList<>();
try (BufferedReader reader = new BufferedReader(new InputStreamReader(
        getResources().openRawResource(
            getResources().getIdentifier(
                    scanResultFilename, "raw", getPackageName()))))) {
    for (String line; (line = reader.readLine()) != null; ) {
        annotatedClassNames.add(line);
    }
} catch (Exception e) {
    // ...
}
```

## Build-time scanning for GraalVM

Andrea Di Cesare put together [this project](https://github.com/SoftInstigate/classgraph-on-graalvm) demonstrating how to use ClassGraph for build-time scanning with GraalVM.

ClassGraph works under GraalVM `native-image`, but **only if the scan is run at image build time, and only if you tell ClassGraph what the classpath is** by calling `ClassGraph#overrideClasspath`. If you do not override the classpath, the scan silently returns zero classes. The rest of this section explains why, and what to do about it.

(All of the behavior described below was verified with Oracle GraalVM 21.0.12, `native-image` 21.0.12.)

### Why scanning must be done at build time

A native image does not contain classfiles, and does not have a classpath -- inside a running native image, `System.getProperty("java.class.path")` is the empty string, and `ClassLoader#getResources("")` returns nothing. There is therefore nothing for ClassGraph to enumerate. `native-image` also cannot load classes that were not compiled into the image.

Consequently the standard pattern is to run the scan at **image build time**, using `--initialize-at-build-time`, and to store the results (a class list, a map, a serialized `ScanResult`, etc.) in a static field. GraalVM snapshots the contents of that static field into the image heap, so the result is available at image runtime with no scan and no startup cost:

```
--initialize-at-build-time=com.xyz.MyRegistry,io.github.classgraph,nonapi.io.github.classgraph
```

### Why a build-time scan finds nothing by default

When `native-image` runs your static initializer at build time, it runs it inside the **image builder's own HotSpot JVM** (`System.getProperty("java.vm.name")` returns `Java HotSpot(TM) 64-Bit Server VM`, not `Substrate VM`). In that JVM:

* `System.getProperty("java.class.path")` is **empty** -- the image builder does not put the application classpath there. (`jdk.module.path` contains only the builder's own jars.)
* Your classes are loaded by `com.oracle.svm.hosted.NativeImageClassLoader`, an internal GraalVM classloader. It is not a `URLClassLoader`, it exposes no public accessor for its classpath, and its internal `ucp` field is not reflectively accessible (it lives in module `org.graalvm.nativeimage.builder`, which does not `opens com.oracle.svm.hosted`).

Both of ClassGraph's normal [classpath specification mechanisms](https://github.com/classgraph/classgraph/wiki/Classpath-Specification-Mechanisms) therefore come up empty, so `scanResult.getClasspathURIs()` returns `[]` and every query returns nothing. This is not an error, so nothing is logged unless you call `ClassGraph#verbose()` -- the scan simply succeeds with an empty result.

This is the cause of the empty map reported in [issue #867](https://github.com/classgraph/classgraph/issues/867).

### The fix: `overrideClasspath`

Pass the application classpath into the image builder as a system property, and hand it to ClassGraph with `ClassGraph#overrideClasspath`:

```java
public class MyRegistry {
    public static final Map<String, Class<?>> NAME_CLASS_MAP = new HashMap<>();

    static {
        // Set by the build (see below); falls back to the normal classpath when
        // running on a plain JVM, e.g. in unit tests
        String classpath = System.getProperty("com.xyz.scanClasspath");

        ClassGraph classGraph = new ClassGraph()
                .disableModuleScanning()
                .acceptPackages("com.xyz")
                .enableAnnotationInfo()
                .enableMethodInfo()
                .initializeLoadedClasses();
        if (classpath != null) {
            classGraph.overrideClasspath(classpath);
        }

        try (ScanResult scanResult = classGraph.scan()) {
            for (ClassInfo classInfo : scanResult.getSubclasses(MyBase.class)) {
                NAME_CLASS_MAP.put(classInfo.getSimpleName(), classInfo.loadClass());
            }
        }
    }
}
```

The property is passed to the **builder** JVM, using `native-image`'s `-J` prefix (a plain `-D` would set the property in the generated image at runtime, which is too late):

```
native-image -cp <app-classpath> \
    -J-Dcom.xyz.scanClasspath=<app-classpath> \
    --initialize-at-build-time=com.xyz.MyRegistry,io.github.classgraph,nonapi.io.github.classgraph \
    -o myapp com.xyz.Main
```

The `native-image` command line above was verified directly. The two build-tool configurations below wire up the same two arguments; adapt them to your project (the only requirement is that the value of `com.xyz.scanClasspath` is the same classpath that is passed to `-cp`).

In Gradle, with the `org.graalvm.buildtools.native` plugin:

```groovy
graalvmNative {
    binaries {
        main {
            buildArgs.add("-J-Dcom.xyz.scanClasspath=" +
                    sourceSets.main.runtimeClasspath.asPath)
            buildArgs.add("--initialize-at-build-time=com.xyz.MyRegistry," +
                    "io.github.classgraph,nonapi.io.github.classgraph")
        }
    }
}
```

In Maven, first have `maven-dependency-plugin` write the runtime classpath into a property, then reference that property from `native-maven-plugin`:

```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-dependency-plugin</artifactId>
  <executions>
    <execution>
      <id>build-classpath</id>
      <phase>process-classes</phase>
      <goals><goal>build-classpath</goal></goals>
      <configuration>
        <outputProperty>scan.dependency.classpath</outputProperty>
      </configuration>
    </execution>
  </executions>
</plugin>
<plugin>
  <groupId>org.graalvm.buildtools</groupId>
  <artifactId>native-maven-plugin</artifactId>
  <configuration>
    <buildArgs>
      <buildArg>-J-Dcom.xyz.scanClasspath=${project.build.outputDirectory}${path.separator}${scan.dependency.classpath}</buildArg>
      <buildArg>--initialize-at-build-time=com.xyz.MyRegistry,io.github.classgraph,nonapi.io.github.classgraph</buildArg>
    </buildArgs>
  </configuration>
</plugin>
```

With this in place, the build-time scan finds the classes, `ClassInfo#loadClass()` returns the real `Class` objects, and the populated map is snapshotted into the image heap.

#### Checking that it worked

Because an under-specified classpath produces an empty result rather than an error, it is worth asserting on the classpath during the build. `native-image` prints anything your static initializer writes to `System.out`:

```java
try (ScanResult scanResult = classGraph.scan()) {
    System.out.println("ClassGraph classpath: " + scanResult.getClasspathURIs());
    if (scanResult.getClasspathURIs().isEmpty()) {
        throw new IllegalStateException("ClassGraph found no classpath elements at build time");
    }
    // ...
}
```

Calling `ClassGraph#verbose()` in the static initializer will also dump ClassGraph's full scanning log into the `native-image` build output.

#### An alternative that avoids passing the classpath in

`ClassLoader#getResources("")` *does* return the classpath roots under `NativeImageClassLoader`, so this works without any extra build flags:

```java
classGraph.overrideClasspath(
        Collections.list(MyRegistry.class.getClassLoader().getResources("")).toArray());
```

However, this is less reliable than passing the classpath explicitly: a jarfile only shows up in `getResources("")` if it happens to contain a directory entry for its root, so classes in some jars can be silently missed. Prefer the system property approach; use this one only for quick experiments.

### Scanning at image runtime

If you defer the scan to image runtime (i.e. you do *not* use `--initialize-at-build-time` for your scanning class), then:

* Scanning the image's own contents is **not possible** -- there is no classpath inside the image, and no classfiles.
* Scanning classfiles that exist on disk *next to* the native executable **does** work, if you point ClassGraph at them with `overrideClasspath`. ClassGraph reads classfiles directly, so all of the `ClassInfo` / `MethodInfo` / `FieldInfo` metadata is available.
* However, `ClassInfo#loadClass()` on a class found this way throws `ClassNotFoundException` unless that class was compiled into the image *and* registered for reflection in `reflect-config.json`. A native image cannot load new classes at runtime.

So scanning external classfiles at image runtime is useful for reading metadata, but is not a way to load plugins that were not known at build time.

### Summary of what works under `native-image`

| Scenario | Scan finds classes? | `loadClass()` works? |
| --- | --- | --- |
| Build-time init, no `overrideClasspath` | **No** (0 classpath elements) | n/a |
| Build-time init, with `overrideClasspath` | **Yes** | **Yes** |
| Image runtime, no `overrideClasspath` | **No** (image has no classpath) | n/a |
| Image runtime, `overrideClasspath` to classfiles on disk | **Yes** | Only if the class is in the image and in `reflect-config.json` |

Note that `ClassGraph#disableModuleScanning()` is recommended in all of these cases, since the module graph of the image builder is not the module graph of your application.
