This documentation is for Version 4 of **ClassGraph** (formerly **FastClasspathScanner**). [See here](https://github.com/classgraph/classgraph/wiki/Porting-FastClasspathScanner-code-to-ClassGraph) for information on porting FastClasspathScanner v3 code to the ClassGraph v4 API, and for info on how to obtain the older FastClasspathScanner version 3 documentation.

When ClassGraph scans the classpath or module path, it produces [`ClassInfo`](#classinfo), [`MethodInfo`](#methodinfo), [`FieldInfo`](#fieldinfo) and [`AnnotationInfo`](#annotationinfo) objects for any classfiles that are scanned. These wrapper objects store information about class metadata and class relationships, without requiring the classes to be loaded. ClassGraph reads the classfile bytecode format directly in order to create these information objects.

ClassGraph also produces [`Resource`](#resource) objects for all resource files that are found during the scan. These can be used to open or load resource files from the classpath.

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

## Contents

* [General usage pattern](#general-usage-pattern)
* [Configuring the `ClassGraph` instance](#configuring-the-classgraph-instance)
* [Starting the scan](#starting-the-scan)
* [Processing the result of the scan](#processing-the-result-of-the-scan)
  * [`ScanResult`](#scanresult)
    * (The scan result class. Use the `ScanResult` object to obtain references to [`ClassInfo`](#classinfo) or [`Resource`](#resource) objects.)
  * [`ScanResult` lifecycle](#scanresult-lifecycle)
* [**Class scan results**](#class-scan-results)
  * [Classes](#classes)
    * [`ClassInfo`](#classinfo)
      * (The class metadata class. Use `ClassInfo` objects to obtain references to [`AnnotationInfo`](#annotationinfo), [`MethodInfo`](#methodinfo), [`MethodParameterInfo`](#methodparameterinfo) or [`FieldInfo`](#fieldinfo) objects.)
    * [`ClassInfoList`](#classinfolist)
  * [Methods](#methods)
    * [`MethodInfo`](#methodinfo)
      * (The method metadata class. Use `MethodInfo` objects to obtain references to [`MethodParameterInfo`](#methodparameterinfo) objects, and/or [`AnnotationInfo`](#annotationinfo) objects for method annotations.)
    * [`MethodParameterInfo`](#methodparameterinfo)
      * (The method parameter metadata class. Use `MethodParameterInfo` objects to obtain references to [`AnnotationInfo`](#annotationinfo) objects for method parameter annotations.)
    * [`MethodInfoList`](#methodinfolist)
  * [Fields](#fields)
    * [`FieldInfo`](#fieldinfo)
      * (The field metadata class. Use `FieldInfo` objects to obtain references to [`AnnotationInfo`](#annotationinfo) objects for field annotations.)
    * [`FieldInfoList`](#fieldinfolist)
  * [Annotations](#annotations)
    * [`AnnotationInfo`](#annotationinfo)
      * (The annotation metadata class. Use `AnnotationInfo` objects to obtain references to [`AnnotationParameterValue`](#annotationparametervalue) objects for parameter values for specific annotation instances.)
    * [`MethodInfoList`](#methodinfolist)
    * [`AnnotationParameterValue`](#annotationparametervalue)
    * [`AnnotationEnumValue`](#annotationenumvalue)
    * [`AnnotationClassRef`](#annotationclassref)
    * [`AnnotationInfoList`](#annotationinfolist)
  * [Type signatures](#type-signatures)
    * [`TypeSignature`](#typesignature)
    * [`ReferenceTypeSignature`](#referencetypesignature)
    * [`ClassRefOrTypeVariableSignature`](#classrefortypevariablesignature)
    * [`ClassTypeSignature`](#classtypesignature)
    * [`ClassRefTypeSignature`](#classreftypesignature)
    * [`TypeArgument`](#typeargument)
    * [`TypeVariableSignature`](#typevariablesignature)
    * [`TypeParameter`](#typeparameter)
    * [`ArrayTypeSignature`](#arraytypesignature)
    * [`BaseTypeSignature`](#basetypesignature)
    * [`MethodTypeSignature`](#methodtypesignature)
* [**Resource scan results**](#resource-scan-results)
  * [`Resource`](#resource)
    * (The main metadata class for resource files encountered in whitelisted packages or paths during a scan.)
  * [`ResourceList`](#resourcelist)
* [Advanced](#advanced)
  * [Advanced `ClassGraph` configuration options](#advanced-classgraph-configuration-options)
  * [Reading modules directly](#reading-modules-directly)
    * [`ModuleRef`](#moduleref)
    * [`ModuleReaderProxy`](#modulereaderproxy)

# General usage pattern

1. **Create a new `ClassGraph()` instance**, and configure it for scanning:
    * Optionally call `.verbose()` to enable verbose logging to stderr.
    * Enable classfile scanning, if you want to scan classes -- in the simplest case, call `.enableAllInfo()` to enable the scanning of classes, methods, fields, and annotations.
    * Call `.whitelistPackages(String... packages)` to whitelist specific packages to scan, or `.whitelistPaths(String... paths)` if you only want to scan resources and not classes. If you don't call either of these methods, then all packages or paths will be scanned.
2. **Perform the scan, by calling `.scan()`**, to produce a [`ScanResult`](#scanresult) object.
    > 💡 The `ScanResult` should be assigned in a try-with-resources block in Java, or used inside a `.use {...}` block in Kotlin, or used inside a `.withCloseable {...}` block in Groovy, or closed in a `finally` block in Scala. This causes the resources associated with the `ScanResult` (including any temporary files created by unzipping inner jars) to be freed/deleted once the `ScanResult` is no longer needed. (See example usage on the [code examples](https://github.com/classgraph/classgraph/wiki/Code-examples) page.) See also [`ScanResult` lifecycle](#scanresult-lifecycle) below.
3. **Query the [`ScanResult`](#scanresult) object:** (the [`ScanResult`](#scanresult) object can be queried repeatedly without re-running the scan)
    * [**For class scan results:**](#class-scan-results) Call methods such as `.getAllClasses()`, `.getAllInterfaces()` etc. to get [`ClassInfoList`](#classinfolist) lists of [`ClassInfo`](#classinfo) objects for classes of interest
      * Query the [`ClassInfo`](#classinfo) objects for class properties or class relationships of interest.
        * Call `ClassInfo#getMethodInfo()` to get info on the methods of the class as a [`MethodInfoList`](#methodinfolist) of [`MethodInfo`](#methodinfo) objects.
          * Call `MethodInfo#getMethodParameterInfo()` to get info on the parameters of a method as an array of [`MethodParameterInfo`](#methodparameterinfo) objects, one per parameter.
          * Call `MethodInfo#getAnnotationInfo()` to get the annotations on a method as an [`AnnotationInfoList`](#annotationinfolist) of [`AnnotationInfo`](#annotationinfo) objects.
        * Call `ClassInfo#getFieldInfo()` to get info on the fields of a class as a [`FieldInfoList`](#fieldinfolist) of [`FieldInfo`](#fieldinfo) objects.
          * Call `FieldInfo#getAnnotationInfo()` to the annotations on a field as an [`AnnotationInfoList`](#annotationinfolist) of [`AnnotationInfo`](#annotationinfo) objects.
        * Call `ClassInfo#getAnnotationInfo()` to get the annotations on a class as an [`AnnotationInfoList`](#annotationinfolist) of [`AnnotationInfo`](#annotationinfo) objects.
      * [`ClassInfoList`](#classinfolist) lists can be filtered using `.filter(predicateFunction)` or combined using `.union(ClassInfoList... others)`,  `.intersect(ClassInfoList... others)`, or `.exclude(ClassInfoList other)`, to return a new [`ClassInfoList`](#classinfolist) representing the predicate-filtered subset, union, intersection or set difference respectively.
    * **And/or** [**for resource scan results:**](#resource-scan-results) Call methods such as `.getAllResources()`, `.getResourcesWithPath(path)`, `.getResourcesWithExtension(ext)` etc. to get [`ResourceList`](#resourcelist) lists of [`Resource`](#resource) (file) objects matching a given path or filename pattern.
      * Call methods `ResourceList#forEachByteArray(ByteArrayConsumer)` and similar functions to open the content of each [`Resource`](#resource) object as a `ByteBuffer` or `InputStream`, or read the complete contents into a `byte[]` array, then pass the buffer, stream or array to a consumer method, closing the buffer or stream when the consumer exits.

# Configuring the `ClassGraph` instance

After instantiating a `new ClassGraph()`, you can call the following methods. (Methods return `this` for method chaining, so you can call several of these methods in succession.)

* **Logging:**
  * **`.verbose()`** enables logging to stderr.
* **Enabling class scanning:**
  > 💡 By default, classfiles are not scanned. You must call one or more of the methods below to enable classfile scanning. (Whitelisting packages or classes also implicitly calls `.enableClassInfo()`, see below.)

  > 💡 If you only need to scan resources files, and not classes, then for speed, you should not call any of the following methods. You should also use `.whitelistPaths()` rather than `.whitelistPackages()`, so that classfile scanning is not enabled.

  > 💡 **Important:** in JDK 9+, to be able to scan classes or resources in a package, the package must [`export` itself to the world or to ClassGraph](https://github.com/classgraph/classgraph/wiki#opening-your-module-to-classgraph).
  * **`.enableAllInfo()`** calls each of the following eight methods for convenience, enabling all relevant [`ClassInfo`](#classinfo), [`FieldInfo`](#fieldinfo), [`MethodInfo`](#methodinfo), [`MethodParameterInfo`](#methodparameterinfo) and [`AnnotationInfo`](#annotationinfo) objects to be created from the classfiles for whitelisted classes, for both public and non-public classes, fields, methods and annotations.
    > 💡 If you need to scan classfiles, but don't necessarily know yet what information about classes, methods, fields or annotations you might need, or you don't care too much about speed, always call `.enableAllInfo()`, to save yourself any surprises where classes, fields, methods or annotations end up missing from results. Once you decide to optimize for performance, you can instead call just the individual methods you need from the following list, to increase scanning speed.
    * **`.enableClassInfo()`** enables the scanning of classes.
      * **`.ignoreClassVisibility()`** ignores class visibility modifiers (by default only public classes are scanned).
        > 💡 As noted above, in modular (JPMS / Project Jigsaw / JDK 9+) projects, the classes in a package are not visible to  ClassGraph unless the package or module [`export`s itself to the world or to ClassGraph](https://github.com/classgraph/classgraph/wiki#opening-your-module-to-classgraph).
    * **`.enableFieldInfo()`** enables the scanning of fields within classes.
      * **`.ignoreFieldVisibility()`** ignores field visibility modifiers (by default only public fields are scanned).
      * **`.enableStaticFinalFieldConstantInitializerValues()`** enables the scanning of constant initializer values assigned to static final fields in classes. These can be obtained from the [`FieldInfo`](#fieldinfo) object for the field.
    * **`.enableMethodInfo()`** enables the scanning of methods within classes.
      * **`.ignoreMethodVisibility()`** ignores method visibility modifiers (by default only public methods are scanned).
    * **`.enableAnnotationInfo()`** enables the scanning of annotations (class annotations, method annotations, method parameter annotations, and field annotations).
* **Whitelisting / blacklisting:** If no whitelist criteria are provided, all packages/paths are scanned.
  > 💡 **If no packages, classes or paths are whitelisted, then all packages or paths are scanned.** Note that package and path whitelisting work the same internally, they just accept different separator characters.

  > 💡 However, **`.whitelistPackages()` also implicitly enables classfile scanning**, so if you only need to scan for resources and not classes, make sure you call `.whitelistPaths()` and not `.whitelistPackages()`.
  * **Packages:** You can specify whitelist criteria using the package separator characer, `'.'` (useful for classfile scanning):
    > 🛑 **IMPORTANT:** It is much better to whitelist or blacklist packages or classes using string literals (`"com.xyz.pkg"`) rather than using a `Class` reference (`com.xyz.pkg.Cls.class.getPackage().getName()`), since using `Class` references can cause a class to be loaded into the context classloader for the context that ClassGraph is running in, and that class may be incompatible with the classes returned by `ClassInfo#loadClass()`, since they may be loaded by a different classloader than classes loaded by ClassGraph. This can lead to a `ClassCastException`, where a subclass can't be cast to its own superclass. Make sure you do 100% of classloading through ClassGraph methods like `ClassInfo#loadClass()`.
    * **`.whitelistPackages(String... packageNames)`** specifies packages to scan. May include a glob wildcard (`*`). Automatically calls `.enableClassInfo()`, so call `.whitelistPaths()` instead if  you don't need to scan classes.
      > 💡 Omit this call to scan all packages.
    * **`.whitelistPackagesNonRecursive(String... packageNames)`** specifies packages to scan, without recursing to sub-packages. Automatically calls `.enableClassInfo()`, so call `.whitelistPathsNonRecursive()` instead if  you don't need to scan classes.
    * **`.blacklistPackages(String... packageNames)`** specifies packages that should not be scanned. Automatically calls `.enableClassInfo()`, so call `.blacklistPaths()` instead if  you don't need to scan classes.
  * **Paths:** ...Or you can specify whitelist criteria using the path separator characer, `'/'` (useful for [`Resource`](#resource) scanning):
    * **`.whitelistPaths(String... paths)`** specifies paths to scan, relative to the package root of the classpath element. May include a glob wildcard (`*`).
      > 💡 Omit this call to scan all paths.
    * **`.whitelistPathsNonRecursive(String... paths)`** specifies paths to scan, without recursing to sub-packages. For example, you can specify `""` to scan the root directory of a classpath element for file resources, without scanning all sub-directories (which would include the whole jar).
    * **`.blacklistPaths(String... paths)`** specifies paths that should not be scanned.
  * **Classes:** You can whitelist/blacklist specific classes, not just packages:
    * **`.whitelistClasses(String... classNames)`** whitelists specific classes for scanning, even if they are not in a whitelisted package.
    * **`.blacklistClasses(String... classNames)`** blacklists specific classes so that they are not scanned, even if they are in a whitelisted package.
  * **Jars:**
    * **`.whitelistJars(String... jarLeafNames)`** whitelists specific jars for scanning (if not specified, all jars are whitelisted). Only the leafname of the jar should be provided, not the full path.
    * **`.blacklistJars(String... jarLeafNames)`** blacklists specific jars that should not be scanned.
    * **`.whitelistLibOrExtJars(String... jarLeafNames)`** whitelists specific jars for scanning in JRE/JDK `lib/` or `ext/` directories. These are not normally whitelisted, because system packages are not scanned by default.
    * **`.blacklistLibOrExtJars(String... jarLeafNames)`** whitelists specific jars for scanning in JRE/JDK `lib/` or `ext/` directories.
    * **`.whitelistModules(String... moduleNames)`** whitelists specific modules for scanning. If no whitelist is provided, all modules are scanned by default (except system modules, which are not scanned by default).
    * **`.blacklistModules(String... moduleNames)`** blacklists modules that should not be scanned.
  * **System jars / modules / packages:**
    * **`.enableSystemPackages()`** enables system packages, directories, modules and jars to be scanned. The following are not scanned by default, for efficiency, but scanning is enabled if `.enableSystemPackages()` is called:
      * Any package or module with the name prefix `java.*`, `javax.*`, `javafx.*`, `jdk.*`, `oracle.*`, `sun.*`
      * Jars in the JRE `lib/` and `ext/` directories.
      * The `rt.jar` JRE jar (up to and including Java 8)
      * Any module with a location URI scheme of `jrt:/` (for Java 9+, i.e. JPMS)
  * **Classpath element types:**
    * **`.disableJarScanning()`** causes jar classpath entries to not be scanned.
      * **`.disableNestedJarScanning()`** causes nested jar classpath entries (jars within jars, specified using paths of the form `/path/to/outer.jar!path/to/inner.jar`) to not be scanned. Call this method if you care about scanning speed, and you have nested jars in your project, but you are sure you will never need need to scan any of the nested jars. (This call is also necessary if your runtime environment doesn't have a writable temp dir, since inner jars have to be extracted to temporary files before they can be scanned.)
    * **`.disableDirScanning()`** causes directory classpath entries to not be scanned.
    * **`.disableModuleScanning()`** causes modules to not be scanned.
* **Manually overriding the classpath / module path:** If needed, you can scan something other than the classpath or the visible modules.
  > 💡 If you are overriding the classpath or the scanned classloaders, and you want to scan all packages, remember that simply not calling `.whitelistPackages(pkgs)` means "scan everything".
  * **Classpath:**
    * **`.overrideClasspath(String|URL... classpath)`** allows you to specify which paths to scan, overriding the classpath and the module path.
    * **`.filterClasspathElements(ClasspathElementFilter filter)`** allows you to selectively include or exclude classpath elements based on their directory or jarfile path.
      * **`ClasspathElementFilter`** is a `FunctionalInterface` with the single abstract method `boolean includeClasspathElement(String classpathElementPathStr)`.
  * **ClassLoaders:**
    * **`.overrideClassLoaders(ClassLoader... classLoaders)`** allows you to choose which classLoader(s) to scan, overriding the context classloaders, the classpath, and the module path.
    * **`.addClassLoader(ClassLoader classLoader)`** adds a single custom classloader to scan, without overriding the context classloaders. This is needed if you dynamically load classes with a custom classloader, when the scanning code is not itself running inside a class loaded by the custom classloader.
    * **`.ignoreParentClassLoaders()`** causes parent classloaders to be ignored (i.e. classpath element paths are only obtained from classloaders that are not the parent of another classloader).
  * **Module path / layers:**
    > 💡 (See also `.whitelistModules(moduleName)` / `.blacklistModules(moduleName)`)
    * **`.overrideModuleLayers(ModuleLayer... moduleLayers)`** allows you to choose which module layer(s) to scan, overriding the visible module layers.
    * **`.addModuleLayer(ModuleLayer customModuleLayer)`** adds a single custom module layer to the list of module layers to scan, without overriding the visible module layers. This is needed if you create or dynamically load your own custom module layer, when the scanning code is not itself running inside the custom module layer.
    * **`.ignoreParentModuleLayers()`** causes parent module layers to be ignored (i.e. only module layers that are not the parent of another module layer are scanned).

See also [Advanced ClassGraph configuration options](#advanced-classgraph-configuration-options) below.

# Starting the scan

With a configured `ClassGraph` instance, you can call one of the following methods to start the scan.

* **Synchronous scanning (the standard scanning method):**
  > 💡 This causes ClassGraph to scan in parallel with the default number of worker threads (roughly 1.5-2x the number of available CPU threads). Blocks until scanning is complete.
  * **`.scan()`**, returns a [`ScanResult`](#scanresult).
* **Asynchronous scanning:**
  * **`.scanAsync(executorService, numParallelTasks)`**, returns a `Future<ScanResult>`.
  * **`.scanAsync(executorService, numParallelTasks, scanResultProcessor, failureHandler)`**, calls `scanResultProcessor` with the [`ScanResult`](#scanresult) on success, and `failureHandler` on failure.
* **Classpath resolution:**
  > 💡 Rather than perform a full scan, ClassGraph can return all classpath elements resolved using ClassGraph's support for [a wide range of classpath specification mechanisms](https://github.com/classgraph/classgraph#classpath-specification-mechanisms-handled-by-classgraph). (N.B. these same four methods are defined in both `ClassGraph` and [`ScanResult`](#scanresult), except that the `ClassGraph` versions do not extract nested jarfiles, but the [`ScanResult`](#scanresult) versions do return URLs/files for nested jars, if any nested jars were extracted during classpath scanning.)
  * **`.getClasspath()`**, returns the classpath as a path `String` separated by `File.pathSeparatorChar`.
  * **`.getClasspathFiles()`**, returns the classpath as a `List<File>`.
  * **`.getClasspathURLs()`**, returns the classpath as a `List<URL>`.
  * **`.getModules()`**, returns the module path as a `List<ModuleRef>` of [`ModuleRef`](#moduleref) objects.

# Processing the result of the scan

The `.scan()` method produces a `ScanResult`, which can be queried for either classes or resources (or both).

### `ScanResult`

A `ScanResult` holds all the [`ClassInfo`](#classinfo) objects and [`Resource`](#resource) objects found during a scan.

* **Querying classes:** (N.B. call `.enableClassInfo()` before `.scan()`, and call `.ignoreClassVisibility()` if you want to scan non-public classes.)
  * **Querying for a specific named class:**
    * **`.getClassInfo(String className)`** fetches the [`ClassInfo`](#classinfo) object for the named class, or returns null if it was not found during the scan.
  * **Querying for all classes of a given type:** These methods return a [`ClassInfoList`](#classinfolist) of [`ClassInfo`](#classinfo) objects representing the classes.
    > 💡 A [`ClassInfoList`](#classinfolist) can be further filtered by calling `.filter(ClassInfoFilter)`.
    * **`.getAllClasses()`** returns a list of all classes found during the scan.
    * **`.getAllStandardClasses()`** returns a list of all standard classes (non-annotation, non-interface classes).
    * **`.getAllAnnotations()`** returns a list of all annotations.
    * **`.getAllInterfaces()`** returns a list of all non-annotation interfaces. (Annotations are interfaces, and can be implemented.)
    * **`.getAllInterfacesAndAnnotations()`** returns a list of all interfaces and annotations (i.e. everything that can be implemented.)
  * **Querying for all classes related to a named class:** These methods look up the named class by calling `getClassInfo(className)`, then if the result is non-null, call the corresponding method in the resulting [`ClassInfo`](#classinfo), returning a [`ClassInfoList`](#classinfolist), or the empty list if no results.
    > 🛑 **IMPORTANT:** It is usually a bad idea to use the name of a `Class<?>` reference as a query criterion, e.g. by calling `scanResult.getSubclasses(MySuperclass.class.getName())`. The reason is that any use of a `Class<?>` reference causes the class to be loaded, and it is possible to end up in a situation where the query class (here `MySuperclass`) is loaded by the context classloader, but the classes returned by `ClassInfo#loadClass()` may be loaded by a different classloader. This can lead to a `ClassCastException`, where a class can't be cast to its own superclass. It is best to only ever refer to classes using constant literal class name strings, and do 100% of classloading through ClassGraph methods like `ClassInfo#loadClass()`. (Yes, using constant literal class name strings will prevent IDE refactoring from updating these class names, but it will save you from trouble in the long run.)
    * **`.getSubclasses(String className)`** returns a list of classes that extend the named class.
    * **`.getSuperclasses(String className)`** returns a list of superclasses of the named class.
    * **`.getInterfaces(String className)`** returns a list of interfaces implemented by the named class or by one of its superclasses, if this is a standard class, or the superinterfaces extended by this interface, if this is an interface.
    * **`.getClassesImplementing(String className)`** returns a list of classes that implement (or have superclasses that implement) the named interface (or one of its subinterfaces).
    * **`.getClassesWithAnnotation(String className)`** returns a list of classes with the named class annotation or meta-annotation. 
    * **`.getAnnotationsOnClass(String className)`** returns a list of annotations on the named class. (N.B. call `.enableAnnotationInfo()` before `.scan()`, and call `.ignoreClassVisibility()` if you want to scan non-public annotations.)
    * **`.getClassesWithMethodAnnotation(String className)`** returns a list of classes that have a method with an annotation of the named type. (N.B. call `.enableAnnotationInfo()` and `.enableMethodInfo()` before `.scan()`, and call `.ignoreClassVisibility()` and/or `.ignoreMethodVisibility()` if you want to scan non-public annotations and/or non-public methods.)
    * **`.getClassesWithFieldAnnotation(String className)`** returns a list of classes that have a field with an annotation of the named type. (N.B. call `.enableAnnotationInfo()` and `.enableFieldInfo()` before `.scan()`, and call `.ignoreClassVisibility()` and/or `.ignoreFieldVisibility()` if you want to scan non-public annotations and/or non-public fields.)
* **Querying resources:** These methods return a [`ResourceList`](#resourcelist) consisting of [`Resource`](#resource) objects for all the relevant file resources found in whitelisted paths or packages during the scan.
  > 💡 A [`ResourceList`](#resourcelist) can be further filtered by calling `.filter(ResourceFilter)`.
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
  * **`.getModules()`**, returns the module path as a `List<ModuleRef>` of [`ModuleRef`](#moduleref) objects.
* **Freeing resources:**
  * **`.close()`** manually frees all resources used by the `ScanResult`, including deleting any temporary files created by unzipping nested jars. If you don't manually close the `ScanResult`, then these resources will be freed/deleted by `ScanResult#finalize()` (or as a final option, by a shutdown hook). This can lead to long GC pauses.
    > 🛑 If you do not want to suffer unpredictably long GC pauses, make sure you call `ScanResult#close()` when you have finished with the `ScanResult`. See also [`ScanResult` lifecycle](#scanresult-lifecycle) below.

### `ScanResult` lifecycle

It is recommended to auto-close the `ScanResult` once it is no longer needed, i.e. the `ScanResult` should be assigned in a try-with-resources block in Java, or the `ScanResult` should be used inside a `.use{...}` block in Kotlin, or inside a `.withCloseable {...}` block in Groovy, or the `ScanResult` should be closed in a `finally` block in Scala, so that `ScanResult#close()` is called after the last usage of the `ScanResult` and its derived objects (`ClassInfo`, `MethodInfo`, `FieldInfo`, `Resource`, etc.). This is so that all resources used by the `ScanResult` are freed as soon as the `ScanResult` is no longer needed, also ensuring that this happens in the main thread, rather than in the JVM's finalizer thread (called by the garbage collector), or in a shutdown hook (called on JVM shutdown). Failing to manually close (or auto-close) the `ScanResult` can result in longer than expected garbage collection pauses when the `ScanResult` goes out of scope and is garbage collected.

However, you can keep a `ScanResult` open as long as you need access to any `ClassInfo` objects or `Resource` objects, including for the lifetime of your program, as long as you're not running a potentially unlimited number of subsequent scans while keeping references to results of all previous scans (which would cause memory consumption to grow without bound).

🛑 **Important:** Once you close a `ScanResult`, any attempts to call its methods will throw an exception, and calling methods on objects originally obtained from the `ScanResult` (such as objects of type `Resource`, `ClassInfo`, `MethodInfo`, `MethodParameterInfo`, `FieldInfo`, `AnnotationInfo` etc.) will have undefined behavior, or may throw an exception. In particular, classloading via `ClassInfo#loadClass()` or similar will probably fail.

#### The cleanup steps performed by `ScanResult#close()`

1. Any `InputStream` instances opened on `Resource` objects are closed, and any mapped `FileChannel` / `ByteBuffer` instances are released;
2. References to `ClassInfo` and `Resource` objects (and things they reference) are dropped from the `ScanResult`, to enable garbage collection;
3. Any temporary files are deleted (created by unzipping nested jars from within jars, so that they can be scanned, or, more obscurely, resulting from jars being downloaded from http(s) classpath elements);
4. The closed `ScanResult` is removed from the list of unclosed `ScanResult` objects that are scheduled for cleanup by the shutdown hook.

# Class scan results

## Classes

### `ClassInfo`

Holds information about a class. Obtained by calling `ScanResult#getAllClasses()` and related methods.

* **Properties:**
  * **`.getName()`** / **`.getSimpleName()`** returns the name of the class as a `String`. (`.getName()` includes the package prefix, `.getSimpleName()` does not.)
    > 🛑 **IMPORTANT:** Do not try to do your own classloading using the class name, e.g. using `Class.forName(classInfo.getName())` -- always use `ClassInfo#loadClass()`, or you may end up loading the class with the wrong classloader, which can cause difficult-to-debug problems.
  * **`.getModifiers()`** returns the class modifier bits as an `int`.
  * **`.getModifiersStr()`** returns the class modifiers as a `String` (e.g. `"public abstract"`).
  * **`.isPublic()`** returns `true` if the class is public.
  * **`.isAbstract()`** returns `true` if the class is abstract.
  * **`.isSynthetic()`** returns `true` if the class is synthetic.
  * **`.isStatic()`** returns `true` if the class is static.
  * **`.isFinal()`** returns `true` if the class is final.
  * **`.getTypeSignature()`** returns the type signature of the class (including any generic type parameters) as a [`ClassTypeSignature`](#classtypesignature), if available, otherwise returns null.
    > 🛑 Currently ClassGraph makes no attempt to resolve type variables in the types of superclasses or interfaces, or their fields or methods, by substituting type arguments for type parameters. If you need concrete types for a specific type context, you will need to do the type substitution yourself.
* **Class type:**
  * **`.isStandardClass()`** returns `true` if the class is not an annotation or interface.
  * **`.isAnnotation()`** returns `true` if the class is an annotation.
  * **`.isInterface()`** returns `true` if the class is an interface that is not an annotation (annotations are interfaces, and can be implemented).
  * **`.isInterfaceOrAnnotation()`** returns `true` if the class is an interface or an annotation (annotations are interfaces, and can be implemented).
  * **`.isImplementedInterface()`** returns `true` if this class is an "implemented interface" (meaning a standard interface or an annotation that has been implemented by some class).
  * **`.isEnum()`**  returns `true` if the class is an enum.
  * **`.isInnerClass()`** returns `true` if the class is an inner class.
  * **`.isAnonymousInnerClass()`** returns `true` if the class is an anonymous inner class.
  * **`.isOuterClass()`** returns `true` if the class contains one or more inner classes.
* **Standard classes:**
  * **`.getSubclasses()`** returns all subclasses of the class, as a [`ClassInfoList`](#classinfolist) of `ClassInfo` objects representing the subclasses.
  * **`.getSuperclasses()`** returns all superclasses of the class, as a [`ClassInfoList`](#classinfolist) of `ClassInfo` objects representing the superclasses.
  * **`.getSuperclass()`** returns the single direct superclasses of the class, as a `ClassInfo` object, or null if none.
  * **`.extendsSuperclass(superclassName)`** returns `true` if the class extends the named superclass (i.e. if the class is a subclass of the named superclass).
* **Interfaces:**
  * **`.getInterfaces()`** returns the list of interfaces implemented by this class or by one of its superclasses, if this is a standard class, or the superinterfaces extended by this interface, if this is an interface, as a [`ClassInfoList`](#classinfolist) of `ClassInfo` objects for the interfaces. Returns the empty list if none.
  * **`.implementsInterface(interfaceName)`** returns `true` if the class implements the named interface.
  * **`.getClassesImplementing()`** returns the list of the classes (and their subclasses) that implement this interface, if this is an interface, as a [`ClassInfoList`](#classinfolist) of `ClassInfo` objects for the implementing classes. Returns the empty list if none.
* **Annotations:** (N.B. call `.enableAnnotationInfo()` before `.scan()` to enable annotation scanning, and call `.ignoreClassVisibility()` if you want to scan non-public annotations.)
  > 💡 ClassGraph handles meta-annotation transitively. For example, [in this class graph](https://github.com/classgraph/classgraph/blob/master/src/test/java/com/xyz/meta-annotation-fig.png), the class `A` has annotation `@F`, `B` has annotations `@F` and `@E`, and `C` has annotation `@G`. The annotation classes `F` and `E` are both meta-annotated with `@J`, and `E` is also meta-annotated with `@I`, etc. This means that the list of all annotations on `A` is `[J, F]`, and the list of all annotations on `B` is `[D, K, H, L, J, I, E]`.
  * **`.getClassesWithAnnotation()`** if this class is an annotation, returns all classes that are annotated with this annotation, as a [`ClassInfoList`](#classinfolist) of `ClassInfo` objects.
  * **`.getAnnotations()`** returns all annotations on this class, as a [`ClassInfoList`](#classinfolist) of `ClassInfo` objects (these do not include specific annotation parameters of the annotations -- if you need annotation parameter values, call `.getAnnotationInfo()` instead).
  * **`.hasAnnotation(String annotationName)`** returns `true` if this class has the named annotation.
  * **`.getAnnotationInfo(String annotationName)`** returns the [`AnnotationInfo`](#annotationinfo) object for the named class annotation, or null if none.
  * **`.getAnnotationInfo()`** returns all annotations on this class, as an [`AnnotationInfoList`](#annotationinfolist) of [`AnnotationInfo`](#annotationinfo) objects, which contain the specific annotation parameters of each annotation.
  * **`.getAnnotationDefaultParameterValues()`** if this is an annotation class, and it has default parameter values, returns the default parameter values as a `List` of [`AnnotationParameterValue`](#annotationparametervalue) objects.
* **Methods:** (N.B. call `.enableMethodInfo()` before `.scan()` to enable method scanning, and call `.ignoreMethodVisibility()` to scan non-public methods.)
  > 💡 The `.getDeclared...()` and `.hasDeclared...()` versions of the following methods only apply to methods defined in the base class, i.e. they exclude default methods defined in any interfaces implemented by the class, and methods inherited from the class' superclasses.
  * **`.getMethodInfo()`** / **`.getDeclaredMethodInfo()`** returns the methods of the class that are not constructors, as a [`MethodInfoList`](#methodinfolist) of [`MethodInfo`](#methodinfo) objects.
  * **`.getMethodInfo(String methodName)`** / **`.getDeclaredMethodInfo(String methodName)`** returns methods of the class with the given name (constructors have the name `"<init>"`). May return more than one method, due to overloading.
  * **`.getConstructorInfo()`** / **`.getDeclaredConstructorInfo()`** returns constructors of the class, as a [`MethodInfoList`](#methodinfolist) of [`MethodInfo`](#methodinfo) objects.
  * **`.getMethodAndConstructorInfo()`** / **`.getDeclaredMethodAndConstructorInfo()`** returns methods and constructors of the class, as a [`MethodInfoList`](#methodinfolist) of [`MethodInfo`](#methodinfo) objects.
  * **`.hasMethod(String fieldName)`** / **`.hasDeclaredMethod(String fieldName)`** returns `true` if this class has a method with the given name.
  * **`.getMethodAnnotations()`** / **`.getDeclaredMethodAnnotations()`** returns the union of classes annotating any methods in this class, as a [`ClassInfoList`](#classinfolist) of `ClassInfo` objects. These annotations do not contain specific annotation parameters -- call `.getAnnotationInfo()` on a [`MethodInfo`](#methodinfo) instance to get details on specific method annotation instances.
  * **`.hasMethodAnnotation(String methodName)`** / **`.hasDeclaredMethodAnnotation(String methodName)`** returns `true` if this class has a method that has the named annotation.
  * **`.hasMethodParameterAnnotation(String methodName)`** / **`.hasDeclaredMethodParameterAnnotation(String methodName)`** returns `true` if this class has a method with a parameter that has the named annotation.
  * **`.getClassesWithMethodAnnotation()`** if this is an annotation class, returns all classes that have this class as a method annotation, as a [`ClassInfoList`](#classinfolist) of `ClassInfo` objects.
* **Fields:** N.B. call `.enableFieldInfo()` before `.scan()` to enable field scanning, and call `.ignoreFieldVisibility()` to scan non-public fields.)
  > 💡 The `.getDeclared...()` and `.hasDeclared...()` versions of the following methods only apply to fields defined in the base class, i.e. they exclude fields inherited from the class' superclasses.
  * **`.getFieldInfo()`** / **`.getDeclaredFieldInfo()`** returns fields of the class, as a [`FieldInfoList`](#fieldinfolist) of [`FieldInfo`](#fieldinfo) objects.
  * **`.getFieldInfo(String fieldName)`** / **`.getDeclaredFieldInfo(String fieldName)`** returns the field of the class that has the given name, as a [`FieldInfo`](#fieldinfo) object, or null if the named field doesn't exist.
  * **`.hasField(String methodName)`** / **`.hasDeclaredField(String methodName)`** returns `true` if this class has a field with the given name.
  * **`.getFieldAnnotations()`** / **`.getDeclaredFieldAnnotations()`** returns the union of classes annotating any fields in this class, as a [`ClassInfoList`](#classinfolist) of `ClassInfo` objects. These annotations do not contain specific annotation parameters -- call `.getAnnotationInfo()` on a [`FieldInfo`](#fieldinfo) instance to get details on specific field annotation instances.
  * **`.hasFieldAnnotation(String annotationName)`** / **`.hasDeclaredFieldAnnotation(String annotationName)`** returns `true` if this class has a field with the named annotation.
  * **`.getClassesWithFieldAnnotation()`** if this is an annotation class, returns all classes that have this class as a field annotation, as a [`ClassInfoList`](#classinfolist) of `ClassInfo` objects.
* **Inner classes:**
  * **`.getInnerClasses()`** returns the inner classes within this class, if this class is an outer class.
  * **`.getOuterClasses()`** returns the outer classes enclosing this class, if this class is an inner class.
  * **`.getFullyQualifiedDefiningMethodName()`** returns the fully-qualified method name (as a `String`) for the method that defined this class, if this class is an anonymous inner class, otherwise returns null.
* **Classloading:**
  > 💡 In JDK 9+, to load non-public classes from a package (or classes extending non-public superclasses, or implementing non-public interfaces), the packages containing the class' hierarchy must be [`open` to the world or to ClassGraph](https://github.com/classgraph/classgraph/wiki#opening-your-module-to-classgraph).
  * **`.loadClass()`** loads the class (if it is not already loaded), using the classloader associated with the classpath element where this classfile was found, and returns a `Class<?>` reference.
    > 🛑 Make sure that you are not trying to load classes after the [`ScanResult`](#scanresult) goes out of scope or `ScanResult#close()` is called. The [`ScanResult`](#scanresult) must still exist for classloading to succeed.
    * **`.loadClass(boolean ignoreExceptions)`** loads the class, returning a `Class<?>` reference, unless there was an exception while trying to load the class, and `ignoreExceptions` is true, in which case returns `null`.
    * **`.loadClass(Class<T> superclassOrInterfaceType)`** loads the class, casts the class reference to the requested superclass or interface type, and returns a `Class<T>` reference.
      > 🛑 Only use the `Class<T> superclassOrInterfaceType` parameter if the superclass or interface type is loaded by the same classloader as the loaded class, otherwise you will get a `ClassCastException`.
      * **`.loadClass(Class<T> superclassOrInterfaceType, boolean ignoreExceptions)`** loads the class, casts the class reference to the requested superclass or interface type, and returns a `Class<T>` reference. If `ignoreExceptions` is true, and an error occurs during either classloading or casting, returns `null`.
* **Location:**
  * **`.getClasspathElementURL()`** returns the `URL` of the classpath element or module that the classfile was found within.
  * **`.getClasspathElementFile()`** returns the `File` (directory or jarfile) of the classpath element that the classfile was found within, or null if the classfile was found in a module.
  * **`.getModuleRef()`** returns the [`ModuleRef`](#moduleref) for the module that the classfile was found within, or null if the classfile was found in a directory or jarfile.

### `ClassInfoList`

A list of [`ClassInfo`](#classinfo) objects. The list is deduplicated (a `ClassInfoList` is produced from `Set<ClassInfo>` internally), and the [`ClassInfo`](#classinfo) objects in the list are sorted in order of class name, with two exceptions: `ClassInfo#getSuperclasses()` returns classes sorted in ascending order of inheritance hierarchy, and `ClassInfo#getOuterClasses()` returns containing classes from innermost to outermost.

`ClassInfoList` extends `ArrayList<ClassInfo>` with the following convenience methods:

* **Converting to `Map`:**
  * **`.asMap()`** returns the `ClassInfoList` as a `Map<String, ClassInfo>` mapping the class name to the corresponding [`ClassInfo`](#classinfo) object.
* **Working with class names:**
  * **`.getNames()`** returns a list of the names of the classes in this list, as a `List<string>`.
  * **`.getAsStrings()`** returns a list of the result of calling `.toString()` on each [`ClassInfo`](#classinfo) object in this list, as a `List<string>` of `String` representations of each class, including annotations, modifiers, generic type params, class name, etc.
  * **`.containsName(String className)`** returns `true` if a class of the given name is contained in this list.
  * **`.get(String className)`** returns the [`ClassInfo`](#classinfo) object in this list with the requested name, if present, otherwise returns null.
* **Filtering for direct relationships:**
  * **`.directOnly()`** returns the subset of [`ClassInfo`](#classinfo) items that were obtained by *direct relationship*. For example, `classInfo.getInterfaces()` returns all interfaces implemented by a class, but `classInfo.getInterfaces().directOnly()` returns only the interfaces *directly implemented* by the class.
* **Filtering by class type:**
  * **`.getStandardClasses()`** returns the subset of [`ClassInfo`](#classinfo) objects in the list that are standard classes (i.e. not interfaces or annotations).
  * **`.getInterfaces()`** returns the subset of [`ClassInfo`](#classinfo) objects in the list that are standard interfaces (i.e. interfaces that are not annotations).
  * **`.getInterfacesAndAnnotations()`** returns the subset of [`ClassInfo`](#classinfo) objects in the list that are interfaces or annotations (annotations are interfaces, and can be implemented).
  * **`.getImplementedInterfaces()`** returns the subset of [`ClassInfo`](#classinfo) objects in the list that are "implemented interfaces", i.e. interfaces or annotations that have been implemented by some class.
  * **`.getAnnotations()`** returns the subset of [`ClassInfo`](#classinfo) objects in the list that are annotations.
  * **`.getEnums()`** returns the subset of [`ClassInfo`](#classinfo) objects in the list that are enums.
* **Filtering by predicate:**
  * **`.filter(ClassInfoFilter filter)`** returns a `ClassInfoList` that is a subset of the original list, obtained by applying the given filter predicate to each [`ClassInfo`](#classinfo) in the list. There are a number of predicate methods in [`ClassInfo`](#classinfo) (with names starting with `is`, `has`, `extends`, and `implements`) that you can use directly in place of a custom `ClassInfoFilter`, e.g. `.filter(ClassInfo::isInterface)`, or as part of a `ClassInfoFilter`, e.g. `.filter(classInfo -> classInfo.hasAnnotation("com.xyz.Checked"))`.
    * **`ClassInfoFilter`** is a `FunctionalInterface` with the single abstract method `boolean accept(ClassInfo classInfo)`.
* **Set operations:**
  * **`.union(ClassInfoList... others)`** returns a `ClassInfoList` that is the union of this list and the others.
  * **`.intersect(ClassInfoList... others)`** returns a `ClassInfoList` that is the intersection of this list and the others.
  * **`.exclude(ClassInfoList other)`** returns a `ClassInfoList` that is the set difference of this list and the other (i.e. `this \ other`).
* **Classloading:**
  > 💡 In JDK 9+, to load non-public classes from a package (or classes extending non-public superclasses, or implementing non-public interfaces), the packages containing the class' hierarchy must be [`open` to the world or to ClassGraph](https://github.com/classgraph/classgraph/wiki#opening-your-module-to-classgraph).
  * **`.loadClasses()`** loads each class in the list, if not already loaded, using the classloader associated with the classpath element where this classfile was found, and returns a `List` of `Class<?>` references.
    > 🛑 Make sure that you are not trying to load classes after the [`ScanResult`](#scanresult) goes out of scope or `ScanResult#close()` is called. The [`ScanResult`](#scanresult) must still exist for classloading to succeed.
    * **`.loadClasses(boolean ignoreExceptions)`** loads each class in the class, returning a`List` of `Class<?>` references. If `ignoreExceptions` is true, silently skip adding entries to the list for any classes that cannot be loaded.
    * **`.loadClasses(Class<T> superclassOrInterfaceType)`** loads each class in the list, if not already loaded, casts each class reference to the requested superclass or interface type, and returns a list of `Class<T>` references.
      > 🛑 Only use the `Class<T> superclassOrInterfaceType` parameter if the superclass or interface type is loaded by the same classloader as each of the loaded classes, otherwise you will get a `ClassCastException`.
      * **`.loadClass(Class<T> superclassOrInterfaceType, boolean ignoreExceptions)`** loads each class in the list, casting the class reference to the requested superclass or interface type, and returning a `List` of `Class<T>` references. If `ignoreExceptions` is true, silently skip adding entries to the list for any classes that cannot be loaded or cast to the superclass or interface type.
* **Generating a [GraphViz](https://www.graphviz.org/) .dot file for class graph visualization:**
  > [💡 See example graph output here](https://raw.githubusercontent.com/classgraph/classgraph/master/src/test/java/com/xyz/classgraph-fig.png)

  > [💡 See graph legend here](https://github.com/lukehutch/fast-classpath-scanner/blob/master/src/test/java/com/xyz/classgraph-fig-legend.png)
  * **`.generateGraphVizDotFile(File outputFile)`** can be called on any `ClassInfoList` to generate a `.dot` file that can be fed into GraphViz (e.g. using `dot -Tsvg < classgraph.dot > classgraph.svg`) to visualize the relationships between the classes in the list. (There are several variants of this method that allow you to add more or less information to the graph.)
    > 💡 Note that you need to call `.enableClassInfo()`, `.enableFieldInfo()`, `.enableMethodInfo()`, `.ignoreFieldVisibility()`, and/or `.ignoreMethodVisibility()`, for relevant information to be shown in the output graph.

    > 💡 Method parameter names will only be visible in the GraphViz output if you invoked `javac` with the `-parameters` switch (only available in JDK 8 and above). In Eclipse this setting is *Project Properties > Java Compiler > Store information about method parameters (usable via reflection)*.

## Methods

### `MethodInfo`

Holds information about one method of a class. Obtained by calling `ClassInfo#getMethodInfo()` and similar methods.

* **Properties:** (N.B. call `.enableMethodInfo()` before `.scan()` to enable method scanning, and call `.ignoreMethodVisibility()` if you want to scan non-public methods.)
  * **`.getName()`** returns the name of the method as a `String`. Constructors are named `"<init>"`, and class static initializer blocks are named `"<clinit>"`.
  * **`.getClassInfo()`** returns the [`ClassInfo`](#classinfo) object for the declaring class (i.e. the class that declares the method).
  * **`.getModifiers()`** returns the method modifier bits as an `int`.
  * **`.getModifiersStr()`** returns the method modifiers as a `String` (e.g. `"public static"`).
  * **`.isConstructor()`** returns `true` if the method is a constructor.
  * **`.isPublic()`** returns `true` if the method is public.
  * **`.isStatic()`** returns `true` if the method is static.
  * **`.isFinal()`** returns `true` if the method is final.
  * **`.isSynchronized()`** returns `true` if the method is synchronized.
  * **`.isBridge()`** returns `true` if the method is a bridge method.
  * **`.isVarArgs()`** returns `true` if the method is a varargs method.
  * **`.isNative()`** returns `true` if the method is a native method.
  * **`.hasBody()`** returns `true` if the method has a body (or implementation).
  * **`.isDefault()`** returns `true` if the method is a default method on an interface.  
* **Parameters:**
  * **`.getParameterInfo()`** returns an array of [`MethodParameterInfo`](#methodparameterinfo) objects, one per method parameter, or an empty array, if the method has no parameters.
* **Type:**
  * **`.getTypeSignature()`** returns the type signature of the method (including any generic type parameters) as a [`MethodTypeSignature`](#methodtypesignature), if available, otherwise returns null.
    > 🛑 Currently ClassGraph makes no attempt to resolve type variables in the result types or parameter types of methods. If you need concrete types for a specific type context, you will need to do the type substitution yourself.
  * **`.getTypeDescriptor()`** returns the type descriptor of the method (without generic type parameters) as a [`MethodTypeSignature`](#methodtypesignature).
  * **`.getTypeSignatureOrTypeDescriptor()`** returns the type signature of the method, if available, otherwise returns the type descriptor.
  * **`.getTypeSignatureOrTypeDescriptor().getResultType()`** returns the result type for the method, as a [`TypeSignature`](#typesignature), assuming `.getTypeSignatureOrTypeDescriptor()` does not return `null`.
  * **`.getParameterInfo()[parameterIndex].getTypeSignatureOrTypeDescriptor()`** returns the type of the parameter at index `parameterIndex`, assuming there is at least one parameter.
* **Annotations:**
  * **`.getAnnotationInfo()`** returns the annotations on this method as an [`AnnotationInfoList`](#annotationinfolist).
  * **`.hasAnnotation(String annotationName)`** returns `true` if the method has the named annotation.
  * **`.getAnnotationInfo(String annotationName)`** returns the [`AnnotationInfo`](#annotationinfo) object for the named method annotation, or null if none.
  * **`.hasParameterAnnotation(String annotationName)`** returns `true` if the method has a parameter with the named annotation.
* **Classloading / reflection:**
  * **`.loadClassAndGetMethod()`** loads the defining class, then gets the `java.lang.reflection.Method` object for this method.

### `MethodParameterInfo`

Holds information about one parameter of a method. Obtained by calling `MethodInfo#getParameterInfo()`.

* **Properties:**
  * **`.getName()`** returns the method parameter name as a `String`.
    > 💡 Method parameter names are only available if you invoked `javac` with the `-parameters` switch (only available in JDK 8 and above). In Eclipse this setting is *Project Properties > Java Compiler > Store information about method parameters (usable via reflection)*.
  * **`.getModifiers()`** returns the method parameter modifier bits as an `int`.
  * **`.getModifiersStr()`** returns the method parameter modifiers as a `String`, e.g. `"final"`.
* **Type:**
  * **`.getTypeSignature()`** returns the type signature of the method parameter as a [`TypeSignature`](#typesignature), if available, otherwise returns null.
    > 🛑 Currently ClassGraph makes no attempt to resolve type variables in the parameter types of methods. If you need concrete types for a specific type context, you will need to do the type substitution yourself.
  * **`.getTypeDescriptor()`** returns the type descriptor of the method parameter as a [`TypeSignature`](#typesignature).
  * **`.getTypeSignatureOrTypeDescriptor()`** returns the type signature of the method parameter, if available, otherwise returns the type descriptor.
* **Annotations:**
  * **`.getAnnotationInfo()`** returns an [`AnnotationInfoList`](#annotationInfoList) of `AnnotationInfo` objects for annotations on the method parameter, or the empty list if none.
  * **`.hasAnnotation(String annotationName)`** returns `true` if the method parameter has the named annotation.
  * **`.getAnnotationInfo(String annotationName)`** returns the [`AnnotationInfo`](#annotationinfo) object for the named method parameter annotation, or null if none.

### `MethodInfoList`

Extends `ArrayList<MethodInfo>` with the following convenience methods:

* **`.asMap()`** returns the `MethodInfoList` as a `Map<String, MethodInfoList>` mapping the method name to a `MethodInfoList` of methods with that name. (There may be multiple methods in the list with a given name, due to overloading.)
* **`.getNames()`** returns a list of the names of the methods in this list, as a `List<String>`.
* **`.getAsStrings()`** returns a list of the result of calling `.toString()` on each [`MethodInfo`](#methodinfo) object in this list, producing a `List<string>` of `String` representations of each method, including annotations, modifiers, generic type params, method name, method parameters, etc.
* **`.containsName(String methodName)`** returns `true` if one or more methods of the given name is contained in this list.
* **`.get(String methodName)`** returns a new `MethodInfoList` consisting of the [`MethodInfo`](#methodinfo) objects in this list with the requested name, or the empty list if none. (There may be multiple methods in the list with a given name, due to overloading.)
* **`.getSingleMethod(String methodName)`** returns the single [`MethodInfo`](#methodinfo) object in this list with the requested name, if there is exactly one method with the requested name. Returns null if there are no methods with the requested name. Throws `IllegalArgumentException` if there are two or more methods with the requested name.
* **`.filter(MethodInfoFilter filter)`** returns a `MethodInfoList` that is a subset of the original list, obtained by applying the given filter predicate to each [`MethodInfo`](#methodinfo) object in the list.
  * **`MethodInfoFilter`** is a `FunctionalInterface` with the single abstract method `boolean accept(MethodInfo methodInfo)`.

## Fields

### `FieldInfo`

Holds information about one field of a class. Obtained by calling `ClassInfo#getFieldInfo()` and similar methods.

* **Properties:** (N.B. call `.enableFieldInfo()` before `.scan()` to enable field scanning, and call `.ignoreFieldVisibility()` if you want to scan non-public fields.)
  * **`.getName()`** returns the name of the field as a `String`.
  * **`.getClassInfo()`** returns the [`ClassInfo`](#classinfo) object for the declaring class (i.e. the class that declares the field).
  * **`.getModifiers()`** returns the field modifier bits as an `int`.
  * **`.getModifiersStr()`** returns the field modifiers as a `String` (e.g. `"public static"`).
  * **`.isPublic()`** returns `true` if the field is public.
  * **`.isStatic()`** returns `true` if the field is static.
  * **`.isFinal()`** returns `true` if the field is final.
  * **`.isTransient()`** returns `true` if the field is transient.
* **Type:**
  * **`.getTypeSignature()`** returns the type signature of the field (including any generic type parameters) as a [`TypeSignature`](#typesignature), if available, otherwise returns null.
    > 🛑 Currently ClassGraph makes no attempt to resolve type variables in the types of fields. If you need concrete types for a specific type context, you will need to do the type substitution yourself.
  * **`.getTypeDescriptor()`** returns the type descriptor of the field (without generic type parameters) as a [`TypeSignature`](#typesignature).
  * **`.getTypeSignatureOrTypeDescriptor()`** returns the type signature of the field, if available, otherwise returns the type descriptor.
* **Constant initializer value:**
  * **`.getConstantInitializerValue()`** if this is a `static final` field, and it is initialized with a constant literal value, and `ClassGraph#enableStaticFinalFieldConstantInitializerValues()` was called, this returns the constant initializer value.
* **Annotations:**
  * **`.getAnnotationInfo()`** returns the annotations on this field as an [`AnnotationInfoList`](#annotationinfolist).
  * **`.hasAnnotation(String annotationName)`** returns `true` if the field has the named annotation.
  * **`.getAnnotationInfo(String annotationName)`** returns the [`AnnotationInfo`](#annotationinfo) object for the named field annotation, or null if none.
* **Classloading / reflection:**
  * **`.loadClassAndGetField()`** loads the defining class, then gets the `java.lang.reflection.Field` object for this field.

### `FieldInfoList`

Extends `ArrayList<FieldInfo>` with the following convenience methods:

* **`.asMap()`** returns the `FieldInfoList` as a `Map<String, FieldInfo>` mapping the field name to the corresponding [`FieldInfo`](#fieldinfo) object.
* **`.getNames()`** returns a list of the names of the fields in this list as a `List<String>`.
* **`.getAsStrings()`** returns a list of the result of calling `.toString()` on each [`FieldInfo`](#fieldinfo) object in this list, producing a `List<string>` of `String` representations of each field, including annotations, modifiers, generic type params, and field name.
* **`.containsName(String fieldName)`** returns `true` if a field of the given name is contained in this list.
* **`.get(String fieldName)`** returns the [`FieldInfo`](#fieldinfo) object in this list with the requested name, if present, otherwise returns null.
* **`.filter(FieldInfoFilter filter)`** returns a `FieldInfoList` that is a subset of the original list, obtained by applying the given filter predicate to each [`FieldInfo`](#fieldinfo) object in the list.
  * **`FieldInfoFilter`** is a `FunctionalInterface` with the single abstract method `boolean accept(FieldInfo fieldInfo)`.

## Annotations

### `AnnotationInfo`

Holds information about one concrete annotation instance, for an annotation on a class, field, method, or method parameter.  Obtained by calling `ClassInfo#getAnnotationInfo()`, `FieldInfo#getAnnotationInfo()`, `MethodInfo#getAnnotationInfo()`, and `MethodParameterInfo#getAnnotationInfo()`.

This is the information about a *concrete* annotation in the sense that it contains information not just about the annotating class, but also the specific annotation parameters, which may or may not override default annotation parameter values associated with the annotation class.

* **Properties:** (N.B. call `.enableAnnotationInfo()` before `.scan()` to enable annotation scanning, and call `.ignoreAnnotationVisibility()` if you want to scan non-public annotations.)
  * **`.getName()`** returns the name of the annotation as a `String`.
  * **`.getClassInfo()`** returns the [`ClassInfo`](#classinfo) object for the annotation class.
  * **`.isInherited()`** returns `true` if the annotation is meta-annotated with `@Inherited`, which means the annotation is inherited by the subclasses of annotated classes.
* **Parameters:**
  * **`.getParameterValues()`** returns the parameter values of this annotation (including possibly-overridden default parameter values) as a `List` of [`AnnotationParameterValue`](#annotationparametervalue) objects.
  * **`.getDefaultParameterValues()`** returns the default parameter values of associated with the annotation class returned by `.getClassInfo()`, as a `List` of [`AnnotationParameterValue`](#annotationparametervalue) objects.

### `AnnotationParameterValue`

Holds an annotation parameter name and value.

* **`.getName()`** returns the name of the annotation parameter as a `String`.
* **`.getValue()`** returns the annotation parameter value as an `Object`. May be one of the following types:
  * `String` for string constants
  * `Integer`, `Long`, `Short`, `Boolean`, `Character`, `Float`, `Double` or `Byte` for primitive-typed constants
  * [`AnnotationEnumValue`](#annotationenumvalue) for enum constants
  * [`AnnotationClassRef`](#annotationclassref) for `Class<?>` references within annotations
  * [`AnnotationInfo`](#annotationinfo) for nested annotations
  * An array, with element type matching one of the types in this list, for array annotation parameter types.

### `AnnotationEnumValue`

Represents an enum constant in an annotation parameter value.

* **`.getClassName()`** returns the name of the enum class as a `String`.
* **`.getValueName()`** returns the name of the enum constant value as a `String`.
* **`.getName()`** returns the fully-qualified name of the enum const value (i.e. `getClassName() + "." + getConstValueName()`) as a `String`.
* **`.loadClassAndReturnConstValue()`** loads the enum class, if it has not yet been loaded, instantiates the enum constants, and returns the enum constant value represented by this [`AnnotationEnumValue`](#annotationenumvalue).
  > 🛑 Make sure that you are not trying to load classes after the [`ScanResult`](#scanresult) goes out of scope or `ScanResult#close()` is called. The [`ScanResult`](#scanresult) must still exist for classloading to succeed.
  * **`.loadClassAndReturnConstValue(boolean ignoreExceptions)`** loads the enum class and returns the enum constant value, as above, but also allows you to ignore classloading exceptions (if there is an exception, it returns null instead).

### `AnnotationClassRef`

Represents a `Class<?>` reference in an annotation parameter value.

* **`.getName()`** returns the name of the referenced class as a `String`.
* **`.getClassInfo()`** returns the [`ClassInfo`](#classinfo) object for the referenced class, if the referenced class was encountered during scanning (causing a [`ClassInfo`](#classinfo) object to be created for it), otherwise returns null if the referenced class is an "external class" that was not encountered during scanning. Even if `.getClassInfo()` returns null, `.loadClass()` may still be able to load the class by name.
* **`.loadClass()`** loads the referenced class, if it has not yet been loaded, and returns a `Class<?>` reference for the loaded class.
  > 🛑 Make sure that you are not trying to load classes after the [`ScanResult`](#scanresult) goes out of scope or `ScanResult#close()` is called. The [`ScanResult`](#scanresult) must still exist for classloading to succeed.
  * **`.loadClass(boolean ignoreExceptions)`** loads the referenced class, as above, but also allows you to ignore classloading exceptions (if there is an exception, it returns null instead).

### `AnnotationInfoList`

Extends `ArrayList<AnnotationInfo>` with the following convenience methods:

* **`.asMap()`** returns the `AnnotationInfoList` as a `Map<String, AnnotationInfo>` mapping the annotation name to the corresponding [`AnnotationInfo`](#annotationinfo) object.
* **`.getNames()`** returns a list of the names of the annotations in this list, as a `List<String>`.
* **`.getAsStrings()`** returns a list of the result of calling `.toString()` on each [`AnnotationInfo`](#annotationinfo) object in this list, producing a `List<string>` of `String` representations of each annotation, including annotation parameters, etc.
* **`.containsName(String annotationName)`** returns `true` if the annotation of the given name is contained in this list.
* **`.get(String annotationName)`** returns the [`AnnotationInfo`](#annotationinfo) object in this list with the requested name, if present, otherwise returns null.
* **`.filter(AnnotationInfoFilter filter)`** returns an `AnnotationInfoList` that is a subset of the original list, obtained by applying the given filter predicate to each [`AnnotationInfo`](#annotationinfo) object in the list.
  * **`AnnotationInfoFilter`** is a `FunctionalInterface` with the single abstract method `boolean accept(AnnotationInfo annotationInfo)`.

## Type signatures

Internal type signature and type descriptor strings (like `"Ljava/lang/String;"`) are parsed by ClassGraph into a hierarchy of type signature objects.

### `TypeSignature`

A parsed type signature or type descriptor. Subclasses are [`ReferenceTypeSignature`](#referencetypesignature) and [`BaseTypeSignature`](#basetypesignature).

### `ReferenceTypeSignature`

A type signature for a reference type. Subclasses are [`ClassRefOrTypeVariableSignature`](#classrefortypevariablesignature) and [`ArrayTypeSignature`](#arraytypesignature).

### `ClassRefOrTypeVariableSignature`

A type signature for a reference type. Subclasses are [`ClassRefTypeSignature`](#classreftypesignature) and [`TypeVariableSignature`](#typevariablesignature).

### `ClassTypeSignature`

* **`.getTypeParameters`** returns the type parameters of the class as a `List` of [`TypeParameter`] objects.
* **`.getSuperclassSignature()`** returns a [`ClassRefTypeSignature`](#classreftypesignature) for the superclass of this class.
* **`.getSuperinterfaceSignatures()`** returns a `List` of [`ClassRefTypeSignature`](#classreftypesignature) objects for the interfaces implemented by this class.

### `ClassRefTypeSignature`

* **`.getBaseClassName()`** returns the base name of the referenced class (without suffixes or type arguments).
* **`.getFullyQualifiedClassName()`** returns the fully-qualified name of the referenced class (with suffixes, but without type arguments).
* **`.getTypeArguments()`** returns the type arguments of the class reference as a `List` of [`TypeArgument`](#typeargument) objects.
* **`.getSuffixes`** returns the class suffixes (for inner classes).
* **`.getSuffixTypeArguments`** returns the type arguments of the class reference as a `List` of `List`s of [`TypeArgument`](#typeargument) objects, one list for each suffix.
* **`.getClassInfo()`** returns the [`ClassInfo`](#classinfo) object for the referenced class, if the referenced class was encountered during scanning (causing a [`ClassInfo`](#classinfo) object to be created for it), otherwise returns null if the referenced class is an "external class" that was not encountered during scanning. Even if `.getClassInfo()` returns null, `.loadClass()` may still be able to load the class by name.
* **`.loadClass()`** loads the referenced class, if it has not yet been loaded, and returns a `Class<?>` reference for the loaded class.
  > 🛑 Make sure that you are not trying to load classes after the [`ScanResult`](#scanresult) goes out of scope or `ScanResult#close()` is called. The [`ScanResult`](#scanresult) must still exist for classloading to succeed.
  * **`.loadClass(boolean ignoreExceptions)`** loads the referenced class, as above, but also allows you to ignore classloading exceptions (if there is an exception, it returns null instead).

### `TypeArgument`

* **`.getWildCard()`** returns a `Wildcard` enum value, which can be one of the values `NONE`, `ANY` (i.e. `?` in Java syntax), `EXTENDS` and `SUPER`.
* **`.getTypeSignature()`** returns a [`ReferenceTypeSignature`](#referencetypesignature) for the type bounded by the wildcard.

### `TypeVariableSignature`

* **`.getName()`** returns the name of the type variable (e.g. `"T"`) as a `String`.
* **`.resolve()`** looks up a type variable (e.g. `T`) in the defining method (or if that fails, looks up a type variable in the enclosing class), and returns the [`TypeParameter`](#typeparameter) with the same name (e.g. `T extends com.xyz.Cls`).

### `TypeParameter`

* **`.getName()`** returns the type parameter identifier (e.g. `"T"`) as a `String`.
* **`.getClassBound()`** returns the type parameter class bound as a [`ReferenceTypeSignature`](#referencetypesignature). May be null if there is no class bound.
* **`.getInterfaceBounds()`** returns the type parameter interface bounds as a `List` of [`ReferenceTypeSignature`](#referencetypesignature) objects. Returns the empty list if there are no interface bounds.

### `ArrayTypeSignature`

* **`.getElementTypeSignature()`** returns the element type of the array.
* **`.getNumDimensions()`** returns the number of dimensions of the array.

### `BaseTypeSignature`

* **`.getType()`** returns `int.class`, `long.class`, `short.class`, `double.class`, `float.class`, `char.class`, `boolean.class`, `byte.class`, or `void.class`.
* **`.getTypeStr()`** retuns `"int"`, `"long"`, `"short"`, `"double"`, `"float"`, `"char"`, `"boolean"`, `"byte"` or `"void"`.

### `MethodTypeSignature`

* **`.getTypeParameters`** returns the type parameters of the class as a `List` of [`TypeParameter`] objects.
* **`.getResultType()`** returns a [`TypeSignature`](#typesignature) for the result type of the method.
* **`.getThrowsSignatures()`** returns a `List` of [`ClassRefOrTypeVariableSignature`](#classrefortypevariablesignature) objects for any exceptions or errors that can be thrown by the method.
* To obtain method parameter type signatures, first call `MethodInfo#getParameterInfo()` to obtain an array of [`MethodParameterInfo`](#methodparameterinfo) objects, one per method parameter, and then call `MethodParameterInfo#getTypeSignatureOrTypeDescriptor()`.

# Resource scan results

### `Resource`

A reference to a file found within a classath directory or jarfile, or within a module. Obtained by calling `ScanResult#getAllResources()` and related methods.

In addition to optionally scanning classes on the classpath, ClassGraph always records the names of all resources (files) encountered in whitelisted packages during the scan (including classfiles and non-class files). The content of any resource file, or resource files with paths matching a certain pattern, can be read after the scan.

Behind the scenes, ClassGraph tries to open resources as memory-mapped file channel wherever possible for speed, while transparently translating from the fastest available API for accessing any given resource to whichever API mechanism you want to use to read the resource, allowing you to access the resource as either an `InputStream`, `ByteBuffer` or `byte[]` array, in the fastest way possible.

* **Reading resource metadata:**
  * **`.getPath()`** returns the path of the resource, relative to the package root, as a `String`. For example, for a resource path of `BOOT-INF/classes/com/xyz/resource.xml` and a package root of `BOOT-INF/classes/`, returns `com/xyz/resource.xml`.
  * **`.getPathRelativeToClasspathElement()`** returns the path of the resource relative to the classpath element (instead of relative to the package root) as a `String`. For example, for a resource path of `BOOT-INF/classes/com/xyz/resource.xml`, returns `BOOT-INF/classes/com/xyz/resource.xml`, even if the package root is `BOOT-INF/classes/`.
  * **`.getURL()`** returns a `URL` for the resource.
  * **`.getClasspathElementFile()`** returns a `File` for the classpath element containing the resource, or null if the resource was contained in a module.
  * **`.getClasspathElementURL()`** returns a `URL` for the classpath element containing the resource.
  * **`.getModuleRef()`** returns a [`ModuleRef`](#moduleref) for the module containing the resource, or null if the resource was contained in a directory or jarfile on the traditional classpath.
  * **`.getLength()`** returns the length of the resource in bytes, or `-1` if unknown. The value generally remains unknown until `.open()` or `.read()` is called.
* **Reading resource content:**
  > 💡 The best way to read from resources is by filtering a [`ResourceList`](#resourcelist) for resources with paths of interest, then calling `.forEachByteArray(ByteArrayConsumer)`, `.forEachInputStream(InputStreamConsumer)`, or `.forEachByteBuffer(InputStreamConsumer)`, since these all properly close the `Resource` after the consumer has read from the resource.

  > 💡 However, if you want to read the contents of a `Resource` manually, using one of the following methods, don't forget to call `Resource#close()` when you have finished reading from the resource.

  > 💡 ClassGraph will transparently translate the mechanism for accessing the underlying resource type (whether the resource is a file in a directory, or an entry in a jarfile, or a resource in a module) to `ByteBuffer`, `InputStream` or `byte[]` array, in the most efficient manner possible.
  * **`.open()`** opens the resource as an `InputStream`.
  * **`.read()`** opens the resource as a `ByteBuffer`.
  * **`.load()`** loads the entire content of the resource as a `byte[]` array.
  * **`.close()`** closes the underlying `InputStream` or releases/unmaps the underlying `ByteBuffer` for the `Resource`.

### `ResourceList`

Extends `ArrayList<Resource>` with the following convenience methods:

* **Converting to `Map`:**
  * **`.asMap()`** returns the `ResourceList` as a `Map<String, ResourceList>` mapping a [`Resource`](#resource) path to a `ResourceList` of resources with that path. If the resource path is duplicated across different classpath elements, the `ResourceList` in the map values may contain more than one elemnet. See also `.findDuplicatePaths()`.
* **Reading resource metadata for each [`Resource`](#resource) in the list:**
  * **`.getPaths()`** returns a list of the paths of resources in this list relative to the package root, by calling `.getPath()` for each [`Resource`](#resource) in the list. Returns a `List<String>`.
  * **`.getPathsRelativeToClasspathElement()`** returns a list of the paths of resources in this list relative to the classpath element (instead of relative to the package root) by calling `.getPathRelativeToClasspathElement()` for each [`Resource`](#resource) in the list. Returns a `List<String>`.
  * **`.getURLs()`** returns a list of the URLs of resources in this list, as a `List<URL>`.
  * **`.getAsStrings()`** returns a list of the result of calling `.toString()` on each [`Resource`](#resource) object in this list, producing a `List<string>` of `String` representations of each [`Resource`](#resource) location.
* **Filtering [`Resource`](#resource) elements:**
  * **`.filter(ResourceFilter filter)`** returns a `ResourceList` that is a subset of the original list, obtained by applying the given filter predicate to each [`Resource`](#resource) in the list.
    * **`ResourceFilter`** is a `FunctionalInterface` with the single abstract method `boolean accept(Resource resource)`.
  * **`.classFilesOnly()`** returns a `ResourceList` that is the subset of the original list whose [`Resource`](#resource) paths end with ".class". 
  * **`.nonClassFilesOnly()`** returns a `ResourceList` that is the subset of the original list whose [`Resource`](#resource) paths do not end with ".class".
* **Finding resources with duplicate paths:**
  * **`.findDuplicatePaths()`** returns all [`Resource`](#resource) elements in this `ResourceList` with duplicated paths, as a `List<Entry<String, ResourceList>>` set of `Entry` pairs, with the  path as the key, and the `ResourceList` (consisting of two or more [`Resource`](#resource) elements) as the value.
* **Reading content of each [`Resource`](#resource) in the list:**
  > 💡 ClassGraph will transparently translate the mechanism for accessing the underlying resource type (whether the resource is a file in a directory, or an entry in a jarfile, or a resource in a module) to `ByteBuffer`, `InputStream` or `byte[]` array, in the most efficient manner possible.
  * **`.forEachByteArray(ByteArrayConsumer byteArrayConsumer)`** loads the complete content of each resource in the list, calls the `ByteArrayConsumer` with the content, then calls `Resource#close()` to clean up resources.
    * **`ByteArrayConsumer`** is a `FunctionalInterface` with the single abstract method `void accept(final Resource resource, final byte[] byteArray)`
  * **`.forEachInputStream(InputStreamConsumer InputStreamConsumer)`** opens each resource in the list as an `InputStream`, calls the `InputStreamConsumer` with the content, then calls `Resource#close()` to close the `InputStream`.
    * **`InputStreamConsumer`** is a `FunctionalInterface` with the single abstract method `void accept(final Resource resource, final InputStream inputStream)`
  * **`.forEachByteBuffer(InputStreamConsumer ByteBufferConsumer)`** opens each resource in the list as a `ByteBuffer` (memory-mapped if possible), calls the `ByteBufferConsumer` with the content, then calls `Resource#close()` to release the `ByteBuffer`.
    * **`ByteBufferConsumer`** is a `FunctionalInterface` with the single abstract method `void accept(final Resource resource, final ByteBuffer byteBuffer)`

# Advanced

### Advanced `ClassGraph` configuration options

The following methods can be called on the `ClassGraph` instance before calling `.scan()`:

* **`.enableExternalClasses()`** causes "external classes" to be returned in [`ClassInfoList`](#classinfolist) lists (i.e. classes that were not in a whitelisted package, but were referred to in a whitelisted class' classfile, as a superclass, implemented interface, or annotation).
* **`.disableRuntimeInvisibleAnnotations()`** causes only annotations with `RetentionPolicy.RUNTIME` to be scanned.
* **`.initializeLoadedClasses()`** causes classes to be initialized when they are loaded, using `ClassInfo#loadClass()` or similar. By default, classes are loaded but not initialized.
* **`.removeTemporaryFilesAfterScan()`** causes temporary files (most often, nested jars that were extracted to temporary files) to be removed before the [`ScanResult`](#scanresult) is returned. You can use this if you need to scan many times, but don't want to wait until you call `ScanResult#close()` or the JVM shuts down before temporary files are cleaned up. May prevent `ClassInfo#loadClass()` from working.
* **`.stripZipSFXHeaders()`** causes zip self-extracting archive headers to be removed (and the embedded zipfile to be copied to a temporary file) before jarfiles are opened.
* **`.registerClassLoaderHandler(ClassLoaderHandler customClassLoaderHandler)`** registers a custom handler for a `ClassLoader` for which ClassGraph does not know how to fetch the classpath.

## Reading modules directly

You can get a list of visible modules by calling

```java
List<ModuleRef> modules =
    new ClassGraph()
        .enableSystemPackages() // Optional, to return system modules
        .getModules();
```

Or you can call `scanResult.getModules()` after a scan has completed, to get a list of the modules that were scanned.

Two reflection-based wrapper classes are provided for accessing modules, `ModuleRef` which proxies calls to `ModuleReference`, and `ModuleReaderProxy` which proxies calls to `ModuleReader`, for backwards compatibility when compiling code for JDK 7 and JDK 8. These proxy classes provide some additional convenience methods over the JDK versions they wrap.

#### `ModuleRef`

Holds a reference to a module. This is an introspection-based wrapper for JPMS' `ModuleReference` class (for a `ResolvedModule`, which may be opened etc.).

* **`.getName()`** returns the name of the module as a `String`.
* **`.getRawVersion()`** returns the raw version of the module as a `String`, or null if there was no version information available.
* **`.getLocation()`** returns the location of the module as a `URI`.
* **`.getPackages()`** returns the packages in the module as a `List<String>`. (Does not include non-package directories.)
* **`.isSystemModule()`** returns true if this is a system module (i.e. `java.*`, `jdk.*`, `javax.*`, `oracle.*`, etc.)
* **`.open()`** returns a [`ModuleReaderProxy`](#modulereaderproxy) that can be used to read from the module. Make sure you call `.close()` on the [`ModuleReaderProxy`](#modulereaderproxy) when you have finished.

#### `ModuleReaderProxy`

Holds a reference to a module reader. This is an introspection-based wrapper for JPMS' `ModuleReader` class. This wrapper gives backwards compatibility with JDK 7 and JDK 8.

* **`.list()`** returns the resource paths in the module as a `List<String>`.
* **`.open(String path)`** opens the resource with the given path as an `InputStream`. Make sure you call `close()` on this `InputStream` when you have finished.
* **`.read(String path)`** opens the resource with the given path as a `ByteBuffer`. Make sure you call `.release(byteBuffer)`when you have finished.
* **`.release(ByteBuffer byteBuffer)`** releases a `ByteBuffer` after it was allocated by calling `.read(String path)`.
* **`.close()`** closes the `ModuleReader`. Make sure you call this method when you have finished with the [`ModuleReaderProxy`](#modulereaderproxy).
