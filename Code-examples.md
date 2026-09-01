See also the [ClassGraph API overview](https://github.com/classgraph/classgraph/wiki/ClassGraph-API), and the [Recipes](https://github.com/classgraph/classgraph/wiki/Recipes) page for over sixty short worked examples.

### Contents

* [Scanning classfiles](#scanning-classfiles)
* [Finding and reading resource files](#finding-and-reading-resource-files)

## Scanning classfiles

### Configuring and starting the scan

After instantiating a `ClassGraph` instance, you configure the instance for scanning.

**Nothing is scanned unless it is enabled**, so the first configuration step is always to say *where* to scan: `.enableClasspath()` for the classpath of every classloader that can be found, and `.enableNonSystemModules()` for the modules of the visible module layers. (See [Saying what to scan](https://github.com/classgraph/classgraph/wiki/ClassGraph-Constructor-API#saying-what-to-scan) for the varargs forms, which scan exactly the classloaders, classpath entries or module layers you name, and nothing from the environment.)

Two further main configuration steps are to call `.enableClassInfo()` if you want to scan classfiles (without this, you will only get `Resource` results), and to call `.acceptPackages(String... packageName)` to accept the packages you want to scan (without accepting packages, all packages within the enabled sources are scanned). You can also call `.verbose()` to log to stderr for debugging purposes.

**All configuration is explicit**: no configuration method turns on another one, so every option you rely on has to be named. Reading the methods, fields or annotations of a class means calling `.enableMethodInfo()`, `.enableFieldInfo()` or `.enableAnnotationInfo()` *as well as* `.enableClassInfo()`, and an option that is only read by another option (such as `.ignoreMethodVisibility()`, which is read by `.enableMethodInfo()`) is refused by `.scan()` with an `IllegalArgumentException` if the option that reads it was not enabled too.

You then call `.scan()` to start the scan. This returns a [`ScanResult`](https://github.com/classgraph/classgraph/wiki/ScanResult-API#scanresult) instance, which you can query for classes of interest, producing a [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfolist) of [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfo) objects.

[The `ScanResult` should be assigned in a try-with-resources block](https://github.com/classgraph/classgraph/wiki/ScanResult-API#scanresult-lifecycle), or manually closed when it is no longer needed.

```java
try (ScanResult scanResult =                // Assign scanResult in try-with-resources
        new ClassGraph()                    // Create a new ClassGraph instance
            .verbose()                      // If you want to enable logging to stderr
            .enableNonSystemModules()       // Scan the modules of the visible module layers
            .enableClasspath()              // Scan the classpath of every classloader found
            .enableClassInfo()              // Read the classfiles (omit to scan resources only)
            .acceptPackages("com.xyz")      // Scan com.xyz and subpackages
            .scan()) {                      // Perform the scan and return a ScanResult
    // Use the ScanResult within the try block, e.g.
    ClassInfo widgetClassInfo = scanResult.getClassInfo("com.xyz.Widget");
    // ...
}
```

### Find classes annotated with `com.xyz.Route`

From a [`ScanResult`](https://github.com/classgraph/classgraph/wiki/ScanResult-API#scanresult), you can query for classes annotated with a given annotation, producing a [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfolist), consisting of [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfo) objects for the annotated classes. Notably this is accomplished by reading the class bytecode directly, *without the classloader loading or initializing the class*. The annotations on these classes can then be obtained as an [`AnnotationInfoList`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationinfolist):

```java
try (ScanResult scanResult = new ClassGraph().enableNonSystemModules().enableClasspath()
            .enableClassInfo().enableAnnotationInfo().acceptPackages("com.xyz").scan()) {
    ClassInfoList routeClassInfoList = scanResult.getClassesWithAnnotation("com.xyz.Route");
    for (ClassInfo routeClassInfo : routeClassInfoList) {
        // Get the Route annotation on the class
        AnnotationInfo annotationInfo = routeClassInfo.getAllAnnotationInfo("com.xyz.Route");
        AnnotationParameterValueList paramVals = annotationInfo.getParameterValues();

        // The Route annotation has a parameter named "path"
        String routePath = (String) paramVals.getValue("path");

        // ...
    }
}
```

### Find the names of classes that implement interface `com.xyz.Widget`

For convenience, you can get a list of class names from a [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfolist) by calling the `.getNames()` method:

```java
try (ScanResult scanResult = new ClassGraph().enableNonSystemModules().enableClasspath()
            .enableClassInfo().acceptPackages("com.xyz").scan()) {
    ClassInfoList widgetClasses = scanResult.getAllClassesImplementing("com.xyz.Widget");
    List<String> widgetClassNames = widgetClasses.getNames();
    // ...
}
```

### Find methods, fields, and annotations for class `com.xyz.Form`

From a [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfo) object, you can fetch a [`MethodInfoList`](https://github.com/classgraph/classgraph/wiki/MethodInfo-API#methodinfolist) of [`MethodInfo`](https://github.com/classgraph/classgraph/wiki/MethodInfo-API#methodinfo) objects, a [`FieldInfoList`](https://github.com/classgraph/classgraph/wiki/FieldInfo-API#fieldinfolist) of [`FieldInfo`](https://github.com/classgraph/classgraph/wiki/FieldInfo-API#fieldinfo) objects, and/or an [`AnnotationInfoList`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationinfolist) of [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationinfo) objects, which respectively provide information about the methods, fields and annotations of the class. Again this is accomplished *without loading or initializing the class*.

```java
try (ScanResult scanResult = new ClassGraph().enableNonSystemModules().enableClasspath()
            .enableClassInfo().enableMethodInfo().enableFieldInfo().enableAnnotationInfo()
            .acceptPackages("com.xyz").scan()) {
    ClassInfo form = scanResult.getClassInfo("com.xyz.Form");
    if (form != null) {
        MethodInfoList formMethods = form.getMethodInfo();
        for (MethodInfo mi : formMethods) {
            String methodName = mi.getName();
            for (MethodParameterInfo mpi : mi.getParameterInfo()) {
                String parameterName = mpi.getName();
                TypeSignature parameterType = mpi.getTypeSignatureOrTypeDescriptor();
                // ...
            }
        }
        FieldInfoList formFields = form.getFieldInfo();
        for (FieldInfo fi : formFields) {
            String fieldName = fi.getName();
            TypeSignature fieldType = fi.getTypeSignatureOrTypeDescriptor();
            // ...
        }
        AnnotationInfoList formAnnotations = form.getAllAnnotationInfo();
        for (AnnotationInfo ai : formAnnotations) {
            String annotationName = ai.getName();
            List<AnnotationParameterValue> annotationParamVals =
                    ai.getParameterValues();
            // ...
        }
    }
}
```

### Find subclasses of `com.xyz.Box` with annotation `com.xyz.Checked`

This is a compound query that requires a Boolean "**and**" operator. There is more than one way to accomplish this:

#### (1) Using `ClassInfoList#intersect(ClassInfoList...)`:

[`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfolist) provides intersection ("**and**"), union ("**or**"), and set difference / exclusion ("**and-not**") operators:

```java
try (ScanResult scanResult = new ClassGraph().enableNonSystemModules().enableClasspath()
            .enableClassInfo().enableAnnotationInfo().acceptPackages("com.xyz").scan()) {
    ClassInfoList boxes = scanResult.getAllSubclasses("com.xyz.Box");
    ClassInfoList checked = scanResult.getClassesWithAnnotation("com.xyz.Checked");
    ClassInfoList checkedBoxes = boxes.intersect(checked);
    // ...
}
```

#### (2) Using `ClassInfoList#filter(Predicate<ClassInfo>)`:

Equivalently, you could also apply a filter predicate to a [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfolist) to produce a new [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfolist) containing a selected subset of elements:

```java
try (ScanResult scanResult = new ClassGraph().enableNonSystemModules().enableClasspath()
            .enableClassInfo().enableAnnotationInfo().acceptPackages("com.xyz").scan()) {
    ClassInfoList checkedBoxes = scanResult.getAllSubclasses("com.xyz.Box")
            .filter(classInfo -> classInfo.hasAnnotation("com.xyz.Checked"));
    // ...
}
```

### Filtering classes using compound criteria

Filter criteria can be arbitrarily complex, for example:

```java
try (ScanResult scanResult = new ClassGraph().enableNonSystemModules().enableClasspath()
            .enableClassInfo().enableMethodInfo().enableAnnotationInfo()
            .acceptPackages("com.xyz").scan()) {
    ClassInfoList filtered = scanResult.getAllClasses()
            .filter(classInfo ->
                (classInfo.isInterface() || classInfo.isAbstract())
                    && classInfo.hasAnnotation("com.xyz.Widget")
                    && classInfo.hasMethod("open"));
    // ...
}
```

Note that some of the `ClassInfo` predicate methods do not take a parameter, so they can also be used directly as method references in place of a lambda, e.g.:

```java
ClassInfoList interfaces = classInfoList.filter(ClassInfo::isInterface);
```

### Find the *direct* subclasses of `com.xyz.Box`

Every relationship query comes in an `All` form, which returns the whole transitive closure of the relationship, and a `Direct` form, which returns only what is one step away. For example, to get just the direct subclasses of `com.xyz.Box`, and not the subclasses of those subclasses:

```java
try (ScanResult scanResult = new ClassGraph().enableNonSystemModules().enableClasspath()
            .enableClassInfo().acceptPackages("com.xyz").scan()) {
    ClassInfoList directBoxes = scanResult.getDirectSubclasses("com.xyz.Box");
    // ...
}
```

### Find all meta-annotations

A meta-annotation annotates an annotation. For the `ClassInfo` of an annotation class, `ci`, the classes it annotates can be found by calling `ci.getClassesWithAnnotation()`, returning a `ClassInfoList`. That list can be filtered for only annotation classes by then calling `.getAnnotations()`, returning the list of classes annotated by `ci` that are themselves annotations. Checking if that list is empty tests whether or not `ci` is a meta-annotation:

```java
try (ScanResult scanResult = new ClassGraph().enableNonSystemModules().enableClasspath()
            .enableClassInfo().enableAnnotationInfo().acceptPackages("com.xyz").scan()) {
    ClassInfoList metaAnnotations = scanResult.getAllAnnotations()
            .filter(ci -> !ci.getClassesWithAnnotation().getAnnotations().isEmpty());
    // ...
}
```

### Reading type annotations

Annotations (optionally with parameters) can be added to types in Java. The following example prints `100`, which is read from the type argument annotation `@Size(100)` on the field `List<@Size(100) String> values`:

```java
public class TypeAnnotation {
    @Retention(RetentionPolicy.RUNTIME)
    @Target(ElementType.TYPE_USE)
    public @interface Size {
        int value();
    }

    public class Test {
        List<@Size(100) String> values;
    }

    public static void main(String[] args) {
        try (ScanResult scanResult = new ClassGraph().enableNonSystemModules().enableClasspath()
                .acceptPackages(TypeAnnotation.class.getPackage().getName())
                .enableClassInfo().enableFieldInfo().ignoreFieldVisibility()
                .enableAnnotationInfo()
                .scan()) {
            ClassInfo ci = scanResult.getClassInfo(Test.class.getName());
            FieldInfo fi = ci.getFieldInfo().get(0);
            ClassRefTypeSignature ts = (ClassRefTypeSignature) fi.getTypeSignature();
            List<TypeArgument> taList = ts.getTypeArguments();
            TypeArgument ta = taList.get(0);
            ReferenceTypeSignature taSig = ta.getTypeSignature();
            AnnotationInfoList aiList = taSig.getTypeAnnotationInfo();
            AnnotationInfo ai = aiList.get(0);
            AnnotationParameterValueList apVals = ai.getParameterValues();
            AnnotationParameterValue apVal = apVals.get(0);
            int size = (int) apVal.getValue();
            System.out.println(size);
        }
    }
}
```

### Scanning specific URLs

To scan specific URLs, and nothing from the surrounding application, enable just those sources: either `.enableClassLoaders(new URLClassLoader(urls))`, or simply `.enableClasspathEntries(urls)`. Since neither `.enableClasspath()` nor any module source is called here, nothing detected in the environment is scanned:

```java
public void scan(URL[] urls) {
    try (ScanResult scanResult = new ClassGraph().enableClassInfo().acceptPackages("com.xyz")
                .enableClassLoaders(new URLClassLoader(urls))
                .scan()) {
        // ...
    }
}
```

or

```java
public void scan(String pathToScan) {
    try (ScanResult scanResult = new ClassGraph().enableClassInfo().acceptPackages("com.xyz")
                .enableClasspathEntries(pathToScan)
                .scan()) {
        // ...
    }
}
```

Add `.enableClasspath()` or `.enableNonSystemModules()` alongside either of these to scan the environment's own sources as well as the ones you named.


## Finding and reading resource files

Resources (files) in the classpath or module path can be obtained as a [`ResourceList`](https://github.com/classgraph/classgraph/wiki/Resource-API#resourcelist) of [`Resource`](https://github.com/classgraph/classgraph/wiki/Resource-API#resource) objects. The content of any [`Resource`](https://github.com/classgraph/classgraph/wiki/Resource-API#resource) can be opened or read as an `InputStream`, `ByteBuffer`, or `byte[]` array.

Note that [you should close `Resource` objects after reading from them](https://github.com/classgraph/classgraph/wiki/Resource-API#resource-usage-pattern).

### Read the content of all XML resource files in `META-INF/config`

This is a different type of query that finds resources with a matching file path, rather than classes based on class properties.

If you only need to scan resources and not classes, `.enableClassInfo()` should not be called, for speed. Also, if you don't need to scan classes, you should specify the accept by calling `.acceptPaths()` and using path separators (`/`), rather than by calling `.acceptPackages()` and using package separators (`.`). Path and package accepts work the same way internally, you can just choose one way or the other of specifying the accept/reject; neither of them enables class scanning.

```java
// The enclosing method must declare "throws IOException", since forEachByteArray
// propagates any IOException thrown while reading a resource. Call
// forEachByteArrayIgnoringIOException instead to silently skip unreadable resources.
Map<String, String> pathToFileContent = new HashMap<>();
try (ScanResult scanResult = new ClassGraph().enableNonSystemModules().enableClasspath()
        .acceptPaths("META-INF/config").scan()) {
    scanResult.getResourcesWithExtension("xml")
            .forEachByteArray((Resource res, byte[] fileContent) -> {
                pathToFileContent.put(
                        res.getPath(), new String(fileContent, StandardCharsets.UTF_8));
            });
}
```

There are several methods in [`ScanResult`](https://github.com/classgraph/classgraph/wiki/ScanResult-API#scanresult) for getting resources matching given criteria:
  * `.getAllResources()`
  * `.getResourcesWithPath(String resourcePath)`
  * `.getResourcesWithLeafName(String leafName)`
  * `.getResourcesWithExtension(String extension)`
  * `.getResourcesMatchingPattern(Pattern pattern)`
  * `.getResourcesMatchingWildcard(String wildcardString)`

### Find all duplicate class definitions in the classpath or module path

It can be useful to know when the same class is defined multiple times in the classpath or module path.

In the `ScanResult`, ClassGraph only returns one `ClassInfo` object for any given fully-qualified class name, which corresponds to the first instance of the class encountered in the classpath or module path (any later definitions of the same class are ignored, in order to emulate the "masking" or "shadowing" semantics of the JRE). However, `ScanResult#getAllResources()` returns a `ResourceList` that includes `Resource` objects for both non-classfiles and classfiles (since a classfile is technically a resource).

Calling `ResourceList#classFilesOnly()` returns another `ResourceList` consisting of only the `Resource` elements whose path ends in `".class"`.

Calling `ResourceList#findDuplicatePaths()` returns a `List<Entry<String, ResourceList>>` where the entry key is the path, and the entry value is a `ResourceList` consisting of two or more `Resource` objects for the duplicated resources.

Therefore, you can print the classpath / module path URLs for all duplicated classfiles as follows:

```java
for (Entry<String, ResourceList> dup :
        new ClassGraph().enableNonSystemModules().enableClasspath().scan()
            .getAllResources()
            .classFilesOnly()                        // Remove this for all resource types
            .findDuplicatePaths()) {
    System.out.println(dup.getKey());                // Classfile path
    for (Resource res : dup.getValue()) {
        System.out.println(" -> " + res.getURI());   // Print Resource URI
    }
}
```
