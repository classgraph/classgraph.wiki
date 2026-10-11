See also the [code examples](https://github.com/classgraph/classgraph/wiki/Code-examples) page.

### Contents

* [General usage pattern](#general-usage-pattern)
* [What all the info lists have in common](#what-all-the-info-lists-have-in-common)
* [Shared supertypes](#shared-supertypes)
* [API index](#api-index)
* [The other libraries](#the-other-libraries)

## General usage pattern

1. **Create a `new ClassGraph()` instance**, and [configure it for scanning](https://github.com/classgraph/classgraph/wiki/ClassGraph-Constructor-API#configuring-the-classgraph-instance):
    * **[Say what to scan](https://github.com/classgraph/classgraph/wiki/ClassGraph-Constructor-API#saying-what-to-scan)** -- nothing is scanned unless it is enabled. Call `.enableClasspath()` for the classpath of every classloader that can be found, and `.enableNonSystemModules()` for the modules of the visible module layers; or use the varargs forms (`.enableClassLoaders(...)`, `.enableClasspathEntries(...)`, `.enableModuleLayers(...)`) to scan exactly what you name, and nothing from the environment.
    * Optionally call `.verbose()` to enable verbose logging to stderr.
    * Enable classfile scanning, if you want to scan classes: call `.enableClassInfo()`, and add `.enableMethodInfo()`, `.enableFieldInfo()` and/or `.enableAnnotationInfo()` alongside it for the parts of a classfile you want read. All configuration is explicit -- no configuration method turns on another one, and an option that only modifies another option (such as `.ignoreMethodVisibility()`, which modifies `.enableMethodInfo()`) is refused by `.scan()` if the option it modifies was not enabled too.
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
      * Call `ResourceList#forEachByteArray(ByteArrayConsumer)`, `forEachInputStream(InputStreamConsumer)` or `forEachByteBuffer(ByteBufferConsumer)` to read each [`Resource`](https://github.com/classgraph/classgraph/wiki/Resource-API#resource) in turn and pass its content to your code. A stream or buffer is closed when your code returns.

You can scan either at runtime (the usual case), or [at build time](https://github.com/classgraph/classgraph/wiki/Build-Time-Scanning), for faster startup, or for Android, which does not use the standard Java classfile format.

See the [code examples](https://github.com/classgraph/classgraph/wiki/Code-examples) page for specific examples of how to use the ClassGraph API.

## What all the info lists have in common

Every list of scan results -- [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfolist), [`MethodInfoList`](https://github.com/classgraph/classgraph/wiki/MethodInfo-API#methodinfolist), [`FieldInfoList`](https://github.com/classgraph/classgraph/wiki/FieldInfo-API#fieldinfolist), [`AnnotationInfoList`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationinfolist), `AnnotationParameterValueList`, [`PackageInfoList`](https://github.com/classgraph/classgraph/wiki/PackageInfo-API#packageinfolist), [`ModuleInfoList`](https://github.com/classgraph/classgraph/wiki/ModuleInfo-API#moduleinfolist) and [`ResourceList`](https://github.com/classgraph/classgraph/wiki/Resource-API#resourcelist) -- is an unmodifiable `List`, so it can be iterated with a for-each loop, streamed, or passed anywhere a `List` is expected. They also share the following.

* **A list that came from a scan is unmodifiable.** `add`, `remove`, `set`, `sort`, `clear` and every other mutation method throw `UnsupportedOperationException`, whether or not the call would actually have changed anything. To sort or modify the contents, copy the list first:

    ```java
    List<ClassInfo> sorted = new ArrayList<>(scanResult.getAllClasses());
    sorted.sort(Comparator.comparing(ClassInfo::getSimpleName));
    ```

    The public `Collection` constructor of each `*InfoList` also creates an unmodifiable snapshot. Build the
    elements in an `ArrayList` (or another mutable collection), then pass the completed collection to the
    `*InfoList` constructor. Later changes to the source collection do not change the `*InfoList`.

* **Lookup by name:** `.get(String name)` returns the entry with that name, or null if there is none, and `.containsName(String name)` tests for it without fetching it. `.asMap()` returns the whole list as a `Map<String, ...>`, sorted by name, if you need to look up many names.
  * [`MethodInfoList`](https://github.com/classgraph/classgraph/wiki/MethodInfo-API#methodinfolist) is the exception, because a method name can be overloaded: there, `.get(String name)` returns a `MethodInfoList` of *all* methods with that name, and `.getSingleMethod(String name)` returns the single method with that name, or null if there is none, or throws `IllegalArgumentException` if the name is overloaded.
  * [`ResourceList`](https://github.com/classgraph/classgraph/wiki/Resource-API#resourcelist) is keyed by resource path rather than by name, and has `.getPaths()`, `.getURIs()` and `.getURLs()` in place of the name methods below.

* **Names and strings:** `.getNames()` returns the name of every entry as a `List<String>`. `.getAsStrings()` returns the `toString()` of every entry -- for a method or field list, that is the full declaration, including modifiers, generic types and annotations. `.getAsStringsWithSimpleNames()` does the same using simple class names rather than fully-qualified ones, which is easier to read.

* **`.filter(...)`** returns a new list holding just the entries that your predicate accepts (on every list but `AnnotationParameterValueList`). [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfolist) additionally has `.union(...)`, `.intersect(...)` and `.exclude(...)` for combining lists.

* **`.emptyList()`** is a static method on every one of these classes, returning a shared unmodifiable empty list, which is what a query with no results gives you. **No ClassGraph method ever returns null in place of an empty list**, so there is no need to null-check a returned list.

* **Order:** [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfolist), [`PackageInfoList`](https://github.com/classgraph/classgraph/wiki/PackageInfo-API#packageinfolist) and [`ModuleInfoList`](https://github.com/classgraph/classgraph/wiki/ModuleInfo-API#moduleinfolist) are sorted by name, except where the order carries meaning: `ClassInfo#getAllSuperclasses()` is listed from the direct superclass upward, `ClassInfo#getEnclosingClasses()` from the innermost class outward, `ClassInfo#getAllSuperinterfaces()` in the order the interfaces are declared and inherited, and `MethodInfo#getThrownExceptions()` in the order of the `throws` clause. The methods and fields declared by a class are listed in the order the classfile declares them, which is the order `javap` shows them in.

## Shared supertypes

Four types exist so that code can be written against what several result types have in common, rather than against each of them separately:

* **`HasName`** is implemented by everything with a name: [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfo), [`MethodInfo`](https://github.com/classgraph/classgraph/wiki/MethodInfo-API#methodinfo), [`FieldInfo`](https://github.com/classgraph/classgraph/wiki/FieldInfo-API#fieldinfo), [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationinfo), [`AnnotationParameterValue`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationparametervalue), [`PackageInfo`](https://github.com/classgraph/classgraph/wiki/PackageInfo-API#packageinfo) and [`ModuleInfo`](https://github.com/classgraph/classgraph/wiki/ModuleInfo-API#moduleinfo). It declares only `.getName()`, and it is what makes the name lookups above possible for every info list.
* **`HasAnnotations`** is implemented by everything that can be annotated: [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfo), `ClassMemberInfo` (the superclass of [`MethodInfo`](https://github.com/classgraph/classgraph/wiki/MethodInfo-API#methodinfo) and [`FieldInfo`](https://github.com/classgraph/classgraph/wiki/FieldInfo-API#fieldinfo)), [`MethodParameterInfo`](https://github.com/classgraph/classgraph/wiki/MethodInfo-API#methodparameterinfo), [`PackageInfo`](https://github.com/classgraph/classgraph/wiki/PackageInfo-API#packageinfo) and [`ModuleInfo`](https://github.com/classgraph/classgraph/wiki/ModuleInfo-API#moduleinfo). It declares the whole annotation-query API -- `.getAllAnnotationInfo()`, `.getDirectAnnotationInfo()`, their by-name and by-`Class` forms, the `Repeatable` forms, and `.hasAnnotation(...)` -- so one method can take a `HasAnnotations` and read annotations off a class, a method, a field, a parameter, a package or a module alike.
* **`ClassMemberInfo`** is the common superclass of [`MethodInfo`](https://github.com/classgraph/classgraph/wiki/MethodInfo-API#methodinfo) and [`FieldInfo`](https://github.com/classgraph/classgraph/wiki/FieldInfo-API#fieldinfo). It is `sealed`, and these are its only subclasses, so a pattern `switch` (Java 21 or newer) over a `ClassMemberInfo` that lists `MethodInfo` and `FieldInfo` needs no `default` case. It holds everything a method and a field have in common: the declaring class, the name, the modifiers (`.getModifiers()`, `.isPublic()`, `.isStatic()`, ...), the type descriptor and type signature, the annotations, and `.getClassDependencies()`.
* **`HierarchicalTypeSignature`** is the root of the [type signature](https://github.com/classgraph/classgraph/wiki/TypeSignature-API) hierarchy. It declares `.getTypeAnnotationInfo()`, and the `.toString()` / `.toStringWithSimpleNames()` pair that renders any type signature back into Java source form.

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

* [Vfs API](https://github.com/classgraph/classgraph/wiki/Vfs-API) -- read directories, jarfiles and modules through one read-only virtual filesystem, without scanning anything.
* [Classpath API](https://github.com/classgraph/classgraph/wiki/Classpath-API) -- find the classpath elements and modules a JVM loads from, without scanning them.
* [GraphViz API](https://github.com/classgraph/classgraph/wiki/GraphViz-API) -- render a scan result as a GraphViz `.dot` file.
