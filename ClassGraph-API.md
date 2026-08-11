See also the [code examples](https://github.com/classgraph/classgraph/wiki/Code-examples) page.

### Contents

* [General usage pattern](#general-usage-pattern)
* [API index](#api-index)

## General usage pattern

1. **Create a `new ClassGraph()` instance**, and [configure it for scanning](https://github.com/classgraph/classgraph/wiki/ClassGraph-Constructor-API#configuring-the-classgraph-instance):
    * Optionally call `.verbose()` to enable verbose logging to stderr.
    * Enable classfile scanning, if you want to scan classes -- in the simplest case, call `.enableAllInfo()` to enable the scanning of classes, methods, fields, and annotations.
    * Call `.acceptPackages(String... packages)` to accept specific packages to scan, or `.acceptPaths(String... paths)` if you only want to scan resources and not classes. If you don't call either of these methods, then all packages or paths will be scanned.
2. **Start the scan, by [calling `.scan()`](https://github.com/classgraph/classgraph/wiki/ClassGraph-Constructor-API#starting-the-scan)**, to produce a [`ScanResult`](https://github.com/classgraph/classgraph/wiki/ScanResult-API#scanresult) object.
    > 💡 The `ScanResult` should be assigned in a try-with-resources block or equivalent. See [`ScanResult` lifecycle](https://github.com/classgraph/classgraph/wiki/ScanResult-API#scanresult-lifecycle).
3. **Query the [`ScanResult`](https://github.com/classgraph/classgraph/wiki/ScanResult-API#scanresult) object:** (the [`ScanResult`](https://github.com/classgraph/classgraph/wiki/ScanResult-API#scanresult) object can be queried repeatedly without re-running the scan)
    * **For class scan results:** Call methods such as `.getAllClasses()`, `.getAllInterfaces()` etc. to get [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfolist) lists of [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfo) objects for classes of interest
      * Query the [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfo) objects for class properties or class relationships of interest.
        * Call `ClassInfo#getMethodInfo()` to get info on the methods of the class as a [`MethodInfoList`](https://github.com/classgraph/classgraph/wiki/MethodInfo-API#methodinfolist) of [`MethodInfo`](https://github.com/classgraph/classgraph/wiki/MethodInfo-API#methodinfo) objects.
          * Call `MethodInfo#getParameterInfo()` to get info on the parameters of a method as a `List` of [`MethodParameterInfo`](https://github.com/classgraph/classgraph/wiki/MethodInfo-API#methodparameterinfo) objects, one per parameter.
          * Call `MethodInfo#getAllAnnotationInfo()` to get the annotations on a method as an [`AnnotationInfoList`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationinfolist) of [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationinfo) objects.
        * Call `ClassInfo#getFieldInfo()` to get info on the fields of a class as a [`FieldInfoList`](https://github.com/classgraph/classgraph/wiki/FieldInfo-API#fieldinfolist) of [`FieldInfo`](https://github.com/classgraph/classgraph/wiki/FieldInfo-API#fieldinfo) objects.
          * Call `FieldInfo#getAllAnnotationInfo()` to get the annotations on a field as an [`AnnotationInfoList`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationinfolist) of [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationinfo) objects.
        * Call `ClassInfo#getAllAnnotationInfo()` to get the annotations on a class as an [`AnnotationInfoList`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationinfolist) of [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationinfo) objects.
        > 💡 Every annotation getter comes in an `All` form and a `Direct` form. The `All` form includes meta-annotations -- the annotations on the element's own annotations, transitively -- and, for a class, any `@Inherited` annotations on its superclasses. The `Direct` form includes only the annotations written on the element itself.
      * [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfolist) lists can be filtered using `.filter(predicateFunction)` or combined using `.union(ClassInfoList... others)`,  `.intersect(ClassInfoList... others)`, or `.exclude(ClassInfoList other)`, to return a new [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfolist) representing the predicate-filtered subset, union, intersection or set difference respectively.
    * **And/or for resource scan results:** Call methods such as `.getAllResources()`, `.getResourcesWithPath(path)`, `.getResourcesWithExtension(ext)` etc. to get [`ResourceList`](https://github.com/classgraph/classgraph/wiki/Resource-API#resourcelist) lists of [`Resource`](https://github.com/classgraph/classgraph/wiki/Resource-API#resource) (file) objects matching a given path or filename pattern.
      * Call methods `ResourceList#forEachByteArray(ByteArrayConsumer)` and similar functions to open the content of each [`Resource`](https://github.com/classgraph/classgraph/wiki/Resource-API#resource) object as a `ByteBuffer` or `InputStream`, or read the complete contents into a `byte[]` array, then pass the buffer, stream or array to a consumer method, closing the buffer or stream when the consumer exits.

You can scan either at runtime (the normal usecase), or [at build time](https://github.com/classgraph/classgraph/wiki/Build-Time-Scanning) (for faster startup speed, or to support Android, since it does not use the standard Java bytecode format).

See the [code examples](https://github.com/classgraph/classgraph/wiki/Code-examples) page for specific examples of how to use the ClassGraph API.

## API Index

* [Configuring the `ClassGraph` instance](https://github.com/classgraph/classgraph/wiki/ClassGraph-Constructor-API#configuring-the-classgraph-instance)
* [Starting the scan](https://github.com/classgraph/classgraph/wiki/ClassGraph-Constructor-API#starting-the-scan)
* **Processing the result of the scan:**
  * [`ScanResult`](https://github.com/classgraph/classgraph/wiki/ScanResult-API#scanresult)
    * (The scan result class. Use the `ScanResult` object to obtain references to [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfo) or [`Resource`](https://github.com/classgraph/classgraph/wiki/Resource-API#resource) objects.)
  * [`ScanResult` lifecycle](https://github.com/classgraph/classgraph/wiki/ScanResult-API#scanresult-lifecycle)
* **Classes:**
  * [Classes](https://github.com/classgraph/classgraph/wiki/ClassInfo-API)
    * [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfo)
      * (The class metadata class. Use `ClassInfo` objects to obtain references to [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationinfo), [`MethodInfo`](https://github.com/classgraph/classgraph/wiki/MethodInfo-API#methodinfo), [`MethodParameterInfo`](https://github.com/classgraph/classgraph/wiki/MethodInfo-API#methodparameterinfo) or [`FieldInfo`](https://github.com/classgraph/classgraph/wiki/FieldInfo-API#fieldinfo) objects.)
    * [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfolist)
  * [Methods](https://github.com/classgraph/classgraph/wiki/MethodInfo-API)
    * [`MethodInfo`](https://github.com/classgraph/classgraph/wiki/MethodInfo-API#methodinfo)
      * (The method metadata class. Use `MethodInfo` objects to obtain references to [`MethodParameterInfo`](https://github.com/classgraph/classgraph/wiki/MethodInfo-API#methodparameterinfo) objects, and/or [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationinfo) objects for method annotations.)
    * [`MethodParameterInfo`](https://github.com/classgraph/classgraph/wiki/MethodInfo-API#methodparameterinfo)
      * (The method parameter metadata class. Use `MethodParameterInfo` objects to obtain references to [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationinfo) objects for method parameter annotations.)
    * [`MethodInfoList`](https://github.com/classgraph/classgraph/wiki/MethodInfo-API#methodinfolist)
  * [Fields](https://github.com/classgraph/classgraph/wiki/FieldInfo-API)
    * [`FieldInfo`](https://github.com/classgraph/classgraph/wiki/FieldInfo-API#fieldinfo)
      * (The field metadata class. Use `FieldInfo` objects to obtain references to [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationinfo) objects for field annotations.)
    * [`FieldInfoList`](https://github.com/classgraph/classgraph/wiki/FieldInfo-API#fieldinfolist)
  * [Annotations](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API)
    * [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationinfo)
      * (The annotation metadata class. Use `AnnotationInfo` objects to obtain references to [`AnnotationParameterValue`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationparametervalue) objects for parameter values for specific annotation instances.)
    * [`AnnotationParameterValue`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationparametervalue)
    * [`AnnotationEnumValue`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationenumvalue)
    * [`AnnotationClassRef`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationclassref)
    * [`AnnotationInfoList`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationinfolist)
  * [Type signatures](https://github.com/classgraph/classgraph/wiki/TypeSignature-API)
    * [`TypeSignature`](https://github.com/classgraph/classgraph/wiki/TypeSignature-API#typesignature)
    * [`ReferenceTypeSignature`](https://github.com/classgraph/classgraph/wiki/TypeSignature-API#referencetypesignature)
    * [`ClassRefOrTypeVariableSignature`](https://github.com/classgraph/classgraph/wiki/TypeSignature-API#classrefortypevariablesignature)
    * [`ClassTypeSignature`](https://github.com/classgraph/classgraph/wiki/TypeSignature-API#classtypesignature)
    * [`ClassRefTypeSignature`](https://github.com/classgraph/classgraph/wiki/TypeSignature-API#classreftypesignature)
    * [`TypeArgument`](https://github.com/classgraph/classgraph/wiki/TypeSignature-API#typeargument)
    * [`TypeVariableSignature`](https://github.com/classgraph/classgraph/wiki/TypeSignature-API#typevariablesignature)
    * [`TypeParameter`](https://github.com/classgraph/classgraph/wiki/TypeSignature-API#typeparameter)
    * [`ArrayTypeSignature`](https://github.com/classgraph/classgraph/wiki/TypeSignature-API#arraytypesignature)
    * [`BaseTypeSignature`](https://github.com/classgraph/classgraph/wiki/TypeSignature-API#basetypesignature)
    * [`MethodTypeSignature`](https://github.com/classgraph/classgraph/wiki/TypeSignature-API#methodtypesignature)
  * **Packages:**
    * [`PackageInfo`](https://github.com/classgraph/classgraph/wiki/PackageInfo-API#packageinfo)
    * [`PackageInfoList`](https://github.com/classgraph/classgraph/wiki/PackageInfo-API#packageinfolist)
  * **Modules:**
    * [`ModuleInfo`](https://github.com/classgraph/classgraph/wiki/ModuleInfo-API#moduleinfo)
    * [`ModuleInfoList`](https://github.com/classgraph/classgraph/wiki/ModuleInfo-API#moduleinfolist)
* **Resources:**
  * [`Resource`](https://github.com/classgraph/classgraph/wiki/Resource-API#resource)
    * (The main metadata class for resource files encountered in accepted packages or paths during a scan.)
  * [`ResourceList`](https://github.com/classgraph/classgraph/wiki/Resource-API#resourcelist)

## The other libraries

Two of the libraries that ClassGraph is built out of have an API of their own, and can be used without scanning anything. There is also a library that renders a scan result as a graph. See [the five libraries](https://github.com/classgraph/classgraph/wiki#the-five-libraries) for how they fit together.

* [Archive API](https://github.com/classgraph/classgraph/wiki/Archive-API) -- read jarfiles, including jarfiles nested inside other jarfiles, without scanning anything.
* [Classpath API](https://github.com/classgraph/classgraph/wiki/Classpath-API) -- find the classpath elements and modules a JVM loads from, without scanning them.
* [GraphViz API](https://github.com/classgraph/classgraph/wiki/GraphViz-API) -- render a scan result as a GraphViz `.dot` file.
