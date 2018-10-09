See also the [ClassGraph API overview](https://github.com/classgraph/classgraph/wiki/ClassGraph-API).

### Contents

* [`ScanResult`](#scanresult)
* [`ScanResult` lifecycle](#scanresult-lifecycle)

## `ScanResult`

The `.scan()` method produces a `ScanResult`, which can be queried for either classes or resources (or both). A `ScanResult` holds all the [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/API:-ClassInfo#classinfo) objects and [`Resource`](https://github.com/classgraph/classgraph/wiki/API:-Resource#resource) objects found during a scan.

* **Querying classes:** (N.B. call `.enableClassInfo()` before `.scan()`, and call `.ignoreClassVisibility()` if you want to scan non-public classes.)
  * **Querying for a specific named class:**
    * **`.getClassInfo(String className)`** fetches the [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/API:-ClassInfo#classinfo) object for the named class, or returns null if the named class was not found during the scan.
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
* **Querying resources:** These methods return a [`ResourceList`](https://github.com/classgraph/classgraph/wiki/API:-Resource#resourcelist) consisting of [`Resource`](https://github.com/classgraph/classgraph/wiki/API:-Resource#resource) objects for all the relevant file resources found in whitelisted paths or packages during the scan.
  > 💡 A [`ResourceList`](https://github.com/classgraph/classgraph/wiki/API:-Resource#resourcelist) can be further filtered by calling `.filter(ResourceFilter)`.
  * **`.getAllResources()`** returns a list of all resources (including both classfiles an non-classfiles) found in whitelisted packages during the scan.
  * **`.getResourcesWithPath(String resourcePath)`** returns a list of all resources with the given path (e.g. `"META-INF/config/config.xml"`) in whitelisted paths or packages.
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
  * **`.close()`** manually frees all resources used by the `ScanResult`, including deleting any temporary files created by unzipping nested jars. If you don't manually close the `ScanResult`, then these resources will be freed/deleted by `ScanResult#finalize()` (or as a final option, by a shutdown hook). This can lead to long GC pauses.
    > 🛑 If you do not want to suffer unpredictably long GC pauses, make sure you call `ScanResult#close()` when you have finished with the `ScanResult`. See also [`ScanResult` lifecycle](https://github.com/classgraph/classgraph/wiki/API:-ScanResult#scanresult-lifecycle) below.

## `ScanResult` lifecycle

`ScanResult` holds references to some temporary resources that need to be cleaned up once the `ScanResult` is no longer needed, including temporary files (for the case where "inner jars", or jars-within-jars, must be extracted to a temporary file so that they can be unzipped and scanned), and also `Resource` objects that may need to be closed to free up file handles or to release direct-mapped `ByteBuffer`s or `FileChannel`s. To prevent resource leaks, `ScanResult` objects call their own `close()` method in a finalizer method (which is run when the `ScanResult` is garbage collected), and they also register a shutdown hook so that `close()` is called on JVM shutdown.

To prevent the `ScanResult` reference holding temporary resources longer than needed, and also to prevent resources being freed while they are still needed (e.g. to prevent temporary files from being removed while you still need to load classes from those temporary files), you should explicitly manage the lifecycle of the `ScanResult` instance. You need to hold a `ScanResult` reference as long as you still need to use the `ScanResult` (so that it is not garbage collected), and you should call the `close()` method right before the `ScanResult` instance goes out of scope.

The best way to manage the `ScanResult` lifecycle is therefore with a "try-with-resources" block or equivalent:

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

🛑 **Important:** Once you close a `ScanResult`, any attempts to call its methods will throw an exception, and calling methods on objects originally obtained from the `ScanResult` (such as objects of type `Resource`, `ClassInfo`, `MethodInfo`, `MethodParameterInfo`, `FieldInfo`, `AnnotationInfo` etc.) will have undefined behavior, or may throw an exception. In particular, classloading (via `ClassInfo#loadClass()`, `ClassInfoList#loadClasses()`, etc.) will probably fail.

Closing the `ScanResult` as soon as you no longer needed it will also minimize the amount of time that temporary files are kept on disk, which, compared to waiting for shutdown hooks to run, will reduce the chance that temporary files will accumulate in your temporary directory if you stop the running program in a debugger (at least in the case of Eclipse, [shutdown hooks are not run when you stop a running program](https://bugs.eclipse.org/bugs/show_bug.cgi?id=38016)).

However, you can keep a `ScanResult` open as long as you need access to any `ClassInfo` objects or `Resource` objects, *including for the lifetime of your program*, as long as you're not running a potentially unlimited number of subsequent scans while keeping references to results of all previous scans (which would cause memory consumption to grow without bound).

### Consequences of failing to manage the `ScanResult` lifecycle

Failing to correctly manage the `ScanResult` lifecycle can cause at least the following issues:

1. It is possible for `ScanResult` to be freed anytime after the last direct reference to the `ScanResult` is used. For example, if you call
    ```java
    var classes = new ClassGraph().enableClassInfo().scan().getAllClasses().loadClasses();
    ```
    then after the call to `.getAllClasses()`, the `ScanResult` reference returned by `.scan()` is no longer needed, so the finalizer can be called anytime, including immediately. This can cause temporary file to be removed, disabling classloading, and `.loadClasses()` can or will fail. It is especially true that garbage collection will happen immediately after last usage of an object if you have enabled escape analysis via the JVM option `-XX:+DoEscapeAnalysis`.
2. If you leave it up to the garbage collector to call the `ScanResult` finalizer in the finalizer thread, garbage collection pauses can take longer than expected as objects are "woken up" in preparation for finalization.
3. If you forget to close `Resource` objects, you will leak file descriptors and/or memory-mapped buffer allocations. Properly calling `ScanResult#close()` or using the `ScanResult` in a try-with-resources block or equivalent will ensure these are properly closed when they are no longer needed.

### The cleanup steps performed by `ScanResult#close()`

1. Any `InputStream` instances opened on `Resource` objects are closed, and any mapped `FileChannel` / `ByteBuffer` instances are released;
2. References to `ClassInfo` and `Resource` objects (and things they reference) are dropped from the `ScanResult`, to enable garbage collection;
3. Any temporary files that were created by unzipping nested jars from within jars or by downloading jars from http(s) classpath elements are deleted (this will cause any future calls to `ClassInfo#loadClass()` and related methods to fail for nested jars that were extracted to temporary files);
4. The closed `ScanResult` is removed from the list of unclosed `ScanResult` objects that are scheduled for cleanup by the shutdown hook.