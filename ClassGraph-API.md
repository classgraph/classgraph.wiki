This documentation is for Version 4 of **ClassGraph** (formerly **FastClasspathScanner**). [See here](https://github.com/classgraph/classgraph/wiki/Porting-FastClasspathScanner-code-to-ClassGraph) for information on porting FastClasspathScanner v3 code to the ClassGraph v4 API, and for info on how to obtain the older FastClasspathScanner version 3 documentation.

When ClassGraph scans the classpath or module path, it produces [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/API:-ClassInfo#classinfo), [`MethodInfo`](https://github.com/classgraph/classgraph/wiki/API:-MethodInfo#methodinfo), [`FieldInfo`](https://github.com/classgraph/classgraph/wiki/API:-FieldInfo#fieldinfo) and [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/API:-AnnotationInfo#annotationinfo) objects for any classfiles that are scanned. These wrapper objects store information about class metadata and class relationships, without requiring the classes to be loaded. ClassGraph reads the classfile bytecode format directly in order to create these information objects.

ClassGraph also produces [`Resource`](https://github.com/classgraph/classgraph/wiki/API:-Resource#resource) objects for all resource files that are found during the scan. These can be used to open or load resource files from the classpath.

You can scan either at runtime (the normal usecase), or [at build time](https://github.com/classgraph/classgraph/wiki/Build-Time-Scanning) (for faster startup speed, or to support Android, since it does not use the standard Java bytecode format).

## Example usage

The following code prints the name of all classes in the package `com.xyz` or its subpackages, anywhere on the classpath or module path, that are annotated with an annotation of the form `@com.xyz.Route("/pages/home.html")`, along with the annotation parameter value. This is accomplished without loading or initializing any of the scanned classes.


```java
String pkg = "com.xyz";
String routeAnnotation = pkg + ".Route";
try (ScanResult scanResult =
        new ClassGraph()
            .verbose()
            .enableAllInfo()             // Scan classes, methods, fields, annotations
            .whitelistPackages(pkg)      // Scan com.xyz and subpackages (omit to scan all)
            .scan()) {                   // Start the scan
    for (ClassInfo routeClassInfo : scanResult.getClassesWithAnnotation(routeAnnotation)) {
        AnnotationInfo routeAnnotationInfo = routeClassInfo.getAnnotationInfo(routeAnnotation);
        List<AnnotationParameterValue> routeParamVals = routeAnnotationInfo.getParameterValues();
        // @com.xyz.Route has one required parameter
        String route = (String) routeParamVals.get(0).getValue();
        System.out.println(routeClassInfo.getName() + " is annotated with route " + route);
    }
}
```

The following code finds all JSON files in `META-INF/config` in all ClassLoaders or modules, and calls the method `readJson(String path, String content)` with the path and content of each file.

```java
try (ScanResult scanResult =
        new ClassGraph().whitelistPathsNonRecursive("META-INF/config").scan()) {
    scanResult.getResourcesWithExtension("json")
            .forEachByteArray((Resource res, byte[] fileContent) -> {
        readJson(res.getPath(), new String(fileContent, StandardCharsets.UTF_8));
    });
}
```

See the [code examples](https://github.com/classgraph/classgraph/wiki/Code-examples) page for more examples.

## General usage pattern

1. **Create a `new ClassGraph()` instance**, and [configure it for scanning](https://github.com/classgraph/classgraph/wiki/API:-Constructor#configuring-the-classgraph-instance):
    * Optionally call `.verbose()` to enable verbose logging to stderr.
    * Enable classfile scanning, if you want to scan classes -- in the simplest case, call `.enableAllInfo()` to enable the scanning of classes, methods, fields, and annotations.
    * Call `.whitelistPackages(String... packages)` to whitelist specific packages to scan, or `.whitelistPaths(String... paths)` if you only want to scan resources and not classes. If you don't call either of these methods, then all packages or paths will be scanned.
2. **Start the scan, by [calling `.scan()`](https://github.com/classgraph/classgraph/wiki/API:-Constructor#starting-the-scan)**, to produce a [`ScanResult`](https://github.com/classgraph/classgraph/wiki/API:-ScanResult#scanresult) object.
    > 💡 The `ScanResult` should be assigned in a try-with-resources block in Java, or used inside a `.use {...}` block in Kotlin, or used inside a `.withCloseable {...}` block in Groovy, or closed in a `finally` block in Scala. This causes the resources associated with the `ScanResult` (including any temporary files created by unzipping inner jars) to be freed/deleted once the `ScanResult` is no longer needed. (See example usage on the [code examples](https://github.com/classgraph/classgraph/wiki/Code-examples) page.) See also [`ScanResult` lifecycle](https://github.com/classgraph/classgraph/wiki/API:-ScanResult#scanresult-lifecycle) below.
3. **Query the [`ScanResult`](https://github.com/classgraph/classgraph/wiki/API:-ScanResult#scanresult) object:** (the [`ScanResult`](https://github.com/classgraph/classgraph/wiki/API:-ScanResult#scanresult) object can be queried repeatedly without re-running the scan)
    * [**For class scan results:**](#class-scan-results) Call methods such as `.getAllClasses()`, `.getAllInterfaces()` etc. to get [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/API:-ClassInfo#classinfolist) lists of [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/API:-ClassInfo#classinfo) objects for classes of interest
      * Query the [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/API:-ClassInfo#classinfo) objects for class properties or class relationships of interest.
        * Call `ClassInfo#getMethodInfo()` to get info on the methods of the class as a [`MethodInfoList`](https://github.com/classgraph/classgraph/wiki/API:-MethodInfo#methodinfolist) of [`MethodInfo`](https://github.com/classgraph/classgraph/wiki/API:-MethodInfo#methodinfo) objects.
          * Call `MethodInfo#getMethodParameterInfo()` to get info on the parameters of a method as an array of [`MethodParameterInfo`](https://github.com/classgraph/classgraph/wiki/API:-MethodInfo#methodparameterinfo) objects, one per parameter.
          * Call `MethodInfo#getAnnotationInfo()` to get the annotations on a method as an [`AnnotationInfoList`](https://github.com/classgraph/classgraph/wiki/API:-AnnotationInfo#annotationinfolist) of [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/API:-AnnotationInfo#annotationinfo) objects.
        * Call `ClassInfo#getFieldInfo()` to get info on the fields of a class as a [`FieldInfoList`](https://github.com/classgraph/classgraph/wiki/API:-FieldInfo#fieldinfolist) of [`FieldInfo`](https://github.com/classgraph/classgraph/wiki/API:-FieldInfo#fieldinfo) objects.
          * Call `FieldInfo#getAnnotationInfo()` to the annotations on a field as an [`AnnotationInfoList`](https://github.com/classgraph/classgraph/wiki/API:-AnnotationInfo#annotationinfolist) of [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/API:-AnnotationInfo#annotationinfo) objects.
        * Call `ClassInfo#getAnnotationInfo()` to get the annotations on a class as an [`AnnotationInfoList`](https://github.com/classgraph/classgraph/wiki/API:-AnnotationInfo#annotationinfolist) of [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/API:-AnnotationInfo#annotationinfo) objects.
      * [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/API:-ClassInfo#classinfolist) lists can be filtered using `.filter(predicateFunction)` or combined using `.union(ClassInfoList... others)`,  `.intersect(ClassInfoList... others)`, or `.exclude(ClassInfoList other)`, to return a new [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/API:-ClassInfo#classinfolist) representing the predicate-filtered subset, union, intersection or set difference respectively.
    * **And/or** [**for resource scan results:**](#resource-scan-results) Call methods such as `.getAllResources()`, `.getResourcesWithPath(path)`, `.getResourcesWithExtension(ext)` etc. to get [`ResourceList`](https://github.com/classgraph/classgraph/wiki/API:-Resource#resourcelist) lists of [`Resource`](https://github.com/classgraph/classgraph/wiki/API:-Resource#resource) (file) objects matching a given path or filename pattern.
      * Call methods `ResourceList#forEachByteArray(ByteArrayConsumer)` and similar functions to open the content of each [`Resource`](https://github.com/classgraph/classgraph/wiki/API:-Resource#resource) object as a `ByteBuffer` or `InputStream`, or read the complete contents into a `byte[]` array, then pass the buffer, stream or array to a consumer method, closing the buffer or stream when the consumer exits.

## API documentation Index

* [Configuring the `ClassGraph` instance](https://github.com/classgraph/classgraph/wiki/API:-Constructor#configuring-the-classgraph-instance)
* [Starting the scan](https://github.com/classgraph/classgraph/wiki/API:-Constructor#starting-the-scan)
* **Processing the result of the scan:**
  * [`ScanResult`](https://github.com/classgraph/classgraph/wiki/API:-ScanResult#scanresult)
    * (The scan result class. Use the `ScanResult` object to obtain references to [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/API:-ClassInfo#classinfo) or [`Resource`](https://github.com/classgraph/classgraph/wiki/API:-Resource#resource) objects.)
  * [`ScanResult` lifecycle](https://github.com/classgraph/classgraph/wiki/API:-ScanResult#scanresult-lifecycle)
* **Class scan results:**
  * [Classes](https://github.com/classgraph/classgraph/wiki/API:-ClassInfo)
    * [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/API:-ClassInfo#classinfo)
      * (The class metadata class. Use `ClassInfo` objects to obtain references to [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/API:-AnnotationInfo#annotationinfo), [`MethodInfo`](https://github.com/classgraph/classgraph/wiki/API:-MethodInfo#methodinfo), [`MethodParameterInfo`](https://github.com/classgraph/classgraph/wiki/API:-MethodInfo#methodparameterinfo) or [`FieldInfo`](https://github.com/classgraph/classgraph/wiki/API:-FieldInfo#fieldinfo) objects.)
    * [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/API:-ClassInfo#classinfolist)
  * [Methods](https://github.com/classgraph/classgraph/wiki/API:-MethodInfo)
    * [`MethodInfo`](https://github.com/classgraph/classgraph/wiki/API:-MethodInfo#methodinfo)
      * (The method metadata class. Use `MethodInfo` objects to obtain references to [`MethodParameterInfo`](https://github.com/classgraph/classgraph/wiki/API:-MethodInfo#methodparameterinfo) objects, and/or [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/API:-AnnotationInfo#annotationinfo) objects for method annotations.)
    * [`MethodParameterInfo`](https://github.com/classgraph/classgraph/wiki/API:-MethodInfo#methodparameterinfo)
      * (The method parameter metadata class. Use `MethodParameterInfo` objects to obtain references to [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/API:-AnnotationInfo#annotationinfo) objects for method parameter annotations.)
    * [`MethodInfoList`](https://github.com/classgraph/classgraph/wiki/API:-MethodInfo#methodinfolist)
  * [Fields](https://github.com/classgraph/classgraph/wiki/API:-FieldInfo)
    * [`FieldInfo`](https://github.com/classgraph/classgraph/wiki/API:-FieldInfo#fieldinfo)
      * (The field metadata class. Use `FieldInfo` objects to obtain references to [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/API:-AnnotationInfo#annotationinfo) objects for field annotations.)
    * [`FieldInfoList`](https://github.com/classgraph/classgraph/wiki/API:-FieldInfo#fieldinfolist)
  * [Annotations](https://github.com/classgraph/classgraph/wiki/API:-AnnotationInfo)
    * [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/API:-AnnotationInfo#annotationinfo)
      * (The annotation metadata class. Use `AnnotationInfo` objects to obtain references to [`AnnotationParameterValue`](https://github.com/classgraph/classgraph/wiki/API:-AnnotationInfo#annotationparametervalue) objects for parameter values for specific annotation instances.)
    * [`AnnotationParameterValue`](https://github.com/classgraph/classgraph/wiki/API:-AnnotationInfo#annotationparametervalue)
    * [`AnnotationEnumValue`](https://github.com/classgraph/classgraph/wiki/API:-AnnotationInfo#annotationenumvalue)
    * [`AnnotationClassRef`](https://github.com/classgraph/classgraph/wiki/API:-AnnotationInfo#annotationclassref)
    * [`AnnotationInfoList`](https://github.com/classgraph/classgraph/wiki/API:-AnnotationInfo#annotationinfolist)
  * [Type signatures](https://github.com/classgraph/classgraph/wiki/API:-TypeSignature)
    * [`TypeSignature`](https://github.com/classgraph/classgraph/wiki/API:-TypeSignature#typesignature)
    * [`ReferenceTypeSignature`](https://github.com/classgraph/classgraph/wiki/API:-TypeSignature#referencetypesignature)
    * [`ClassRefOrTypeVariableSignature`](https://github.com/classgraph/classgraph/wiki/API:-TypeSignature#classrefortypevariablesignature)
    * [`ClassTypeSignature`](https://github.com/classgraph/classgraph/wiki/API:-TypeSignature#classtypesignature)
    * [`ClassRefTypeSignature`](https://github.com/classgraph/classgraph/wiki/API:-TypeSignature#classreftypesignature)
    * [`TypeArgument`](https://github.com/classgraph/classgraph/wiki/API:-TypeSignature#typeargument)
    * [`TypeVariableSignature`](https://github.com/classgraph/classgraph/wiki/API:-TypeSignature#typevariablesignature)
    * [`TypeParameter`](https://github.com/classgraph/classgraph/wiki/API:-TypeSignature#typeparameter)
    * [`ArrayTypeSignature`](https://github.com/classgraph/classgraph/wiki/API:-TypeSignature#arraytypesignature)
    * [`BaseTypeSignature`](https://github.com/classgraph/classgraph/wiki/API:-TypeSignature#basetypesignature)
    * [`MethodTypeSignature`](https://github.com/classgraph/classgraph/wiki/API:-TypeSignature#methodtypesignature)
* **Resource scan results:**
  * [`Resource`](https://github.com/classgraph/classgraph/wiki/API:-Resource#resource)
    * (The main metadata class for resource files encountered in whitelisted packages or paths during a scan.)
  * [`ResourceList`](https://github.com/classgraph/classgraph/wiki/API:-Resource#resourcelist)
* [**Advanced**](#advanced)
  * [Advanced `ClassGraph` configuration options](#advanced-classgraph-configuration-options)
  * [Reading modules directly](https://github.com/classgraph/classgraph/wiki/API:-ModuleRef#reading-modules-directly)
    * [`ModuleRef`](https://github.com/classgraph/classgraph/wiki/API:-ModuleRef#moduleref)
    * [`ModuleReaderProxy`](https://github.com/classgraph/classgraph/wiki/API:-ModuleRef#modulereaderproxy)
