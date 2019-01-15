See also the [ClassGraph API overview](https://github.com/classgraph/classgraph/wiki/ClassGraph-API).

### Contents

* [`ScanResult`](#scanresult)
* [`ScanResult` lifecycle](#scanresult-lifecycle)

## `ScanResult`

The `.scan()` method produces a `ScanResult`, which can be queried for either classes or resources (or both). A `ScanResult` holds all the [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/API:-ClassInfo#classinfo) objects and [`Resource`](https://github.com/classgraph/classgraph/wiki/API:-Resource#resource) objects found during a scan.

* **Classes:** (N.B. call `.enableClassInfo()` before `.scan()`, and call `.ignoreClassVisibility()` if you want to scan non-public classes.)
  * **Querying for a specific named class:**
    * **`.getClassInfo(String className)`** returns the [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/API:-ClassInfo#classinfo) object for the named class, or returns null if the named class was not found during the scan.
  * **Querying for all classes of a given type:** These methods return a [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/API:-ClassInfo#classinfolist) of [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/API:-ClassInfo#classinfo) objects representing the classes.
    > 💡 A [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/API:-ClassInfo#classinfolist) can be further filtered by calling `.filter(ClassInfoFilter)`.
    * **`.getAllClasses()`** returns a list of all classes found during the scan.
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
* **Resources:** These methods return a [`ResourceList`](https://github.com/classgraph/classgraph/wiki/API:-Resource#resourcelist) consisting of [`Resource`](https://github.com/classgraph/classgraph/wiki/API:-Resource#resource) objects for all the relevant file resources found in whitelisted paths or packages during the scan.
  > 💡 A [`ResourceList`](https://github.com/classgraph/classgraph/wiki/API:-Resource#resourcelist) can be further filtered by calling `.filter(ResourceFilter)`.
  * **`.getAllResources()`** returns a list of all resources (including both classfiles an non-classfiles) found in whitelisted packages during the scan.
  * **`.getResourcesWithPath(String resourcePath)`** returns a list of all resources with the given path (e.g. `"META-INF/config/config.xml"`) in whitelisted paths or packages.
  * **`.getResourcesWithPathIgnoringWhitelist(String resourcePath)`** returns a list of all resources with the given path (e.g. `"META-INF/config/config.xml"`) in any classpath element, ignoring path or package whitelist criteria (i.e. will return resources whether or not they are whitelisted, as long as they are not blacklisted).
  * **`.getResourcesWithLeafName(String leafName)`** returns a list of all resources with the given leafname (e.g. `"config.xml"`) in whitelisted paths or packages.
  * **`.getResourcesWithExtension(String extension)`** returns a list of all resources with the given extension (e.g. `"xml"`) in whitelisted paths or packages.
  * **`.getResourcesMatchingPattern(Pattern pattern)`** returns a list of all resources with paths matching the given pattern in whitelisted paths or packages.
* **Serialization to JSON / deserialization from JSON:** A `ScanResult` can also be serialized/deserialized for build-time scanning or annotation processing, e.g. for providing Android compatibility, since ClassGraph cannot read Dalvik classfiles. (Note though that if all you need is a list of classes that satisfy certain criteria, it is much more efficient to just store the list of class names of matching classes to a file, rather than the entire serialized `ScanResult`.) The serialized JSON can also be used for debugging, to quickly examine what ClassGraph found through the scan.
  * **`scanResult.toJSON([int indentWidth])`** serializes the `ScanResult` to JSON.
  * **`ScanResult.fromJSON(String jsonStr)`** deserializes from a JSON string, returning a `ScanResult`.
* **Classpath resolution:** You can obtain a list of all the classpath elements that were scanned. (N.B. these same four methods are defined in both [`ClassGraph`](#classgraph) and `ScanResult`, except that the [`ClassGraph`](#classgraph) versions do not extract nested jarfiles, but the `ScanResult` versions do return URLs/files for nested jars, if any nested jars were extracted during classpath scanning.)
  * **`.getClasspath()`**, returns the classpath as a path `String` separated by `File.pathSeparatorChar`.
  * **`.getClasspathFiles()`**, returns the classpath as a `List<File>`.
  * **`.getClasspathURLs()`**, returns the classpath as a `List<URL>`.
  * **`.getModules()`**, returns the module path as a `List<ModuleRef>` of [`ModuleRef`](https://github.com/classgraph/classgraph/wiki/API:-ModuleRef#moduleref) objects.
* **Freeing resources:**
  * **`.close()`** manually frees all resources used by the `ScanResult`, including deleting any temporary files created by unzipping nested jars. If you don't manually close the `ScanResult`, then these resources will be freed/deleted by a shutdown hook.
    > 🛑 Make sure you call `ScanResult#close()` when you have finished with the `ScanResult`, or allocate the `ScanResult` in a try-with-resources block -- see [`ScanResult` lifecycle](https://github.com/classgraph/classgraph/wiki/API:-ScanResult#scanresult-lifecycle) below.

## `ScanResult` lifecycle

A `ScanResult`instance holds references to some temporary resources that need to be cleaned up once the `ScanResult` is no longer needed, including:

* temporary files on disk (for the case where "inner jars", or jars-within-jars, must be extracted to a temporary file so that they can be unzipped and scanned -- these are kept on disk after the scan has completed in case you need to load classes using `ClassInfo#loadClass()` or similar);
* file descriptors for `InputStreams` obtained from `Resource` objects that were not properly closed by calling `Resource#close()`;
* memory-mapped `ByteBuffer` or `FileChannel` instances obtained from `Resource` objects that were not properly unmapped by calling `Resource#close()`;
* module references for any modules that were opened for reading during the scan.

`ScanResult` defines a shutdown hook to free up these resources on JVM shutdown. However, relying on the shutdown hook can be problematic, for example if you kill a running program in the Eclipse debugger [shutdown hooks are not run](https://bugs.eclipse.org/bugs/show_bug.cgi?id=38016), and shutdown hooks are also not run if the JVM crashes. If shutdown hooks are not run, file descriptors will be freed by the operating system on JVM process exit, but temporary files will not be deleted by the OS until the next reboot. Therefore, it's better to not rely on the shutdown hook. Instead, `ScanResult#close()` should be manually called as soon as the results of the scan are no longer needed, by explicitly calling `ScanResult#close()`, ideally by assigning the `ScanResult` in a try-with-resources block or equivalent:

#### Java:

```java
try (ScanResult scanResult = new ClassGraph().scan()) {
    // Use scanResult here
}
```

#### Kotlin:

```kotlin
new ClassGraph().scan().use { scanResult ->
    // Use scanResult here
}
```

#### Groovy:

```groovy
new ClassGraph().scan().withCloseable { scanResult ->
    // Use scanResult here
}
```

#### Scala:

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

### The effect of calling `ScanResult#close()`

Calling `ScanResult#close()` performs the following steps:

1. Any `InputStream` instances opened on `Resource` objects are closed, any mapped `FileChannel` / `ByteBuffer` instances are released, and any open module references are closed;
2. Any temporary files that were created by unzipping nested jars from within jars or by downloading jars from http(s) classpath elements are deleted;
3. The closed `ScanResult` is removed from the list of unclosed `ScanResult` objects that are scheduled for cleanup by the shutdown hook;
4. The `ScanResult` is marked as closed, so any further calls to its methods (other than `close()` itself, which is idempotent) will throw an `IllegalArgumentException`.
    > 🛑 **Important:** This also applies to methods in other objects obtained from the `ScanResult` that call back into `ScanResult` -- notably `ClassInfo#loadClass()` and `ClassInfoList#loadClasses()` will also throw `IllegalArgumentException` after `ScanResult#close()`.
