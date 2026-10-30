See also the [ClassGraph API overview](https://github.com/classgraph/classgraph/wiki/ClassGraph-API).

### Contents

* [`ScanResult`](#scanresult)
* [`ScanResult` lifecycle](#scanresult-lifecycle)
* [Closing all `ScanResult` instances](#closing-all-scanresult-instances)

## `ScanResult`

The `.scan()` method produces a `ScanResult`, which can be queried for either classes or resources (or both).

  > 🛑 Make sure you call `ScanResult#close()` when you have finished with the `ScanResult`, or allocate the `ScanResult` in a try-with-resources block -- see [`ScanResult` lifecycle](https://github.com/classgraph/classgraph/wiki/ScanResult-API#scanresult-lifecycle) below.

```java
try (ScanResult scanResult = new ClassGraph().enableNonSystemModules().enableClasspath()
        .enableClassInfo().scan()) {
    // ...
}
```

A `ScanResult` holds all the [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfo) objects and [`Resource`](https://github.com/classgraph/classgraph/wiki/Resource-API#resource) objects found during a scan:

* **Classes:** These need `.enableClassInfo()` before `.scan()`, and `.ignoreClassVisibility()` as well if you want non-public classes. The methods that involve annotations, including `.getAllAnnotations()` and `.getAllInterfacesAndAnnotations()`, also need `.enableAnnotationInfo()`.
  > 💡 Methods whose name begins with `getAll...` return the whole transitive closure of a relationship (all subclasses, all superinterfaces, and so on), and include annotations reached indirectly, as meta-annotations or as `@Inherited` annotations on a superclass. The corresponding `getDirect...` methods return only the classes or annotations one step away.
  * **Querying for a specific named class:**
    * **`.getClassInfo(String className)`** returns the [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfo) object for the named class, or returns null if there is none. There is a `ClassInfo` object for each class found in the accepted packages, and also for each external class, which is a class outside them that the scan came across (see [`ClassGraph#enableExternalClasses()`](https://github.com/classgraph/classgraph/wiki/ClassGraph-Constructor-API#configuring-the-classgraph-instance) for which classes these are, including, if `ClassGraph#enableInterClassDependencies()` was called, every class that a class the scan read refers to). A class that was rejected is returned too, if it is in the class graph. So unlike `.getAllClasses()`, this can return an external class even if `ClassGraph#enableExternalClasses()` was not called, and `ClassInfo#isExternalClass()` then returns true.
  * **Querying for all classes of a given type:** Except where indicated, these methods return a [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfolist) of [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfo) objects representing the classes.
    > 💡 A [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfolist) can be further filtered by calling `.filter(Predicate<ClassInfo>)`.
    * **`.getAllClasses()`** returns a list of all classes, interfaces and annotations found during the scan.
    * **`.getAllClassesAsMap()`** returns a `Map<String, ClassInfo>` from class name to [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfo) for all classes, interfaces and annotations found during the scan, sorted by class name. It holds the same classes as `.getAllClasses()`.
    * **`.getAllStandardClasses()`** returns a list of all standard classes (non-annotation, non-interface classes).
    * **`.getAllAnnotations()`** returns a list of all annotations.
    * **`.getAllInterfaces()`** returns a list of all non-annotation interfaces. (Annotations are interfaces, and can be implemented.)
    * **`.getAllInterfacesAndAnnotations()`** returns a list of all interfaces and annotations (i.e. everything that can be implemented.)
    * **`.getAllEnums()`** returns a list of all `Enum` classes.
    * **`.getAllRecords()`** returns a list of all `record` types.
  * **Querying for all classes related to a named class:** These methods look up the named class by calling `getClassInfo(className)`, then if the result is non-null, call the corresponding method in the resulting [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfo), returning a [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfolist), or the empty list if no results. Each takes either the class name as a `String`, or a `Class<?>` reference.

    > ⚠️ As in [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfo), none of these queries returns an external class unless `ClassGraph#enableExternalClasses()` was called before the scan -- including the ones that look upwards, such as `.getAllSuperclasses(...)`. The class graph is still completed through the external classes, so an accepted class reachable only through one is still found.
    * **`.getAllSubclasses(String className | Class<?> superclassRef)`** returns a list of classes that extend the given superclass, transitively. **`.getDirectSubclasses(...)`** returns only the classes that extend it directly.
    * **`.getAllSuperclasses(String className | Class<?> subclassRef)`** returns a list of the superclasses of the given class, transitively.
    * **`.getAllSuperinterfaces(String className | Class<?> classRef)`** returns a list of the interfaces implemented by the given class or by one of its superclasses, if this is a standard class, or the superinterfaces extended by this interface, if the class is an interface. **`.getDirectSuperinterfaces(...)`** returns only the interfaces one step up.
    * **`.getAllClassesImplementing(String interfaceName | Class<?> interfaceRef)`** returns a list of classes that implement (or have superclasses that implement) the given interface (or one of its subinterfaces). The returned list also includes the transitive subinterfaces of the interface, since an interface that extends the interface is a subtype of it -- call `.getInterfaces()` or `.getStandardClasses()` on the returned `ClassInfoList` to separate the two. **`.getDirectClassesImplementing(...)`** returns only the classes that name the interface directly in their `implements` clause, and the interfaces that name it in their `extends` clause.
    * **`.getAllSubinterfaces(String interfaceName | Class<?> interfaceRef)`** returns a list of the transitive subinterfaces of the given interface, i.e. the interfaces that extend it, and the interfaces that extend those. (This is the interface-hierarchy equivalent of `.getAllSubclasses()`, which only traverses the superclass hierarchy.) **`.getDirectSubinterfaces(...)`** returns only the interfaces that extend it directly.
    * **`.getClassesWithAnnotation(String annotationClassName | Class<? extends Annotation> annotationClassRef)`** returns a list of classes with the given class annotation or meta-annotation.
    * **`.getClassesWithAnyAnnotation(String... annotationClassNames | Class<? extends Annotation>... annotationClassRefs)`** returns a list of classes with any of the given class annotations or meta-annotations (uses an OR operator).
    * **`.getClassesWithAllAnnotations(String... annotationClassNames | Class<? extends Annotation>... annotationClassRefs)`** returns a list of classes with all of the given class annotations or meta-annotations (uses an AND operator).
    * **`.getAllAnnotationsOnClass(String className | Class<?> classRef)`** returns a list of the annotations on the named class, including meta-annotations and `@Inherited` annotations from its superclasses. **`.getDirectAnnotationsOnClass(...)`** returns only the annotations written on the class itself. Needs `.enableAnnotationInfo()`, and `.ignoreClassVisibility()` as well for non-public annotations.
    * **`.getClassesWithMethodAnnotation(String annotationClassName | Class<? extends Annotation> annotationClassRef)`** returns a list of classes that have a method with an annotation of the given type, and their subclasses if the method is non-private, even when the class that declares the method is external or rejected. If the method is declared by an interface, the classes that implement the interface, their subclasses, and its subinterfaces are added too, unless the method is private or static. Needs `.enableAnnotationInfo()` and `.enableMethodInfo()`, and `.ignoreClassVisibility()` or `.ignoreMethodVisibility()` as well for non-public annotations or methods.
    * **`.getClassesWithMethodParameterAnnotation(String paramAnnotationClassName | Class<? extends Annotation> paramAnnotationClassRef)`** returns a list of classes that have a method with a method parameter annotation of the given type, and their subclasses if the method is non-private, even when the class that declares the method is external or rejected. If the method is declared by an interface, the classes that implement the interface, their subclasses, and its subinterfaces are added too, unless the method is private or static. Needs `.enableAnnotationInfo()` and `.enableMethodInfo()`, and `.ignoreClassVisibility()` or `.ignoreMethodVisibility()` as well for non-public annotations or methods.
    * **`.getClassesWithFieldAnnotation(String annotationClassName | Class<? extends Annotation> annotationClassRef)`** returns a list of classes that have a field with an annotation of the given type, and their subclasses if the field is non-private, even when the class that declares the field is external or rejected. If the field is declared by an interface, the classes that implement the interface, their subclasses, and its subinterfaces are added too. Needs `.enableAnnotationInfo()` and `.enableFieldInfo()`, and `.ignoreClassVisibility()` or `.ignoreFieldVisibility()` as well for non-public annotations or fields.
* **Finding all inter-class dependencies:** The following methods enable you to find dependencies between classes, by looking for class references in superclasses, interfaces, methods, fields, annotations, local variables, intermediate values within a method's code, concrete type parameters, etc.
  > 💡 Call `ClassGraph#enableInterClassDependencies()` before `#scan()` to enable the following methods; you can also call `ClassGraph#enableExternalClasses()` if you want non-accepted classes in the results. A rejected class is never in the results.

  > 💡 See also `ClassInfo#getClassDependencies()`, and [`GraphVizDotFile#writeFromInterClassDependencies()`](https://github.com/classgraph/classgraph/wiki/GraphViz-API) in the `classgraph-viz` library.
  * **`.getClassDependencyMap()`** returns a `Map<ClassInfo, ClassInfoList>` mapping a class to the classes it depends upon, sorted by class name.
  * **`.getReverseClassDependencyMap()`** returns a `Map<ClassInfo, ClassInfoList>` mapping a class to the classes that depend upon it, sorted by class name.
* **Packages:**
  * **`.getPackageInfo()`** returns a [`PackageInfoList`](https://github.com/classgraph/classgraph/wiki/PackageInfo-API#packageinfolist) of [`PackageInfo`](https://github.com/classgraph/classgraph/wiki/PackageInfo-API#packageinfo) objects for all packages found while scanning.
  * **`.getPackageInfo(String packageName)`** returns the [`PackageInfo`](https://github.com/classgraph/classgraph/wiki/PackageInfo-API#packageinfo) object for the named package, or null if the package was not found.
* **Modules:**
  * **`.getModuleInfo()`** returns a [`ModuleInfoList`](https://github.com/classgraph/classgraph/wiki/ModuleInfo-API#moduleinfolist) of [`ModuleInfo`](https://github.com/classgraph/classgraph/wiki/ModuleInfo-API#moduleinfo) objects for all modules found while scanning, sorted by module name. There is one `ModuleInfo` for each classpath element that holds a module, so if two classpath elements have the same module name (e.g. `foo-1.0.jar` and `foo-2.0.jar`), the name is listed twice, in scan order.
  * **`.getModuleInfo(String moduleName)`** returns the [`ModuleInfo`](https://github.com/classgraph/classgraph/wiki/ModuleInfo-API#moduleinfo) object for the named module, or null if the module was not found. If more than one module has the name, the first one in scan order is returned, as the module system would resolve it; modules on the module path come before the traditional classpath in the scan order.
* **Resources:** Except where indicated, these methods return a [`ResourceList`](https://github.com/classgraph/classgraph/wiki/Resource-API#resourcelist) consisting of [`Resource`](https://github.com/classgraph/classgraph/wiki/Resource-API#resource) objects for all the relevant file resources found in accepted paths or packages during the scan.
  > 💡 A [`ResourceList`](https://github.com/classgraph/classgraph/wiki/Resource-API#resourcelist) can be further filtered by calling `.filter(Predicate<Resource>)`.
  * **`.getAllResources()`** returns a list of all [`Resource`](https://github.com/classgraph/classgraph/wiki/Resource-API#resource) objects (including both classfiles and non-classfiles) found in accepted packages during the scan.
  * **`.getAllResourcesAsMap()`** returns a `Map<String, ResourceList>` mapping from a resource path to [`Resource`](https://github.com/classgraph/classgraph/wiki/Resource-API#resource) for all resources (classfiles and non-classfiles) found in accepted packages during the scan, sorted by resource path. There can be more than one resource with a given path, if multiple classpath or module path elements contain resources with the same path. The keys are exactly the strings returned by `Resource#getPath()`, and `Map#get()` does not normalize the path you pass it, so use `.getResourcesWithPath()` to look up a path written in another form. The same map is returned on every call.
  * **`.getResourcesWithPath(String resourcePath)`** returns a list of all resources with the given path (e.g. `"META-INF/config/config.xml"`) in accepted paths or packages.
  * **`.getResourcesWithPathIgnoringAccept(String resourcePath)`** returns a list of all resources with the given path (e.g. `"META-INF/config/config.xml"`) in any classpath element, ignoring path or package accept criteria (i.e. will return resources whether or not they are accepted, as long as they are not rejected). A path that the scan skips whatever the accept criteria are is not found: a path in a multi-release versioned section that the scan ignores, and a path within a directory that is also on the classpath as a classpath element of its own, whose files are found by their path relative to that classpath element instead. Each call returns new `Resource` objects, separate from the ones `.getAllResources()` and `.getResourcesWithPath()` return, so a resource found here can be opened while the accepted resource with the same path is open. Close each one when you are done with it.
    > 💡 Both of these methods normalize the path you pass them, as [`ResourceList#get(String)`](https://github.com/classgraph/classgraph/wiki/Resource-API#resourcelist) does. `getResourcesWithPath` then matches it exactly, including the case of every character, against the paths the scan found. `getResourcesWithPathIgnoringAccept` looks the path up in each classpath element: a jarfile or module matches it exactly, and a directory matches it the way its filesystem does, so on Windows and macOS a path whose case differs from the name the file is stored under finds the file, and the resource's `getPath()` is the path you asked for.
  * **`.getResourcesWithLeafName(String leafName)`** returns a list of all resources with the given leafname (e.g. `"config.xml"`) in accepted paths or packages.
  * **`.getResourcesWithExtension(String extension)`** returns a list of all resources with the given extension (e.g. `"xml"`) in accepted paths or packages.
  * **`.getResourcesMatchingWildcard(String wildcardString)`** returns a list of all resources with paths matching the given wildcard string (which may contain globs) in accepted paths or packages. The syntax is `*` to match zero or more of any character other than `/`, `**` (which must form a complete path segment) to match zero or more whole path segments, and `?` to match exactly one character other than `/`; any other character is matched literally. For example, `"META-INF/**/*.properties"` matches both `META-INF/a.properties` and `META-INF/services/a.properties`. This is the same glob syntax as the accept and reject criteria use. An `IllegalArgumentException` is thrown if `**` does not form a complete path segment.
  * **`.getResourcesMatchingPattern(Pattern pattern)`** returns a list of all resources with paths matching the given pattern in accepted paths or packages.
* **Classpath resolution:** You can obtain a list of all the classpath elements that were scanned. The same methods are defined on [`ClassGraph`](https://github.com/classgraph/classgraph/wiki/ClassGraph-Constructor-API#starting-the-scan). The `ClassGraph` versions find the same classpath elements without scanning them, except that `ClassGraph#getClasspathFiles()` and `ClassGraph#getClasspath()` leave out a jarfile that was downloaded from a URL into a temporary file, since that file is deleted before they return.
  * **`.getClasspath()`** returns the classpath as a `String` separated by `File.pathSeparatorChar`. It returns only the base file of each classpath entry, leaving out package roots within a jar and nested jars within jars, since on Linux and macOS the URL scheme separator and the path separator are both `:`.
  * **`.getClasspathFiles()`** returns the classpath entries as a `List<File>`. It returns only the base file of each classpath entry, leaving out package roots within a jar and nested jars within jars. A classpath element that has no `File`, in the cases listed for [`Resource#getClasspathElementFile()`](https://github.com/classgraph/classgraph/wiki/Resource-API), is left out, but `.getClasspathURIs()` lists it if it has a location URI. A jarfile downloaded from a URL into a temporary file is listed by that file, which is deleted when the `ScanResult` is closed.
  * **`.getClasspathURIs()`** returns the classpath entries and modules as a `List<URI>`.
  * **`.getClasspathURLs()`** returns the classpath entries and modules as a `List<URL>`, including `jrt:` URLs for system modules and for modules in a jlink'd runtime image.
  * **`.getModuleReferences()`** returns the modules that were scanned, as a `List<ModuleReference>`. A module that was only read from to complete the class graph above an accepted class is not listed.
  * **`.getModulePathInfo()`** returns an immutable snapshot of the module-path switches with which the JVM was launched: `--module-path`, `--add-modules`, `--patch-module`, `--add-exports`, `--add-opens` and `--add-reads`, as a [`ModulePathInfo`](https://github.com/classgraph/classgraph/wiki/Classpath-API#modulepathinfo) object. This is the same instance that `ModulePathInfo.current()` returns.
* **Detecting changes to the classpath since the scan:**
  * **`.isClasspathContentsModifiedSinceScan()`** re-checks the timestamps of the files and jarfiles encountered during the scan, and returns true if any of them has changed. It does not perform a full scan, so it cannot detect a directory that has newly come to match the accept criteria -- only a full scan will find those.
  * **`.getClasspathContentsLastModifiedMillis()`** returns the maximum last-modified timestamp of any accepted file, directory or jarfile encountered during the scan, re-read at the time of the call. Timestamps in the future are ignored, since they cannot be real. It only re-reads what the scan found, so it cannot tell whether the classpath itself has changed, or modules have been added or removed, since the scan.
* **Finding out what was enabled for the scan:** **`.isClassInfoEnabled()`**, **`.isFieldInfoEnabled()`**, **`.isMethodInfoEnabled()`**, **`.isAnnotationInfoEnabled()`**, **`.isInterClassDependenciesEnabled()`**, **`.isExternalClassesEnabled()`**, **`.isFieldVisibilityIgnored()`** and **`.isMethodVisibilityIgnored()`** report the settings the `ScanResult` was produced with. Library code that is handed a `ScanResult` can use these to check that it has the information it needs, rather than catching an `IllegalStateException`.
* **Freeing resources:**
  * **`.close()`** frees all resources used by the `ScanResult`: it releases the memory it holds, closes the jarfiles that were opened and unmaps the files that were memory-mapped, and deletes any temporary files that jars were extracted or downloaded to. Nothing else releases these, so a program that scans without closing its `ScanResult`s holds its jarfiles and memory mappings open until it exits, and leaves the temporary files behind after it exits. A `CloseableByteBuffer` from `resource.read()` that you have not closed is closed by this too, so that nothing you left open can hold a file mapped past the close -- which matters because Windows refuses to overwrite a mapped file, and some versions of Windows refuse to delete one. A raw `ByteBuffer` reference taken out of such a wrapper beforehand is not revoked by the close, and reading through one afterward is undefined; see [`.read()`](https://github.com/classgraph/classgraph/wiki/Resource-API#resource). A stream from `resource.open()` that you have not closed is closed too, which releases the file handle it holds.
  * **`.isClosed()`** returns true once the `ScanResult` has been closed.

## `ScanResult` lifecycle

**Assign the `ScanResult` in a try-with-resources block**, or the equivalent in your language, so that what the scan allocated is freed as soon as you are done with it: open files are closed, mapped files unmapped, temporary files for nested jars deleted, module references closed, and memory freed.
  > 🛑 Once the `ScanResult` is closed, calling any of its methods throws `IllegalStateException`, and so do many methods of the objects obtained from it, such as `ClassInfo`, `FieldInfo` and `MethodInfo`. Copy what you need into your own data structures inside the try-with-resources block, rather than keeping references to ClassGraph's objects after it.

#### try-with-resources in Java:

```java
try (ScanResult scanResult = new ClassGraph().enableNonSystemModules().enableClasspath()
        .scan()) {
    // Use scanResult here
}
```

#### `.use { ... }` in Kotlin:

```kotlin
ClassGraph().enableNonSystemModules().enableClasspath().scan().use { scanResult ->
    // Use scanResult here
}
```

#### `.withCloseable { ... }` in Groovy:

```groovy
new ClassGraph().enableNonSystemModules().enableClasspath().scan().withCloseable { scanResult ->
    // Use scanResult here
}
```

#### `Using.resource` in Scala:

```scala
Using.resource(new ClassGraph().enableNonSystemModules().enableClasspath().scan()) { scanResult =>
  // Use scanResult here
}
```

`scala.util.Using` was added in Scala 2.13. On an older Scala, close the `ScanResult` in a `finally` block, and put `val scanResult = ...` inside a block of its own, so that the reference is out of scope once the `finally` block has run:

```scala
{
  val scanResult = new ClassGraph().enableNonSystemModules().enableClasspath().scan()
  try {
      // Use scanResult here
  } finally {
      scanResult.close()
  }
}
```

## Closing all `ScanResult` instances

The static method `ScanResult.closeAll()` closes every `ScanResult` that is still open. In a container, you can call it when your application is unloaded, so that nothing is leaked.

Since it is static, it closes every open `ScanResult` created through the same copy of the ClassGraph classes. If two applications running at the same time load ClassGraph through the same classloader, one application's call closes the other's `ScanResult`s while they are still in use.
