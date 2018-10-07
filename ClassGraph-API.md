See also the [code examples](https://github.com/classgraph/classgraph/wiki/Code-examples) page.

### Contents

* [API introduction](#api-introduction)
* [General usage pattern](#general-usage-pattern)
* [API index](#api-index)
* [Documentation for legacy API (FastClasspathScanner)](#documentation-for-legacy-api-fastclasspathscanner)

## API Introduction

ClassGraph scans the classpath and module path to find resource files, and also to find classfiles, if classfile scanning is enabled (e.g. via `.enableClassInfo()` or `.enableAllInfo()`). The metadata objects for all scanned resources and classfiles are stored in a `ScanResult` object returned by calling `ClassGraph#scan()`.

In general, metadata objects are obtained hierarchically in the following structure:

* Construct a `new ClassGraph()` and configure it
* `ClassGraph#scan()` returns `ScanResult`
  * `ScanResult#getAllClasses()`, `#getAllInterfaces()`, etc. return `ClassInfoList` (extends `List<ClassInfo>`) for classes found in whitelisted packages
    * `ClassInfo` has methods for reading class name, type signature, class type, etc.
    * `ClassInfo#getAnnotationInfo()` returns `AnnotationInfoList` (extends `List<AnnotationInfo>`) for the annotations on the class
      * `AnnotationInfo` has method for reading annotation name
      * `AnnotationInfo#getParameterValues()` returns `List<AnnotationParameterValue>`
        * `AnnotationParameterValue` has a key and a value
    * `ClassInfo#getMethodInfo()` returns `MethodInfoList` (extends `List<MethodInfo>`) for the methods in the class
      * `MethodInfo` has methods for reading method name, type signature, etc.
      * `MethodInfo#getAnnotationInfo()` returns `AnnotationInfoList` for annotations on the method
      * `MethodInfo#getMethodParameterInfo()` returns `List<MethodParameterInfo>` for method parameters
        * `MethodParameterInfo` has methods for reading annotations, types, names, etc. for each method parameter
    * `ClassInfo#getFieldInfo()` returns `FieldInfoList` (extends `List<FieldInfo`) for the fields in the class
      * `FieldInfo` has methods for reading field name, type signature, etc.
      * `FieldInfo#getAnnotationInfo()` returns `AnnotationInfoList` for annotations on the field
  * `ScanResult#getAllResources()`, `#getResourcesWithPath(String path)`, etc. returns `ResourceList` (extends `List<Resource>`) for resources in whitelisted directories or packages
    * `Resource` objects can be opened as a `ByteBuffer` or `InputStream`, or read in their entirety as a `byte[]` array

This is explained in more detail in the next section.

## General usage pattern

1. **Create a `new ClassGraph()` instance**, and [configure it for scanning](https://github.com/classgraph/classgraph/wiki/API:-Constructor#configuring-the-classgraph-instance):
    * Optionally call `.verbose()` to enable verbose logging to stderr.
    * Enable classfile scanning, if you want to scan classes -- in the simplest case, call `.enableAllInfo()` to enable the scanning of classes, methods, fields, and annotations.
    * Call `.whitelistPackages(String... packages)` to whitelist specific packages to scan, or `.whitelistPaths(String... paths)` if you only want to scan resources and not classes. If you don't call either of these methods, then all packages or paths will be scanned.
2. **Start the scan, by [calling `.scan()`](https://github.com/classgraph/classgraph/wiki/API:-Constructor#starting-the-scan)**, to produce a [`ScanResult`](https://github.com/classgraph/classgraph/wiki/API:-ScanResult#scanresult) object.
    > 💡 The `ScanResult` should be assigned in a try-with-resources block in Java, or used inside a `.use {...}` block in Kotlin, or used inside a `.withCloseable {...}` block in Groovy, or closed in a `finally` block in Scala. This causes the resources associated with the `ScanResult` (including any temporary files created by unzipping inner jars) to be freed/deleted once the `ScanResult` is no longer needed. See [`ScanResult` lifecycle](https://github.com/classgraph/classgraph/wiki/API:-ScanResult#scanresult-lifecycle).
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

You can scan either at runtime (the normal usecase), or [at build time](https://github.com/classgraph/classgraph/wiki/Build-Time-Scanning) (for faster startup speed, or to support Android, since it does not use the standard Java bytecode format).

See the [code examples](https://github.com/classgraph/classgraph/wiki/Code-examples) page for specific examples of how to use the ClassGraph API.

## API Index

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
* [Obtaining module references](https://github.com/classgraph/classgraph/wiki/API:-ModuleRef#obtaining-module-references)
  * [`ModuleRef`](https://github.com/classgraph/classgraph/wiki/API:-ModuleRef#moduleref)
  * [`ModuleReaderProxy`](https://github.com/classgraph/classgraph/wiki/API:-ModuleRef#modulereaderproxy)

## Documentation for legacy API (FastClasspathScanner)

*Note on legacy code: This documentation is for Version 4 of **ClassGraph** (formerly **FastClasspathScanner**). [See here](https://github.com/classgraph/classgraph/wiki/Porting-FastClasspathScanner-code-to-ClassGraph) for information on porting FastClasspathScanner v3 code to the ClassGraph v4 API, and for info on how to obtain the older FastClasspathScanner version 3 documentation.*
