Below are some examples of how to use the ClassGraph API:

* (1) for scanning classfiles; and
* (2) for scanning for resources files with a given filename or path.

## (1) Scanning classfiles

### Find classes annotated with `com.xyz.Route`

From a [`ScanResult`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API#scanresult), you can query for classes of a given type, producing a [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API#classinfolist), consisting of [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API#classinfo) objects:

```java
ScanResult scanResult =
    new ClassGraph()
        .verbose()             // Enable verbose logging
        .enableAllInfo()       // Scan classes, methods, fields, annotations
        .whitelistPackages("com.xyz")    // Scan com.xyz and subpackages
        .scan();

ClassInfoList routes =
        scanResult.getClassesWithAnnotation("com.xyz.Route");
```

### Find the names of classes that implement interface `com.xyz.Widget`

For convenience, you can get a list of class names from a [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API#classinfolist) by calling the `.getNames()` method:

```java
ClassInfoList widgetClasses =
    new ClassGraph()
        .enableAllInfo()
        .whitelistPackages("com.xyz")
        .scan()
        .getClassesImplementing("com.xyz.Widget");

List<String> widgetClassNames = widgetClasses.getNames();
```

### Get `Class<?>` references for subclasses of `com.xyz.Control`

You can get `Class<?>` references from [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API#classinfo) objects by calling the `.loadClass()` method, or from a [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API#classinfolist) by calling the  `.loadClasses()` method:

> 🛑 N.B. You should do all classloading through ClassGraph, using `ClassInfo#loadClass()` or `ClassInfoList#loadClasses()`, and never using `Class.forName(className)`, otherwise you may end up with some classes loaded by the context classloader, and some by another classloader (ClassGraph may need to create its own custom classloader to load classes from some jarfiles). This can cause `ClassCastException` or other problems at weird places in your code.

```java
ClassInfoList controlClasses =
    new ClassGraph()
        .enableAllInfo()
        .whitelistPackages("com.xyz")
        .scan()
        .getSubclasses("com.xyz.Control");

List<Class<?>> controlClassRefs = controlClasses.loadClasses();
```

### Find methods, fields, and annotations for class `com.xyz.Form`

From a [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API#classinfo) object, you can fetch a [`MethodInfoList`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API#methodinfolist) of [`MethodInfo`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API#methodinfo) objects, a [`FieldInfoList`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API#fieldinfolist) of [`FieldInfo`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API#fieldinfo) objects, and/or an [`AnnotationInfoList`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API#annotationinfolist) of [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API#annotationinfo) objects, which respectively provide information about the methods, fields and annotations of the class.

```java
ScanResult scanResult =
    new ClassGraph()
        .enableAllInfo()
        .whitelistPackages("com.xyz")
        .scan();

ClassInfo form = scanResult.getClassInfo("com.xyz.Form");
if (form != null) {
    MethodInfoList formMethods = form.getMethodInfo();
    for (MethonInfo mi : formMethods) {
        String methodName = mi.getName();
        MethodParameterInfo[] mpi = mi.getParameterInfo();
        for (int i = 0; i < mpi.length; i++) {
            String parameterName = mpi[i].getName();
            TypeSignature parameterType = mpi[i].getTypeSignatureOrTypeDescriptor();
            // ...
        }
    } 
    FieldInfoList formFields = form.getFieldInfo();
    for (FieldInfo fi : formFields) {
        String fieldName = fi.getName();
        TypeSignature fieldType = fi.getTypeSignatureOrTypeDescriptor();
        // ...
    }
    AnnotationInfoList formAnnotations = form.getAnnotationInfo();
    for (AnnotationInfo ai : formAnnotations) {
        String annotationName = ai.getName();
        List<AnnotationParameterValue> annotationParamVals = ai.getParameterValues();
        // ...
    }
}
```

### Find subclasses of `com.xyz.Box` with annotation `com.xyz.Checked`

This is compound query that requires a Boolean "**and**" operator. There is more than one way to accomplish this:

#### (1) Using `ClassInfo#intersect(ClassInfo)`:

[`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API#classinfolist) provides union ("**and**"), intersection ("**or**"), and set difference / exclusion ("**and-not**") operators:

```java
ScanResult scanResult =
    new ClassGraph()
        .enableAllInfo()
        .whitelistPackages("com.xyz")
        .scan();

ClassInfoList boxes = scanResult.getSubclasses("com.xyz.Box");
ClassInfoList checked = scanResult.getClassesWithAnnotation("com.xyz.Checked");
ClassInfoList checkedBoxes = boxes.intersect(checked);
```

#### (2) Using `ClassInfo#filter(ClassInfoFilter)`:

Equivalently, you could also apply a filter predicate to a [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API#classinfolist) to produce a new [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API#classinfolist) contanining a selected subset of elements:

```java
ClassInfoList checkedBoxes =
    new ClassGraph()
        .enableAllInfo()
        .whitelistPackages("com.xyz")
        .scan()
        .getSubclasses("com.xyz.Box")
        .filter(classInfo -> classInfo.hasAnnotation("com.xyz.Checked"));
```

### Filtering classes for complex criteria

Filter criteria can be arbitrarily complex, for example:

```java
ClassInfoList filtered =
    new ClassGraph()
        .enableAllInfo()
        .whitelistPackages("com.xyz")
        .scan()
        .filter(classInfo -> {
            (classInfo.isInterface() || classInfo.isAbstract())
            && classInfo.hasAnnotation("com.xyz.Widget")
            && classInfo.hasMethod("open")
        });
```

### Find the *direct* subclasses of `com.xyz.Box`

The `ClassInfoList#directOnly()` method restricts a list of [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API#classinfo) objects to only those in *direct relationship*, given the relationship type that produced the [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API#classinfolist). For example, to restrict the list of subclasses of `com.xyz.Box` to just the direct subclasses, and not subclasses of the subclasses:

```java
ClassInfoList directBoxes =
    new ClassGraph()
        .enableAllInfo()
        .whitelistPackages("com.xyz")
        .scan()
        .getSubclasses("com.xyz.Box")
        .directOnly();
```

### Find all meta-annotations

A meta-annotation annotates an annotation. For the `ClassInfo` of an annotation class, `ci`, the classes it annotates can be found by calling `ci.getClassesWithAnnotation()`, returning a `ClassInfoList`. That list can be filtered for only annotation classes by then calling `.getAnnotations()`, returning the list of classes annotated by `ci` that are themselves annotations. Checking if that list is empty tests whether or not `ci` is a meta-annotation:

```java
ClassInfoList metaAnnotations =
    new ClassGraph()
        .enableAllInfo()
        .getAllAnnotations()
        .filter(ci -> !ci.getClassesWithAnnotation().getAnnotations().isEmpty());
```

## (2) Reading resource files

### Read the content of all XML resource files in `META-INF/config`

This is a different type of query that finds resources with a matching file path, rather than classes based on class properties.

If you only need to scan resources and not classes, `.enableClassInfo()` or `.enableAllInfo()` should not be called, for speed. Also, if you don't need to scan classes, you should specify the whitelist by calling `.whitelistPaths()` and using path separators (`/`), rather than by calling `.whitelistPackages()` and using package separators (`.`). Path and package whitelists work the same way internally, you can just choose one way or the other of specifying the whitelist/blacklist. However, calling `.whitelistPackages()` also implicitly calls `.enableClassInfo()`.

```java
Map<String, String> pathToFileContent = new HashMap<>();
new ClassGraph()
    .whitelistPaths("META-INF/config")
    .scan()
    .getResourcesWithExtension("xml")
    .forEachByteArray((Resource res, byte[] fileContent) -> {
        pathToFileContent.put(res.getPath(), new String(fileContent));
    });
```

There are several methods in [`ScanResult`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API#scanresult) for getting resources matching given criteria:
  * `.getAllResources()`
  * `.getResourcesWithPath(String resourcePath)`
  * `.getResourcesWithLeafName(String leafName)`
  * `.getResourcesWithExtension(String extension)`
  * `.getResourcesMatchingPattern(Pattern pattern)`
