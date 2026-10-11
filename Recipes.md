Short, self-contained answers to "how do I ...?", across all of the ClassGraph libraries. For a guided introduction, start with [Code examples](https://github.com/classgraph/classgraph/wiki/Code-examples) and the [ClassGraph API overview](https://github.com/classgraph/classgraph/wiki/ClassGraph-API); for the full API of any class named here, follow the links at the end of each section.

Every recipe below assumes these imports:

```java
import io.github.classgraph.*;
import io.github.classgraph.classpath.*;
import io.github.classgraph.vfs.*;
import io.github.classgraph.viz.*;
```

## Contents

* [Setting up a scan](#setting-up-a-scan)
  * [Say what to scan](#say-what-to-scan)
  * [Scan, and always close the ScanResult](#scan-and-always-close-the-scanresult)
  * [Only scan your own packages](#only-scan-your-own-packages)
  * [Scan a jarfile that is not on the classpath](#scan-a-jarfile-that-is-not-on-the-classpath)
  * [Scan only the classpath elements you choose](#scan-only-the-classpath-elements-you-choose)
  * [Speed up a scan by turning things off](#speed-up-a-scan-by-turning-things-off)
  * [Find out why a scan found nothing](#find-out-why-a-scan-found-nothing)
  * [Scan on a thread pool you control](#scan-on-a-thread-pool-you-control)
* [Finding classes](#finding-classes)
  * [Find every implementation of an interface](#find-every-implementation-of-an-interface)
  * [Find only the direct implementations](#find-only-the-direct-implementations)
  * [Find every subclass of a class](#find-every-subclass-of-a-class)
  * [Find every class annotated with an annotation](#find-every-class-annotated-with-an-annotation)
  * [Find classes with all, or any, of several annotations](#find-classes-with-all-or-any-of-several-annotations)
  * [Find every enum, or every record](#find-every-enum-or-every-record)
  * [List the classes in a package](#list-the-classes-in-a-package)
  * [Combine criteria with set operations](#combine-criteria-with-set-operations)
  * [Combine criteria with a predicate](#combine-criteria-with-a-predicate)
  * [Load the classes you found](#load-the-classes-you-found)
  * [Find plugin classes that can actually be instantiated](#find-plugin-classes-that-can-actually-be-instantiated)
  * [Find every class with a `main` method](#find-every-class-with-a-main-method)
  * [Sort the results](#sort-the-results)
* [Annotations](#annotations)
  * [Read the parameter values of an annotation](#read-the-parameter-values-of-an-annotation)
  * [Read a class-valued or enum-valued annotation parameter](#read-a-class-valued-or-enum-valued-annotation-parameter)
  * [Read repeated annotations](#read-repeated-annotations)
  * [Find meta-annotated annotations](#find-meta-annotated-annotations)
  * [Find the methods annotated with an annotation](#find-the-methods-annotated-with-an-annotation)
  * [Find the fields annotated with an annotation](#find-the-fields-annotated-with-an-annotation)
* [Methods, fields and types](#methods-fields-and-types)
  * [List the methods of a class](#list-the-methods-of-a-class)
  * [Look up one method by name](#look-up-one-method-by-name)
  * [Read method parameter names and annotations](#read-method-parameter-names-and-annotations)
  * [Read the constant value of a `static final` field](#read-the-constant-value-of-a-static-final-field)
  * [List the constants of an enum](#list-the-constants-of-an-enum)
  * [Read the generic type arguments of a superclass](#read-the-generic-type-arguments-of-a-superclass)
  * [Find the methods that throw a given exception](#find-the-methods-that-throw-a-given-exception)
  * [Find the classes whose name matches a pattern](#find-the-classes-whose-name-matches-a-pattern)
* [Resources](#resources)
  * [Find resources by file extension](#find-resources-by-file-extension)
  * [Find resources by wildcard or regular expression](#find-resources-by-wildcard-or-regular-expression)
  * [Read a resource as a string](#read-a-resource-as-a-string)
  * [Read every matching resource in one pass](#read-every-matching-resource-in-one-pass)
  * [Copy resources out to a directory](#copy-resources-out-to-a-directory)
  * [List resources without parsing any classfiles](#list-resources-without-parsing-any-classfiles)
  * [Read every `META-INF/services` registration](#read-every-meta-infservices-registration)
  * [Find resources that are defined more than once](#find-resources-that-are-defined-more-than-once)
  * [Hand a resource to a library that wants a URL](#hand-a-resource-to-a-library-that-wants-a-url)
  * [Reach the virtual filesystem from a scanned resource](#reach-the-virtual-filesystem-from-a-scanned-resource)
* [The classpath and the module path](#the-classpath-and-the-module-path)
  * [Get the classpath without scanning anything](#get-the-classpath-without-scanning-anything)
  * [List the classpath entries and where they came from](#list-the-classpath-entries-and-where-they-came-from)
  * [Read the module path arguments the JVM was launched with](#read-the-module-path-arguments-the-jvm-was-launched-with)
  * [Scan modules only, or the classpath only](#scan-modules-only-or-the-classpath-only)
  * [Find which jarfile or module a class came from](#find-which-jarfile-or-module-a-class-came-from)
  * [Check whether the classpath has changed since the scan](#check-whether-the-classpath-has-changed-since-the-scan)
  * [Scan the classpath of a classloader you built yourself](#scan-the-classpath-of-a-classloader-you-built-yourself)
* [Reading files without scanning](#reading-files-without-scanning)
  * [List what is in a directory, a jarfile or a module](#list-what-is-in-a-directory-a-jarfile-or-a-module)
  * [Read one entry out of a jarfile nested in another jarfile](#read-one-entry-out-of-a-jarfile-nested-in-another-jarfile)
  * [Read the classes of a Spring Boot jarfile](#read-the-classes-of-a-spring-boot-jarfile)
  * [Read a jarfile from a URL, a stream, or memory](#read-a-jarfile-from-a-url-a-stream-or-memory)
  * [Hand any of it to code that reads through java.nio.file](#hand-any-of-it-to-code-that-reads-through-javaniofile)
  * [List every resource on the classpath, without the scanner](#list-every-resource-on-the-classpath-without-the-scanner)
  * [Read from many threads at once](#read-from-many-threads-at-once)
* [Dependencies and diagrams](#dependencies-and-diagrams)
  * [List what a class depends on](#list-what-a-class-depends-on)
  * [List what depends on a class](#list-what-depends-on-a-class)
  * [Draw a class graph](#draw-a-class-graph)

## Setting up a scan

### Say what to scan

**Nothing is scanned unless it is enabled**, so a `ClassGraph` with no `enable` method called finds nothing:

```java
try (ScanResult scanResult = new ClassGraph()
        .enableNonSystemModules()   // scan the modules of the visible module layers
        .enableClasspath()          // scan the classpath of every classloader that can be found
        .enableClassInfo().acceptPackages("com.xyz").scan()) {
    // ...
}
```

The methods that say *where* to scan come in pairs: the method with **no arguments** enables the sources found in the current runtime environment, and the method that takes **varargs** enables exactly the sources it is given.

| No arguments: scan what is in the environment | Varargs: scan exactly what is named |
| --- | --- |
| `enableClasspath()` -- the classpath of every classloader that can be found, including `java.class.path` | `enableClassLoaders(ClassLoader...)`, `enableClasspathEntries(Object...)` |
| `enableSystemModules()`, `enableNonSystemModules()` -- the modules of the module layers that are visible to the caller, and of the boot layer | `enableModuleLayers(ModuleLayer...)` -- the modules of exactly the layers named |

Calling only the varargs method scans just what you name and nothing from the environment; calling both scans the environment as well. Each call adds to the end of the list, so classpath sources are scanned in the order the calls were made, and modules are always scanned first, since that is the order in which the JVM resolves a class.

`enableSystemModules()` and `enableNonSystemModules()` say which *kinds* of module to scan, not where to look for them. They scan the module layers that are visible to the caller if you name no layers of your own; name a layer with `enableModuleLayers(...)`, and only the layers you named are scanned, unless you call `enableDetectedModuleLayers()` too. The layer methods say only *where* to look, so `enableModuleLayers(...)`, `enableDetectedModuleLayers()` and `ignoreParentModuleLayers()` do nothing on their own: a scan that calls one of them without also calling `enableSystemModules()` or `enableNonSystemModules()` is refused.

The samples below enable both modules and the classpath, which is the usual thing to want. Drop whichever one you do not need -- see [Scan modules only, or the classpath only](#scan-modules-only-or-the-classpath-only).

### Scan, and always close the ScanResult

A `ScanResult` holds open jarfiles and memory-mapped buffers, so close it when you are done with it. Everything obtained from it -- `ClassInfo`, `Resource`, and the lists of them -- is only usable until it is closed.

```java
try (ScanResult scanResult = new ClassGraph().enableNonSystemModules().enableClasspath()
        .enableClassInfo().scan()) {
    System.out.println(scanResult.getAllClasses().size() + " classes");
}
```

Nothing about classes is recorded unless you ask for it: `enableClassInfo()` records the class graph, `enableMethodInfo()` and `enableFieldInfo()` record members, and `enableAnnotationInfo()` records annotations. With none of them called, a scan still lists every [resource](#resources) it finds, and nothing else.

**All configuration is explicit**: no configuration method turns on another one, so each of those has to be called if you want what it records -- `enableMethodInfo()` needs `enableClassInfo()` alongside it, since methods are read out of a classfile that is being parsed anyway. An option that only modifies another option, such as `ignoreMethodVisibility()`, is refused by `scan()` with an `IllegalArgumentException` if the option it modifies was not enabled too, rather than being silently ignored.

### Only scan your own packages

Scanning everything on the classpath of a large application takes far longer than scanning the handful of packages you care about. Accept criteria are recursive; `acceptPackagesNonRecursive()` and `acceptPathsNonRecursive()` are not.

```java
try (ScanResult scanResult = new ClassGraph().enableNonSystemModules().enableClasspath()
        .enableClassInfo()
        .acceptPackages("com.xyz.model", "com.xyz.controller")
        .rejectPackages("com.xyz.model.generated")
        .scan()) {
    // ...
}
```

`acceptPackages()` takes package names (`com.xyz.model`); `acceptPaths()` takes resource paths (`META-INF/config`). Both accept the same glob syntax, so `acceptPackages("com.xyz.*.model")` works. `acceptJars("mylib-*.jar")` and `acceptModules("com.xyz.*")` narrow the scan to whole classpath elements rather than to packages within them.

### Scan a jarfile that is not on the classpath

`enableClasspathEntries()` names the classpath entries to scan. No classloader is asked for them, so if it is the only `enable` method you call, nothing is read from the running JVM's own classloaders. Entries can be directories or jarfiles, and are given either as separate arguments or as one string separated by the platform path separator. Only a string passed on its own is split, so to add entries to a classpath string, chain a second call: `.enableClasspathEntries(classpath).enableClasspathEntries("/path/to/extra.jar")`.

```java
try (ScanResult scanResult = new ClassGraph()
        .enableClassInfo()
        .enableClasspathEntries("/path/to/library.jar", "/path/to/classes")
        .scan()) {
    // ...
}
```

To scan a jarfile nested inside another jarfile, name it with `!/`, to any depth: `enableClasspathEntries("/path/to/outer.jar!/BOOT-INF/lib/inner.jar")`.

Add `.enableClasspath()` alongside it to scan the running JVM's own classpath as well as the entries you named.

### Scan only the classpath elements you choose

Rather than replacing the classpath, you can filter the one ClassGraph found:

```java
try (ScanResult scanResult = new ClassGraph().enableNonSystemModules().enableClasspath()
        .enableClassInfo()
        .filterClasspathElements(path -> !path.contains("/.gradle/"))
        .scan()) {
    // ...
}
```

`filterClasspathElementsByURL()` does the same with the `URL` of each element, for filtering by protocol or host.

A filter is given every classpath element: those named directly, each jarfile of a wildcarded directory such as `lib/*`, and those that another element declares through its manifest's `Class-Path` or `Bundle-ClassPath` attribute or its lib dirs. A rejected element is not opened, so the elements that it declares are scanned only if an accepted element declares them too.

### Speed up a scan by turning things off

Each of these removes work from the scan. Turn off what your query does not need:

```java
ClassGraph classGraph = new ClassGraph()
        .enableClasspath()          // scan the classpath, but don't enable any module source
        .enableClassInfo()          // ... but not method, field or annotation info
        .acceptPackages("com.xyz")  // don't look outside your own code
        .disableJarScanning()       // only scan directory classpath entries
        .disableNestedJarScanning() // don't open jarfiles inside jarfiles
        .enableAnnotationInfo()     // read annotations ...
        .disableRuntimeInvisibleAnnotations(); // ... but only the runtime-visible ones
```

The cheapest thing you can do is not enable a source you do not need: with no module source enabled, no module is scanned, or even looked for. The JRE's own `lib` and `ext` jarfiles are skipped unless you call `enableSystemJars()`, and the system modules are skipped unless you call `enableSystemModules()`.

### Find out why a scan found nothing

The verbose log says which classpath elements were found, which were rejected and why, and which resources within them were accepted:

```java
try (ScanResult scanResult = new ClassGraph().verbose()
        .enableNonSystemModules().enableClasspath().enableClassInfo().scan()) {
    // The log is written to stderr when the scan finishes
}
```

By default the log is buffered and written in one piece at the end of the scan, so that the lines stay in tree order. If a scan hangs or crashes and you need to see how far it got, add `enableRealtimeLogging()`, which writes each line as it is produced. It says *when* the log is written rather than turning logging on, so it has to be called alongside `verbose()`, not instead of it.

### Scan on a thread pool you control

By default ClassGraph creates its own worker threads and shuts them down when the scan finishes. To scan on an executor you already have:

```java
ExecutorService executorService = Executors.newFixedThreadPool(4);
try (ScanResult scanResult = new ClassGraph().enableNonSystemModules().enableClasspath()
        .enableClassInfo().scan(executorService, 4)) {
    // ...
}
```

Any `ExecutorService` works. A worker task that it rejects (because its queue is full, or it has been shut down) or does not start in time is not an error: the calling thread and the workers that did start do that task's share of the work.

`scan(int numParallelTasks)` keeps ClassGraph's own thread pool but sets the number of parallel tasks. The value must be at least 1. The calling thread also participates, so the value is not necessarily the number of worker threads created.

## Finding classes

### Find every implementation of an interface

This finds implementations at any depth: classes that implement the interface, classes that implement a sub-interface of it, and subclasses of both.

```java
try (ScanResult scanResult = new ClassGraph().enableNonSystemModules().enableClasspath()
        .enableClassInfo().acceptPackages("com.xyz").scan()) {
    for (ClassInfo widgetClass : scanResult.getAllClassesImplementing("com.xyz.Widget")) {
        System.out.println(widgetClass.getName());
    }
}
```

Every relationship query has a `getAll...` form, which is the transitive closure, and a `getDirect...` form, which is only one step. `getClassesImplementing()` does not exist -- the name always says which of the two you are asking for.

### Find only the direct implementations

```java
ClassInfoList direct = scanResult.getDirectClassesImplementing("com.xyz.Widget");
```

The same pair exists for `getAllSubclasses()`/`getDirectSubclasses()`, `getAllSuperclasses()`, `getAllSuperinterfaces()`/`getDirectSuperinterfaces()`, `getAllSubinterfaces()`/`getDirectSubinterfaces()`, and `getAllAnnotationsOnClass()`/`getDirectAnnotationsOnClass()`.

### Find every subclass of a class

Either name the class as a string, or pass the `Class<?>` reference if you have one:

```java
ClassInfoList boxes = scanResult.getAllSubclasses(com.xyz.Box.class);
List<String> names = boxes.getNames();
```

`getNames()` is on every list of named things -- `ClassInfoList`, `MethodInfoList`, `FieldInfoList`, `AnnotationInfoList`, `PackageInfoList` and `ModuleInfoList`.

### Find every class annotated with an annotation

Annotation info has to be enabled before the scan for any of the annotation queries to return anything.

```java
try (ScanResult scanResult = new ClassGraph().enableNonSystemModules().enableClasspath()
        .enableClassInfo().enableAnnotationInfo().acceptPackages("com.xyz").scan()) {
    ClassInfoList routes = scanResult.getClassesWithAnnotation("com.xyz.Route");
}
```

This finds meta-annotated classes too: a class annotated with `@com.xyz.Rest`, where `@Rest` is itself annotated with `@Route`, is in the list. And if the annotation is annotated with `@Inherited`, subclasses of an annotated class are included, exactly as they would be at runtime: a subclass inherits an annotation written on a superclass only if that annotation is `@Inherited`, and that annotation's meta-annotations come with it only if they are `@Inherited` too. To ask only about the annotations written directly on a class, use `ClassInfo#getDirectAnnotations()` or `ScanResult#getDirectAnnotationsOnClass()`.

### Find classes with all, or any, of several annotations

```java
ClassInfoList both = scanResult.getClassesWithAllAnnotations("com.xyz.Route", "com.xyz.Secured");
ClassInfoList either = scanResult.getClassesWithAnyAnnotation("com.xyz.Route", "com.xyz.Rpc");
```

### Find every enum, or every record

```java
ClassInfoList enums = scanResult.getAllEnums();
ClassInfoList records = scanResult.getAllRecords();
```

`getAllStandardClasses()` returns the classes that are neither interfaces, annotations, enums nor records; `getAllInterfaces()` and `getAllAnnotations()` return those; `getAllClasses()` returns everything scanned.

### List the classes in a package

```java
PackageInfo packageInfo = scanResult.getPackageInfo("com.xyz.model");
if (packageInfo != null) {
    ClassInfoList inPackage = packageInfo.getClassInfo();            // just this package
    ClassInfoList inSubtree = packageInfo.getClassInfoRecursive();   // and its subpackages
}
```

`PackageInfo#getParent()` and `#getChildren()` walk the package tree, and `PackageInfo#getAllAnnotationInfo()` reads the annotations on a `package-info.java` file.

### Combine criteria with set operations

`ClassInfoList` has `union()`, `intersect()` and `exclude()`, which do what their names say:

```java
ClassInfoList checkedBoxes = scanResult.getAllSubclasses("com.xyz.Box")
        .intersect(scanResult.getClassesWithAnnotation("com.xyz.Checked"))
        .exclude(scanResult.getClassesWithAnnotation("com.xyz.Deprecated"));
```

### Combine criteria with a predicate

For anything set operations cannot express, filter the list:

```java
ClassInfoList concretePublicWidgets = scanResult.getAllClassesImplementing("com.xyz.Widget")
        .filter(ci -> ci.isPublic() && !ci.isAbstract() && !ci.isInterface()
                && ci.getName().endsWith("Widget"));
```

`ClassInfoList` also has ready-made narrowing methods: `getStandardClasses()`, `getInterfaces()`, `getAnnotations()`, `getEnums()`, `getRecords()`, `getImplementedInterfaces()` and `getAssignableTo(...)`.

### Load the classes you found

ClassGraph does not load classes -- it reads classfiles, and never runs any of the code it finds. Load a class yourself, with the classloader your application wants to use:

```java
for (ClassInfo classInfo : scanResult.getAllClassesImplementing("com.xyz.Widget")) {
    Class<?> cls = Class.forName(classInfo.getName(), /* initialize = */ true,
            Thread.currentThread().getContextClassLoader());
    Widget widget = (Widget) cls.getDeclaredConstructor().newInstance();
}
```

### Find plugin classes that can actually be instantiated

A plugin loader usually wants the concrete implementations that have a public no-argument constructor. Constructor info requires `enableMethodInfo()`.

```java
try (ScanResult scanResult = new ClassGraph().enableNonSystemModules().enableClasspath()
        .enableClassInfo().enableMethodInfo().acceptPackages("com.xyz.plugin").scan()) {
    ClassInfoList plugins = scanResult.getAllClassesImplementing("com.xyz.Plugin")
            .filter(ci -> !ci.isAbstract() && !ci.isInterfaceOrAnnotation()
                    // An inner class needs an enclosing instance to be constructed
                    && (!ci.isNestedClass() || ci.isStatic())
                    && !ci.getDeclaredConstructorInfo()
                            .filter(c -> c.isPublic() && c.getParameterInfo().isEmpty()).isEmpty());
}
```

### Find every class with a `main` method

```java
ClassInfoList mainClasses = scanResult.getAllClasses().filter(ci ->
        !ci.getDeclaredMethodInfo("main").filter(m -> m.isPublic() && m.isStatic()
                && m.getParameterInfo().size() == 1
                && m.getParameterInfo().get(0).getTypeDescriptor().toString()
                        .equals("java.lang.String[]")).isEmpty());
```

### Sort the results

Every list ClassGraph returns is unmodifiable, so sort a copy:

```java
List<ClassInfo> byName = new ArrayList<>(scanResult.getAllClasses());
Collections.sort(byName);   // ClassInfo, MethodInfo and FieldInfo are all Comparable
```

## Annotations

### Read the parameter values of an annotation

`getParameterValues()` includes the annotation's default values for any parameter that was not given explicitly; `getDeclaredParameterValues()` returns only what was written at the annotation site.

```java
for (ClassInfo classInfo : scanResult.getClassesWithAnnotation("com.xyz.Route")) {
    AnnotationInfo route = classInfo.getAllAnnotationInfo("com.xyz.Route");
    String path = (String) route.getParameterValues().getValue("path");
    System.out.println(classInfo.getName() + " -> " + path);
}
```

`AnnotationParameterValueList#getValue(String)` returns `null` if the annotation has no such parameter. Array-valued parameters come back as arrays of the corresponding type, e.g. `String[]`.

### Read a class-valued or enum-valued annotation parameter

A `Class<?>` parameter is returned as an `AnnotationClassRef`, and an enum constant as an `AnnotationEnumValue`, since reading either as a live object would mean loading the class.

```java
AnnotationInfo ann = classInfo.getAllAnnotationInfo("com.xyz.Handler");
Object handlerType = ann.getParameterValues().getValue("type");
if (handlerType instanceof AnnotationClassRef classRef) {
    String className = classRef.getName();               // e.g. "com.xyz.JsonHandler"
    ClassInfo referenced = classRef.getClassInfo();      // null if that class was not scanned
}
Object mode = ann.getParameterValues().getValue("mode");
if (mode instanceof AnnotationEnumValue enumValue) {
    String constantName = enumValue.getValueName();      // e.g. "STRICT"
    String enumClassName = enumValue.getClassName();     // e.g. "com.xyz.Mode"
}
```

### Read repeated annotations

A repeated annotation is stored in the classfile inside its container annotation. `getAllAnnotationInfoRepeatable()` unwraps the container for you and returns the individual annotations, in the order they were written. `getAllAnnotationInfo()` holds both the container annotation, as `getAnnotations()` does at runtime, and the individual annotations. Its annotations are sorted by name, so the container is not necessarily next to the annotations it holds.

```java
AnnotationInfoList routes = classInfo.getAllAnnotationInfoRepeatable("com.xyz.Route");
for (AnnotationInfo route : routes) {
    System.out.println(route.getParameterValues().getValue("path"));
}
```

### Find meta-annotated annotations

Annotations are classes, so the class graph covers annotations on annotations to any depth:

```java
// Every annotation annotated with @com.xyz.Marker, at any depth
ClassInfoList markedAnnotations = scanResult.getClassesWithAnnotation("com.xyz.Marker")
        .getAnnotations();

// Every annotation on com.xyz.Route, including meta-annotations
ClassInfoList metaAnnotations = scanResult.getAllAnnotationsOnClass("com.xyz.Route");
```

`getDirectAnnotationsOnClass()` returns only the annotations written directly on the class.

### Find the methods annotated with an annotation

`getClassesWithMethodAnnotation()` finds the classes; `getMethodInfoWithAnnotation()` finds the methods within one class. Both need `enableMethodInfo()` and `enableAnnotationInfo()`.

```java
try (ScanResult scanResult = new ClassGraph().enableNonSystemModules().enableClasspath()
        .enableClassInfo().enableMethodInfo().enableAnnotationInfo()
        .acceptPackages("com.xyz").scan()) {
    for (ClassInfo classInfo : scanResult.getClassesWithMethodAnnotation("com.xyz.Route")) {
        for (MethodInfo method : classInfo.getMethodInfoWithAnnotation("com.xyz.Route")) {
            AnnotationInfo route = method.getAllAnnotationInfo("com.xyz.Route");
            System.out.println(classInfo.getName() + "#" + method.getName()
                    + " -> " + route.getParameterValues().getValue("path"));
        }
    }
}
```

`getClassesWithMethodParameterAnnotation()` does the same for annotations on method parameters.

Both lists also hold the classes that inherit an annotated method that is not private: the subclasses of the class that declares it, and, if that class is an interface, the classes that implement it, their subclasses, and its subinterfaces. A static method of an interface is not inherited. `getMethodInfoWithAnnotation()` returns inherited methods too, so the loop above prints the method for these classes as well; `getDeclaredMethodInfoWithAnnotation()` returns only the methods the class declares itself.

### Find the fields annotated with an annotation

```java
try (ScanResult scanResult = new ClassGraph().enableNonSystemModules().enableClasspath()
        .enableClassInfo().enableFieldInfo().enableAnnotationInfo()
        .acceptPackages("com.xyz").scan()) {
    for (ClassInfo classInfo : scanResult.getClassesWithFieldAnnotation("com.xyz.Inject")) {
        for (FieldInfo field : classInfo.getFieldInfoWithAnnotation("com.xyz.Inject")) {
            System.out.println(field.getClassName() + "." + field.getName()
                    + " : " + field.getTypeSignatureOrTypeDescriptor());
        }
    }
}
```

As for methods, the list also holds the classes that inherit an annotated field that is not private, and `getFieldInfoWithAnnotation()` returns inherited fields too.

## Methods, fields and types

Everywhere below, the `getDeclared...` form returns only the members declared by the class itself, and the form without `Declared` also returns the members it inherits.

### List the methods of a class

```java
ClassInfo classInfo = scanResult.getClassInfo("com.xyz.Form");
if (classInfo != null) {
    for (MethodInfo method : classInfo.getDeclaredMethodInfo()) {
        System.out.println(method);         // e.g. "public void submit(java.lang.String)"
    }
}
```

`getDeclaredMethodAndConstructorInfo()` includes constructors, which `getDeclaredMethodInfo()` leaves out; `getDeclaredConstructorInfo()` returns only the constructors. Only public members are recorded unless you call `ignoreMethodVisibility()` or `ignoreFieldVisibility()` before scanning.

### Look up one method by name

```java
MethodInfoList submitOverloads = classInfo.getDeclaredMethodInfo("submit");
MethodInfo theOnlySubmit = classInfo.getDeclaredMethodInfo().getSingleMethod("submit");
```

`getSingleMethod()` returns `null` if there is no such method, and throws `IllegalArgumentException` if the name is overloaded.

### Read method parameter names and annotations

Parameter names are only present if the class was compiled with `-parameters`; otherwise `getName()` returns `null` and you have the index and the type.

```java
for (MethodParameterInfo param : method.getParameterInfo()) {
    System.out.println(param.getIndex() + ": " + param.getName()
            + " : " + param.getTypeSignatureOrTypeDescriptor()
            + " " + param.getAllAnnotationInfo().getNames());
}
```

### Read the constant value of a `static final` field

The constant initializer value of a `static final` field is stored in the classfile, and can be read without loading the class -- but it is not read unless you ask for it, since most scans do not need it.

```java
try (ScanResult scanResult = new ClassGraph().enableNonSystemModules().enableClasspath()
        .enableClassInfo().enableFieldInfo().enableStaticFinalFieldConstantInitializerValues()
        .acceptPackages("com.xyz").scan()) {
    for (FieldInfo field : scanResult.getClassInfo("com.xyz.Config").getDeclaredFieldInfo()) {
        Object value = field.getConstantInitializerValue();
        if (value != null) {
            System.out.println(field.getName() + " = " + value);
        }
    }
}
```

This only works for the primitive and `String` constants that the compiler inlines into the constant pool; a `static final` field initialized in a static block has no constant value in the classfile.

### List the constants of an enum

Enum constants are stored as fields, so this needs `enableFieldInfo()`, and throws `IllegalStateException` if the class is not an enum.

```java
ClassInfo mode = scanResult.getClassInfo("com.xyz.Mode");
for (FieldInfo constant : mode.getEnumConstants()) {
    System.out.println(constant.getName());
}
```

### Read the generic type arguments of a superclass

The generic signature says what `class StringBox extends Box<String>` was declared with, which the plain type descriptor does not.

```java
ClassTypeSignature sig = classInfo.getTypeSignature();
if (sig != null) {
    ClassRefTypeSignature superclassSig = sig.getSuperclassSignature();
    if (superclassSig != null) {
        System.out.println(superclassSig.getFullyQualifiedClassName()
                + " " + superclassSig.getTypeArguments());   // e.g. "com.xyz.Box [java.lang.String]"
    }
}
```

`getTypeSignature()` returns `null` for a class with no generic signature; `getTypeSignatureOrTypeDescriptor()` falls back to the type descriptor in that case, and is usually what you want. The same three methods exist on `MethodInfo`, `FieldInfo` and `MethodParameterInfo`.

### Find the methods that throw a given exception

```java
MethodInfoList throwers = classInfo.getDeclaredMethodInfo()
        .filter(m -> m.getThrownExceptionNames().contains("java.io.IOException"));
```

`getThrownExceptions()` returns the same list as `ClassInfo` objects, for the exception classes that were scanned.

### Find the classes whose name matches a pattern

There is no name-pattern query, because a predicate says it more clearly:

```java
Pattern pattern = Pattern.compile("^com\\.xyz\\..*Controller$");
ClassInfoList controllers = scanResult.getAllClasses()
        .filter(ci -> pattern.matcher(ci.getName()).matches());
```

To narrow the *scan* rather than the results, use `acceptClasses("com.xyz.*Controller")`, which takes the same glob syntax as the other accept criteria.

## Resources

A resource is any file found in an accepted package, including classfiles. Resources are recorded by every scan, whether or not class info is enabled.

A scan is not the only way to reach these files. The `classgraph-vfs` library reads the contents of a directory, a jarfile or a module directly, with no scanner and no classfile parsing at all -- see [Reading files without scanning](#reading-files-without-scanning).

### Find resources by file extension

```java
try (ScanResult scanResult = new ClassGraph().enableNonSystemModules().enableClasspath()
        .acceptPaths("META-INF/config").scan()) {
    for (Resource resource : scanResult.getResourcesWithExtension("xml")) {
        System.out.println(resource.getPath() + " in " + resource.getClasspathElementURI());
    }
}
```

`getResourcesWithLeafName("logback.xml")` matches on the filename alone, and `getResourcesWithPath("META-INF/config/cfg.xml")` on the whole path.

### Find resources by wildcard or regular expression

```java
ResourceList services = scanResult.getResourcesMatchingWildcard("META-INF/services/*");
ResourceList props = scanResult.getResourcesMatchingPattern(Pattern.compile(".*\\.properties$"));
```

### Read a resource as a string

`loadAsString()` reads the resource as UTF-8 and closes it for you.

```java
for (Resource resource : scanResult.getResourcesWithLeafName("app.properties")) {
    System.out.println(resource.loadAsString());
}
```

If you open a resource yourself, close it when you are finished: `open()` hands you an `InputStream` and `read()` a `CloseableByteBuffer`, and closing either of those, or the `Resource` itself, releases what was opened. `load()` and `loadAsString()` close the `Resource` for you, since they copy the content into a `byte[]` first. `Resource` is `AutoCloseable`, and so is `ResourceList`, which closes every resource in it.

### Read every matching resource in one pass

The `forEach...` methods open each resource, hand its content to your consumer, and close it again.

```java
scanResult.getResourcesWithExtension("json").forEachByteArray((resource, content) -> {
    System.out.println(resource.getPath() + ": " + content.length + " bytes");
});
```

There is a `forEachInputStream()` and a `forEachByteBuffer()` as well. Each of the three propagates `IOException`, and each has an `...IgnoringIOException()` variant that skips any resource that cannot be read.

### Copy resources out to a directory

```java
Path outputDir = Path.of("/tmp/extracted");
scanResult.getResourcesMatchingWildcard("static/**").forEachInputStream((resource, inputStream) -> {
    Path outputPath = outputDir.resolve(resource.getPath());
    Files.createDirectories(outputPath.getParent());
    Files.copy(inputStream, outputPath, StandardCopyOption.REPLACE_EXISTING);
});
```

### List resources without parsing any classfiles

A scan with no `enable...Info()` call parses no classfiles at all, and is much faster than one that does. This is the fastest way to ask what files are on the classpath:

```java
try (ScanResult scanResult = new ClassGraph().enableNonSystemModules().enableClasspath()
        .acceptPaths("templates").scan()) {
    List<String> paths = scanResult.getAllResources().getPaths();
}
```

`ResourceList#classFilesOnly()` and `#nonClassFilesOnly()` split a list by whether the path ends in `.class`.

### Read every `META-INF/services` registration

```java
try (ScanResult scanResult = new ClassGraph().enableNonSystemModules().enableClasspath()
        .acceptPaths("META-INF/services").scan()) {
    for (Resource resource : scanResult.getAllResources()) {
        String serviceInterface = resource.getPath().substring("META-INF/services/".length());
        System.out.println(serviceInterface + " <- " + resource.loadAsString());
    }
}
```

### Find resources that are defined more than once

Two jarfiles that both contain the same path is a common cause of "it works on my machine". Only the first is visible to a classloader; `findDuplicatePaths()` lists all of them.

```java
try (ScanResult scanResult = new ClassGraph().enableNonSystemModules().enableClasspath()
        .scan()) {
    for (Map.Entry<String, ResourceList> dup : scanResult.getAllResources().findDuplicatePaths()) {
        System.out.println(dup.getKey());
        for (Resource resource : dup.getValue()) {
            System.out.println("    " + resource.getClasspathElementURI());
        }
    }
}
```

Restrict this to duplicate class definitions with `scanResult.getAllResources().classFilesOnly().findDuplicatePaths()`.

### Hand a resource to a library that wants a URL

`Resource#getURL()` returns a URL that names the resource within its classpath element, including a `jar:` URL for a resource inside a jarfile.

```java
Resource resource = scanResult.getResourcesWithPath("META-INF/config/cfg.xml").get(0);
URL url = resource.getURL();
URI uri = resource.getURI();
```

A resource inside a *nested* jarfile gets a doubly-nested URL, `jar:file:/outer.jar!/lib/inner.jar!/com/xyz/cfg.xml`. ClassGraph can read it, but the JDK's own `jar:` URL handler cannot open it, so `url.openStream()` on one of these throws `FileNotFoundException` -- read the content through the `Resource` instead.

### Reach the virtual filesystem from a scanned resource

`Resource#getVfsEntry()` returns the [`VfsEntry`](https://github.com/classgraph/classgraph/wiki/Vfs-API#vfsentry) that the resource is read from -- the same one the scanner reads it through, so nothing is opened a second time. That gives a scanned file everything in the [`Vfs` API](https://github.com/classgraph/classgraph/wiki/Vfs-API) that `Resource` does not offer itself: reading it as a `ReadableByteChannel`, addressing it as a `java.nio.file.Path`, or asking how much space it takes up compressed.

```java
try (ScanResult scanResult = new ClassGraph().enableNonSystemModules().enableClasspath()
        .acceptPaths("templates").scan()) {
    for (Resource resource : scanResult.getAllResources()) {
        VfsEntry entry = resource.getVfsEntry();
        System.out.println(resource.getPath() + ": " + entry.getLength() + " bytes, "
                + entry.getCompressedSize() + " compressed");
    }
}
```

Closing the `ScanResult` closes the `Vfs` that its resources are read through, so a `VfsEntry` obtained this way stops working at the end of the `try` block, along with the `Resource` it came from.

## The classpath and the module path

The `classgraph-classpath` library finds the classpath and the module path on its own, without scanning anything. See the [Classpath API](https://github.com/classgraph/classgraph/wiki/Classpath-API).

### Get the classpath without scanning anything

`ClassGraph` can answer this without a scan, if you already depend on `classgraph`:

```java
ClassGraph classGraph = new ClassGraph().enableNonSystemModules().enableClasspath();
List<URI> uris = classGraph.getClasspathURIs();
List<File> files = classGraph.getClasspathFiles();
String classpath = classGraph.getClasspath();  // path-separator-delimited
```

`getClasspath()` lists only directories and jarfiles, since the path separator on Linux and macOS is also the URL scheme separator -- use `getClasspathURIs()` if the classpath might contain a URL, a package root or a nested jarfile.

If you do not need the scanner, depend on `classgraph-classpath` alone and use `ClasspathFinder`, which is where this work is done:

```java
try (Classpath classpath = new ClasspathFinder()
        .enableNonSystemModules().enableClasspath().find()) {
    for (String location : classpath.getLocations()) {
        System.out.println(location);
    }
}
```

### List the classpath entries and where they came from

A `ClasspathEntry` gives the location, the classloader that produced it, and the package roots within it (`WEB-INF/classes` for a Tomcat webapp classloader, for instance). Iterating the `Classpath` iterates its entries, in classpath order.

```java
try (Classpath classpath = new ClasspathFinder()
        .enableNonSystemModules().enableClasspath().find()) {
    for (ClasspathEntry entry : classpath) {
        System.out.println(entry.getLocation()
                + "  [" + entry.getClassLoaderName() + "]"
                + "  roots=" + entry.getPackageRootPrefixes());
    }
}
```

### Read the module path arguments the JVM was launched with

```java
try (Classpath classpath = new ClasspathFinder()
        .enableNonSystemModules().enableClasspath().find()) {
    ModulePathInfo info = classpath.getModulePathInfo();
    System.out.println(info.getModulePath());   // --module-path
    System.out.println(info.getAddModules());   // --add-modules
    System.out.println(info.getAddOpens());     // --add-opens
    for (ModuleReference module : classpath.getNonSystemModules()) {
        System.out.println(module.descriptor().name());
    }
}
```

`getModules()` returns every module, `getSystemModules()` only the JDK's own.

### Scan modules only, or the classpath only

Enable the source you want, and leave the other one out:

```java
ClassGraph modulesOnly = new ClassGraph().enableClassInfo()
        .enableNonSystemModules();
ClassGraph classpathOnly = new ClassGraph().enableClassInfo()
        .enableClasspath();
```

`acceptModules("com.xyz.*")` and `rejectModules("com.xyz.internal")` narrow the module path in the same way `acceptJars()` narrows the classpath. Accepting a module by name does not enable a module source: a module is only scanned if `enableSystemModules()` or `enableNonSystemModules()` was called too.

### Find which jarfile or module a class came from

```java
ClassInfo classInfo = scanResult.getClassInfo("com.xyz.Widget");
System.out.println(classInfo.getClasspathElementURI());   // jarfile, directory or module
System.out.println(classInfo.getClasspathElementFile());  // null unless the class is in a file or directory on disk
ModuleInfo moduleInfo = classInfo.getModuleInfo();        // null if its jarfile or directory has no module name
if (moduleInfo != null) {
    System.out.println(moduleInfo.getName() + " @ " + moduleInfo.getLocationURI());
}
System.out.println(classInfo.getResource().getURI());     // the classfile itself
```

### Check whether the classpath has changed since the scan

This compares the last modified time of every file the scan read, so it is far cheaper than scanning again -- useful for a cache that has to be rebuilt when a jarfile is replaced.

```java
if (scanResult.isClasspathContentsModifiedSinceScan()) {
    // ... rescan ...
}
```

### Scan the classpath of a classloader you built yourself

```java
URL[] urls = { URI.create("file:/path/to/library.jar").toURL() };
URLClassLoader classLoader = new URLClassLoader(urls);
try (ScanResult scanResult = new ClassGraph()
        .enableClassInfo()
        .enableClassLoaders(classLoader)
        .ignoreParentClassLoaders()
        .scan()) {
    // ...
}
```

`enableClassLoaders()` scans the classloaders you name and their parents, in place of the classloaders of the running application; add `.enableClasspath()` alongside it to scan both. A `URLClassLoader` created with `new URLClassLoader(urls)`, as above, has the application classloader as its parent, so `ignoreParentClassLoaders()` is what stops the search from walking up the classloader chain into the application's own classpath.

## Reading files without scanning

The `classgraph-vfs` library is a read-only virtual filesystem. It reads directories, jarfiles and modules through one interface, including jarfiles nested inside other jarfiles to any depth, without extracting anything to disk, and without any scanning. See the [Vfs API](https://github.com/classgraph/classgraph/wiki/Vfs-API).

### List what is in a directory, a jarfile or a module

```java
try (Vfs vfs = new Vfs()) {
    VfsRoot dir = vfs.open("/path/to/classes");
    VfsRoot jar = vfs.open("/path/to/library.jar");
    VfsRoot module = vfs.open(ModuleFinder.ofSystem().find("java.logging").orElseThrow());
    for (VfsRoot root : List.of(dir, jar, module)) {
        System.out.println(root + " (" + root.getClass().getSimpleName() + ")");
        for (VfsEntry entry : root) {
            System.out.println("  " + entry.getPathFromRoot() + " (" + entry.getLength() + " bytes)");
        }
    }
}
```

Nothing in that loop says which kind of storage it is reading: a root is `Iterable<VfsEntry>`, and iterating it lists files, not directories, and names them relative to the root, so the same code walks all three.

Closing the `Vfs` closes every root it opened, releases every file handle and memory mapping, and deletes any temporary file it had to spill. Nothing obtained from it is usable after that, with one exception: `entry.load()` returns a `byte[]` that is your own copy, and stays valid. A `VfsRoot` is `AutoCloseable` too: closing one early releases what that root holds, and closes the roots opened within it, while the `Vfs` and its other roots stay open -- for a long-lived `Vfs` that is done with one root.

### Read one entry out of a jarfile nested in another jarfile

```java
try (Vfs vfs = new Vfs()) {
    VfsRoot inner = vfs.open("/path/to/outer.jar!/BOOT-INF/lib/inner.jar");
    VfsEntry entry = inner.getEntry("com/xyz/Widget.class");
    if (entry != null) {
        byte[] classfile = entry.load();
    }
}
```

Opening the same path twice reads it once: the `Vfs` hands out the same `VfsRoot` to every caller, from any thread.

### Read the classes of a Spring Boot jarfile

If the last `!/` section names a directory rather than a jarfile, it is a **package root**: only the entries below it are reported, and the root is stripped from their names.

```java
try (Vfs vfs = new Vfs()) {
    VfsRoot classes = vfs.open("/path/to/app.jar!/BOOT-INF/classes");
    // An entry stored as "BOOT-INF/classes/com/xyz/Widget.class"
    // is reported as "com/xyz/Widget.class"
    VfsEntry widget = classes.getEntry("com/xyz/Widget.class");
}
```

### Read a jarfile from a URL, a stream, or memory

A `Vfs` opens a URL with any scheme the JVM has a handler for, including one the application registered itself -- see [custom URL schemes](https://github.com/classgraph/classgraph/wiki/Vfs-API#custom-url-schemes). The jarfile is downloaded to RAM, and spilled to a temporary file only if it is larger than the maximum buffered jar RAM size.

```java
try (Vfs vfs = new Vfs()) {
    VfsRoot root = vfs.open("https://example.com/library.jar");
    // ...
}
```

`new VfsSpec().denyURLScheme("https")` stops a scheme from being fetched over. The scanner starts out with `http`, `https`, `ftp` and `mailto` denied, since a classpath is not always something the caller wrote; `ClassGraph#allowURLScheme(String)` takes one back off that list, and `enableRemoteJarScanning()` allows `http` and `https` together.

To do the fetching yourself, or to read a jarfile that was never on a disk at all, hand over the stream or the bytes instead:

```java
try (Vfs vfs = new Vfs();
        InputStream inputStream = URI.create("https://example.com/library.jar").toURL().openStream()) {
    VfsRoot root = vfs.open(inputStream, "downloaded.jar");
    // ...
}
```

### Hand any of it to code that reads through java.nio.file

`root.asFileSystem()` returns a read-only `FileSystem`, so a library that takes a `Path` can read a jarfile nested inside another jarfile, a module, or a jarfile that only exists in RAM, without knowing that is what it has:

```java
try (Vfs vfs = new Vfs()) {
    VfsRoot root = vfs.open("/path/to/outer.jar!/BOOT-INF/lib/inner.jar");
    FileSystem fs = root.asFileSystem();
    byte[] classfile = Files.readAllBytes(fs.getPath("/com/xyz/Widget.class"));
}
```

The JDK's own zip filesystem provider cannot do any of those three: given `jar:file:/path/to/outer.jar!/BOOT-INF/lib/inner.jar` it keeps only the part before the first `!/` and silently opens `outer.jar` instead.

Code that names a filesystem by URI rather than by object can use the `cgvfs:` URL scheme, which `classgraph-vfs` registers through `ServiceLoader`, so nothing has to be installed:

```java
try (FileSystem fs = FileSystems.newFileSystem(
        URI.create("cgvfs:/path/to/outer.jar!/BOOT-INF/lib/inner.jar"), Map.of())) {
    byte[] classfile = Files.readAllBytes(fs.getPath("/com/xyz/Widget.class"));
}
```

Everything after `cgvfs:` is a path in the syntax `Vfs.open(String)` takes, including `cgvfs:jrt:/java.logging` for a module and `cgvfs:https://example.com/app.jar` for a jarfile at a URL. A filesystem opened this way owns the `Vfs` behind it, so closing it releases everything that `Vfs` took. See [the cgvfs: URL scheme](https://github.com/classgraph/classgraph/wiki/Vfs-API#the-cgvfs-url-scheme).

### List every resource on the classpath, without the scanner

`ClasspathFinder` finds the classpath entries and the module path, and the virtual filesystem reads whatever they turn out to be, so the two libraries together list and read the whole classpath with no classfile parsing at all -- and with a dependency on `classgraph-classpath` rather than on all of ClassGraph:

```java
try (Classpath classpath = new ClasspathFinder()
        .enableNonSystemModules().enableClasspath().find()) {
    Vfs vfs = classpath.getVfs();
    for (ClasspathEntry entry : classpath) {
        for (VfsEntry resource : entry.open(vfs)) {
            System.out.println(resource.getPath());
        }
    }
    for (ModuleReference module : classpath.getNonSystemModules()) {
        for (VfsEntry resource : vfs.open(module)) {
            System.out.println(resource.getPath());
        }
    }
}
```

There is no need to ask whether a classpath entry is a directory, a jarfile, a jarfile nested inside another jarfile, or something served over HTTP: `entry.open(vfs)` opens whichever it is, and `resource.getPath()` names the file the same way in every case. A classpath element served over a network scheme still has to be allowed with `new ClasspathFinder().enableClasspath().allowURLScheme("https")` before `find()`, or opening it throws `IOException`.

`entry.open(vfs)` opens the element in the form the classloader named it in -- a path string, a `File`, a `Path`, a `URL` or a `URI` -- rather than flattening it to `entry.getLocation()` and parsing that back. That is what lets it reach an element its location does not reliably name, such as a `Path` in a filesystem other than the default one, which is read through that filesystem whether or not its `toUri()` form resolves back to it. See [`ClasspathEntry`](https://github.com/classgraph/classgraph/wiki/Classpath-API#classpathentry) for the subclass per form.

`classpath.getVfs()` is the virtual filesystem that the classpath was found through -- the jarfiles' manifests were read through it, so they are still open and their central directories have already been parsed. Opening a `new Vfs()` here instead would read every jarfile on the classpath a second time. It is closed by `classpath.close()`, so nothing it hands out should escape the `try` block.

### Read from many threads at once

A `Vfs` and everything it hands out is safe to use from as many threads as you like, and entry lookups and entry reads take no locks at all, so reading gets faster with every thread you give it -- unlike `java.util.zip.ZipFile`, which serializes every call on the instance monitor. The way to make use of that is one `Callable` per entry on an executor, and a `get()` loop to join them at the end:

```java
try (Vfs vfs = new Vfs()) {
    VfsRoot root = vfs.open("/path/to/library.jar");
    ExecutorService executor = Executors.newFixedThreadPool(
            Runtime.getRuntime().availableProcessors());
    try {
        List<Future<String>> futures = new ArrayList<>();
        for (VfsEntry entry : root) {
            futures.add(executor.submit(() -> {
                MessageDigest digest = MessageDigest.getInstance("SHA-256");
                try (CloseableByteBuffer content = entry.read()) {
                    digest.update(content.getByteBuffer());
                }
                return entry.getPathFromRoot() + "  " + HexFormat.of().formatHex(digest.digest());
            }));
        }
        // Join here, inside the block, while the Vfs is still open
        for (Future<String> future : futures) {
            System.out.println(future.get());
        }
    } finally {
        executor.shutdown();
    }
}
```

The join does more than collect the results: it has to be inside the try-with-resources block. Closing the `Vfs` releases the file handles and memory mappings that the tasks read through, so a task that is still running at that point fails. How it fails depends on how it reads:

* through an `InputStream` or a channel, it gets an `IOException`;
* through a `Path` read that had not started yet, it gets a `ClosedFileSystemException`;
* through a `ByteBuffer` it was handed directly, as above, it gets an `IllegalStateException` from the buffer itself, since nothing sits between a raw `ByteBuffer` and your code to translate the failure. This only happens on Windows, where files are memory-mapped; on other platforms the buffer is a copy.

So do not let a task outlive the close. Nothing else has to be closed: a `VfsRoot` can be closed early, but closing the `Vfs` closes every root, and the tasks share the one root the loop opened. A task must also not return anything that points back into the `Vfs`, which is why the digest above is computed in the task, rather than the buffer being passed back. The exception is a `byte[]` from `entry.load()`, which is your own copy and stays valid after the close.

Every task shares the one `Vfs`, and should: two threads that open the same path get the same `VfsRoot`, and only one of them does the work of reading it, so a `Vfs` per thread would read the same jarfile once per thread. `Future#get()` wraps whatever a task threw in an `ExecutionException`, so an unreadable entry surfaces there rather than on the thread that read it.

To read a whole classpath, put one task per classpath entry instead, and let each one open its own root:

```java
try (Classpath classpath = new ClasspathFinder()
        .enableNonSystemModules().enableClasspath().find()) {
    Vfs vfs = classpath.getVfs();
    ExecutorService executor = Executors.newFixedThreadPool(
            Runtime.getRuntime().availableProcessors());
    try {
        List<Future<Integer>> futures = new ArrayList<>();
        for (ClasspathEntry entry : classpath) {
            futures.add(executor.submit(() -> entry.open(vfs).getEntries().size()));
        }
        int total = 0;
        for (Future<Integer> future : futures) {
            total += future.get();
        }
        System.out.println(total + " files on the classpath");
    } finally {
        executor.shutdown();
    }
}
```

That is the shape of ClassGraph's own scan: one work unit per classpath element, all of them reading through one shared `Vfs`. To run a scan on an executor you already have, see [Scan on a thread pool you control](#scan-on-a-thread-pool-you-control).

## Dependencies and diagrams

### List what a class depends on

Inter-class dependencies are the classes named anywhere in a class's constant pool, signatures and annotations. They have to be enabled before the scan.

```java
try (ScanResult scanResult = new ClassGraph().enableNonSystemModules().enableClasspath()
        .enableClassInfo().enableInterClassDependencies().acceptPackages("com.xyz").scan()) {
    ClassInfoList dependencies = scanResult.getClassInfo("com.xyz.Widget").getClassDependencies();
    Map<ClassInfo, ClassInfoList> allDependencies = scanResult.getClassDependencyMap();
}
```

Classes outside the accepted packages are only included if you also call `enableExternalClasses()`.

### List what depends on a class

```java
Map<ClassInfo, ClassInfoList> reverse = scanResult.getReverseClassDependencyMap();
ClassInfoList dependents = reverse.get(scanResult.getClassInfo("com.xyz.Widget"));
```

### Draw a class graph

`classgraph-viz` writes a GraphViz `.dot` file, which `dot -Tsvg` turns into a diagram. See the [GraphViz API](https://github.com/classgraph/classgraph/wiki/GraphViz-API).

```java
try (ScanResult scanResult = new ClassGraph().enableNonSystemModules().enableClasspath()
        .enableClassInfo().enableFieldInfo().enableMethodInfo().enableAnnotationInfo()
        .acceptPackages("com.xyz").scan()) {
    // The class hierarchy, with fields, methods and annotations
    GraphVizDotFile.write(scanResult, scanResult.getAllClasses(), Path.of("classgraph.dot"));

    // Just the boxes and the edges between them
    String dot = GraphVizDotFile.generate(scanResult, scanResult.getAllClasses(),
            new GraphVizDotFileOptions()
                    .hideFields().hideMethods().hideAnnotations()
                    .setLayoutSize(20f, 12f));
}
```

`generateFromInterClassDependencies()` and `writeFromInterClassDependencies()` draw the dependency graph instead of the class hierarchy, and need `enableInterClassDependencies()`.
