See also the [ClassGraph API overview](https://github.com/classgraph/classgraph/wiki/ClassGraph-API).

### Contents

* [`ScanResult`](#scanresult)
* [`ScanResult` lifecycle](#scanresult-lifecycle)
* [Disabling shutdown hook](#disabling-shutdown-hook)

## `ScanResult`

The `.scan()` method produces a `ScanResult`, which can be queried for either classes or resources (or both).

  > 🛑 Make sure you call `ScanResult#close()` when you have finished with the `ScanResult`, or allocate the `ScanResult` in a try-with-resources block -- see [`ScanResult` lifecycle](https://github.com/classgraph/classgraph/wiki/API:-ScanResult#scanresult-lifecycle) below.

```java
try (ScanResult scanResult = new ClassGraph().enableAllInfo().scan()) {
    // ...
}
```

 A `ScanResult` holds all the [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/API:-ClassInfo#classinfo) objects and [`Resource`](https://github.com/classgraph/classgraph/wiki/API:-Resource#resource) objects found during a scan:

* **Classes:** (N.B. call `.enableClassInfo()` before `.scan()`, and call `.ignoreClassVisibility()` if you want to scan non-public classes.)
  * **Querying for a specific named class:**
    * **`.getClassInfo(String className)`** returns the [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/API:-ClassInfo#classinfo) object for the named class, or returns null if the named class was not found during the scan.
  * **Querying for all classes of a given type:** Except where indicated, these methods return a [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/API:-ClassInfo#classinfolist) of [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/API:-ClassInfo#classinfo) objects representing the classes.
    > 💡 A [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/API:-ClassInfo#classinfolist) can be further filtered by calling `.filter(ClassInfoFilter)`.
    * **`.getAllClasses()`** returns a list of all classes, interfaces and annotations found during the scan.
    * **`.getAllClassesAsMap()`** returns a `Map<String, ClassInfo>` from class name to [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/API:-ClassInfo#classinfo) for all classes, interfaces and annotations found during the scan.
    * **`.getAllStandardClasses()`** returns a list of all standard classes (non-annotation, non-interface classes).
    * **`.getAllAnnotations()`** returns a list of all annotations.
    * **`.getAllInterfaces()`** returns a list of all non-annotation interfaces. (Annotations are interfaces, and can be implemented.)
    * **`.getAllInterfacesAndAnnotations()`** returns a list of all interfaces and annotations (i.e. everything that can be implemented.)
  * **Querying for all classes related to a named class:** These methods look up the named class by calling `getClassInfo(className)`, then if the result is non-null, call the corresponding method in the resulting [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/API:-ClassInfo#classinfo), returning a [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/API:-ClassInfo#classinfolist), or the empty list if no results.
    > 🛑 **IMPORTANT:** It is usually a bad idea to use the name of a `Class<?>` reference as a query criterion, e.g. by calling `scanResult.getSubclasses(MySuperclass.class.getName())`. The reason is that any use of a `Class<?>` reference causes the class to be loaded, and it is possible to end up in a situation where the query class (here `MySuperclass`) is loaded by the context classloader, but the classes returned by `ClassInfo#loadClass()` may be loaded by a different classloader. This can lead to a `ClassCastException`, where a class can't be cast to its own superclass. It is best to only ever refer to classes using constant literal class name strings, and do 100% of classloading through ClassGraph methods like `ClassInfo#loadClass()`. (Yes, using constant literal class name strings will prevent IDE refactoring from updating these class names, but it will save you from trouble in the long run.)
    * **`.getSubclasses(String className)`** returns a list of classes that extend the named class.
    * **`.getSuperclasses(String className)`** returns a list of superclasses of the named class.
    * **`.getInterfaces(String className)`** returns a list of interfaces implemented by the named class or by one of its superclasses, if this is a standard class, or the superinterfaces extended by this interface, if this is an interface.
    * **`.getClassesImplementing(String className)`** returns a list of classes that implement (or have superclasses that implement) the named interface (or one of its subinterfaces).
    * **`.getClassesWithAnnotation(String className)`** returns a list of classes with the named class annotation or meta-annotation. 
    * **`.getAnnotationsOnClass(String className)`** returns a list of annotations on the named class. (N.B. call `.enableAnnotationInfo()` before `.scan()`, and call `.ignoreClassVisibility()` if you want to scan non-public annotations.)
    * **`.getClassesWithMethodAnnotation(String className)`** returns a list of classes that have a method with an annotation of the named type. (N.B. call `.enableAnnotationInfo()` and `.enableMethodInfo()` before `.scan()`, and call `.ignoreClassVisibility()` and/or `.ignoreMethodVisibility()` if you want to scan non-public annotations and/or non-public methods.)
    * **`.getClassesWithFieldAnnotation(String className)`** returns a list of classes that have a field with an annotation of the named type. (N.B. call `.enableAnnotationInfo()` and `.enableFieldInfo()` before `.scan()`, and call `.ignoreClassVisibility()` and/or `.ignoreFieldVisibility()` if you want to scan non-public annotations and/or non-public fields.)
* **Finding all inter-class dependencies:** The following methods enable you to find dependencies between classes, by looking for class references in superclasses, interfaces, methods, fields, annotations, local variables, intermediate values within a method's code, concrete type parameters, etc.
  > 💡 Call `ClassGraph ClassGraph#enableInterClassDependencies()` before `#scan()` to enable the following methods; you can also call `ClassGraph#enableExternalClasses()` if you want non-whitelisted classes in the results.

  > 💡 See also `ClassInfo#getClassDependencies()` and `ClassInfoList#generateGraphVizDotFileFromClassDependencies()`.
  * **`ScanResult#getClassDependencyMap()`** returns a `Map<ClassInfo, ClassInfoList>` mapping a class to the classes it depends upon.
  * **`ScanResult#getReverseClassDependencyMap()`** returns a `Map<ClassInfo, ClassInfoList>` mapping a class to the classes that depend upon it.
* **Packages:**
  * **`.getPackageInfo()`** returns a [`PackageInfoList`](https://github.com/classgraph/classgraph/wiki/API:-PackageInfo#packageinfolist) of [`PackageInfo`](https://github.com/classgraph/classgraph/wiki/API:-PackageInfo#packageinfo) objects for all packages found while scanning.
  * **`.getPackageInfo(String packageName)`** returns the [`PackageInfo`](https://github.com/classgraph/classgraph/wiki/API:-PackageInfo#packageinfo) object for the named package, or null if the package was not found.
* **Modules:**
  * **`.getModuleInfo()`** returns a [`ModuleInfoList`](https://github.com/classgraph/classgraph/wiki/API:-ModuleInfo#moduleinfolist) of [`ModuleInfo`](https://github.com/classgraph/classgraph/wiki/API:-ModuleInfo#moduleinfo) objects for all modules found while scanning.
  * **`.getModuleInfo(String moduleName)`** returns the [`ModuleInfo`](https://github.com/classgraph/classgraph/wiki/API:-ModuleInfo#moduleinfo) object for the named module, or null if the module was not found.
* **Resources:** Except where indicated, these methods return a [`ResourceList`](https://github.com/classgraph/classgraph/wiki/API:-Resource#resourcelist) consisting of [`Resource`](https://github.com/classgraph/classgraph/wiki/API:-Resource#resource) objects for all the relevant file resources found in whitelisted paths or packages during the scan.
  > 💡 A [`ResourceList`](https://github.com/classgraph/classgraph/wiki/API:-Resource#resourcelist) can be further filtered by calling `.filter(ResourceFilter)`.
  * **`.getAllResources()`** returns a list of all [`Resource`](https://github.com/classgraph/classgraph/wiki/API:-Resource#resource) objects (including both classfiles an non-classfiles) found in whitelisted packages during the scan.
  * **`.getAllResourcesAsMap()`** returns a `Map<String, ResourceList>` mapping from a resource path to [`Resource`](https://github.com/classgraph/classgraph/wiki/API:-Resource#resource) for all resources (classfiles and non-classfiles) found in whitelisted packages during the scan. There can be more that one resource with a given path, if multiple classpath or module path elements contain resources with the same path.
  * **`.getResourcesWithPath(String resourcePath)`** returns a list of all resources with the given path (e.g. `"META-INF/config/config.xml"`) in whitelisted paths or packages.
  * **`.getResourcesWithPathIgnoringWhitelist(String resourcePath)`** returns a list of all resources with the given path (e.g. `"META-INF/config/config.xml"`) in any classpath element, ignoring path or package whitelist criteria (i.e. will return resources whether or not they are whitelisted, as long as they are not blacklisted).
  * **`.getResourcesWithLeafName(String leafName)`** returns a list of all resources with the given leafname (e.g. `"config.xml"`) in whitelisted paths or packages.
  * **`.getResourcesWithExtension(String extension)`** returns a list of all resources with the given extension (e.g. `"xml"`) in whitelisted paths or packages.
  * **`.getResourcesMatchingPattern(Pattern pattern)`** returns a list of all resources with paths matching the given pattern in whitelisted paths or packages.
* **Serialization to JSON / deserialization from JSON:** A `ScanResult` can also be serialized/deserialized for build-time scanning or annotation processing, e.g. for providing Android compatibility, since ClassGraph cannot read Dalvik classfiles. (Note though that if all you need is a list of classes that satisfy certain criteria, it is much more efficient to just store the list of class names of matching classes to a file, rather than the entire serialized `ScanResult`.) The serialized JSON can also be used for debugging, to quickly examine what ClassGraph found through the scan.
  * **`scanResult.toJSON([int indentWidth])`** serializes the `ScanResult` to JSON.
  * **`ScanResult.fromJSON(String jsonStr)`** deserializes from a JSON string, returning a `ScanResult`.
* **Classpath resolution:** You can obtain a list of all the classpath elements that were scanned. (N.B. these same four methods are defined in both [`ClassGraph`](#classgraph) and `ScanResult`, except that the [`ClassGraph`](#classgraph) versions do not extract nested jarfiles, but the `ScanResult` versions do return URLs/files for nested jars, if any nested jars were extracted during classpath scanning.)
  * **`.getClasspath()`**, returns the classpath as a path `String` separated by `File.pathSeparatorChar`. Returns only the base file of each classpath entry (i.e. will not include compound URLs with package roots within a jar, or nested jars within jars, since the URL scheme separator char and the path separator char are both `:` on Linux and Mac OS X).
  * **`.getClasspathFiles()`**, returns classpath entries as a `List<File>`. Returns only the base file of each classpath entry (i.e. will not include compound URLs with package roots within a jar, or nested jars within jars).
  * **`.getClasspathURIs()`**, returns classpath entries and modules as a `List<URI>`.
  * **`.getClasspathURLs()`**, returns classpath as a `List<URL>`. Will not include `jrt:` URIs for system modules or modules obtained from a jlink'd runtime image, since `URL` does not support the `jrt:` scheme.
  * **`.getModules()`**, returns all visible modules as a `List<ModuleRef>` of [`ModuleRef`](https://github.com/classgraph/classgraph/wiki/API:-ModuleRef#moduleref) objects (which is a JDK 7/8-compatible wrapper for JPMS' `ModuleReference`).
  * **`.getModulePathInfo()`** returns information about the module path, as specified on the commandline using with `--module-path`, `--add-modules, `--patch-module, `--add-exports`, `--add-opens`, and `--add-reads`, and as also found in `Add-Exports` and `Add-Opens` entries found in manifest files during scanning, as a [`ModulePathInfo`](https://github.com/classgraph/classgraph/wiki/API:-ModuleInfo#modulepathinfo) object.
* **Freeing resources:**
  * **`.close()`** manually frees all resources used by the `ScanResult`, including deleting any temporary files created by unzipping nested jars. If you don't manually close the `ScanResult`, then these resources will be freed/deleted by a shutdown hook.

## `ScanResult` lifecycle

**Important:** The `ScanResult` should be assigned in a try-with-resources block or equivalent to free resources allocated during the scan as soon as they are no longer needed (including closing or unmapping open or mapped files, deleting any temporary files that had to be created to read nested jars, closing module references, and freeing memory).
  > 🛑 After the `ScanResult` is closed, any further calls to its methods will throw an `IllegalArgumentException`. This also applies to many methods in other objects obtained from the `ScanResult`, such as `ClassInfo`, `FieldInfo`, `MethodInfo`, etc. -- so make sure you extract all the information you need from the `ScanResult` within the try-with-resources block, and store it in your own data structures, rather than keeping references to objects provided by ClassGraph outside the try-with-resources block.

#### try-with-resources in Java:

```java
try (ScanResult scanResult = new ClassGraph().scan()) {
    // Use scanResult here
}
```

#### `.use { ... }` in Kotlin:

```kotlin
new ClassGraph().scan().use { scanResult ->
    // Use scanResult here
}
```

#### `.withCloseable { ... }` in Groovy:

```groovy
new ClassGraph().scan().withCloseable { scanResult ->
    // Use scanResult here
}
```

#### `finally` block in Scala:

[Scala does not yet have try-with-resources.](https://contributors.scala-lang.org/t/adding-try-with-resource-to-scala/1641) You will need to close the `ScanResult` in a `finally` block. It is best to put `val scanResult = ...` inside a block too, so that the reference is not still visible after the `finally` block is executed.

```scala
{
  val scanResult = new ClassGraph().scan()
  try {
      // Use scanResult here
  } finally {
      scanResult.close()
  }
}
```

## Disabling the shutdown hook

In order to ensure resources are properly closed and unmapped before JVM shutdown, ClassGraph adds a shutdown hook to the JVM to close any remaining unclosed `ScanResult` instances. However, for some runtimes, this could lead to a reference to a container's classloader being held after the container is destroyed, causing a classloader reference leak.

Therefore, ClassGraph allows the shutdown hook to be disabled by calling `ClassGraph.disableShutdownHook()` before the first call to the `ClassGraph` constructor. You can then manually call `ScanResult.closeAll()` when the container that loaded the ClassGraph classes is destroyed, in order to close and unmap any unclosed resources.

Note that this assumes that the lifetime of the classloader is the same as the lifetime of the container, in particular that the classloader that loaded the `ScanResult` class is not shared between two containers with different lifecycles (otherwise one container could close `ScanResult` instances in the other container by calling `ScanResult.closeAll()`).

ClassGraph automatically disables the shutdown hook and registers a listener to call `ScanResult.closeAll()` for both servlet containers and for Spring applications, so for those runtime environments, classloader leaks are already prevented.