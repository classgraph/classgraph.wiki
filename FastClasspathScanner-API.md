This documentation is for Version 4 of FastClasspathScanner. [See here](https://github.com/lukehutch/fast-classpath-scanner/releases/tag/fast-classpath-scanner-4.0.0-beta-1) for information on porting, and for info on how to obtain the Version 3 documentation.

When FastClasspathScanner scans the classpath or module path, it produces [`ClassInfo`](#classinfo), [`MethodInfo`](#methodinfo), [`FieldInfo`](#fieldinfo) and [`AnnotationInfo`](#annotationinfo) objects for any classfiles that are scanned. These wrapper objects store information about class metadata and class relationships, without requiring the classes to be loaded. FastClasspathScanner reads the classfile bytecode format directly in order to create these wrapper objects.

FastClasspathScanner also produces [`Resource`](#resource) objects for all resource files that are found during the scan. These can be used to open or load resource files from the classpath.

## General usage pattern

1. **Create a new `FastClasspathScanner()` instance**, and configure it for scanning:
    * Optionally call `.verbose()` to enable verbose logging to stderr.
    * Enable classfile scanning, if you want to scan classes -- in the simplest case, call `.enableAllInfo()` to enable the scanning of classes, methods, fields, and annotations.
    * Call `.whitelistPackages(String... packages)` to whitelist specific packages to scan. If you don't whitelist packages to scan, all packages will be scanned.
3. **Perform the scan, by calling `.scan()`**, to produce a [`ScanResult`](#scanresult) object.
4. **Query the [`ScanResult`](#scanresult) object:**
    * Get [`ClassInfoList`](#classinfolist) lists of [`ClassInfo`](#classinfo) objects for classes of interest
      * Query the [`ClassInfo`](#classinfo) objects for class properties or class relationships of interest.
    * **And/or:** Get [`ResourceList`](#resourcelist) lists of [`Resource`](#resource) objects for resources (files) that match a given path, filename, or file extension.
      * For [`Resource`](#resource) objects with matching paths, open the resource as a `ByteBuffer` or `InputStream`, or read the contents into a `byte[]` array.

Note that you can scan either at runtime (the normal usecase), or [at build time](https://github.com/lukehutch/fast-classpath-scanner/wiki/Build-Time-Scanning) (for faster startup speed, or to support Android, since it does not use the standard Java bytecode format).

## Example usage

### Find classes annotated with `com.xyz.Route`

From a [`ScanResult`](#scanresult), you can query for classes of a given type, producing a [`ClassInfoList`](#classinfolist), consisting of [`ClassInfo`](#classinfo) objects:

```java
ScanResult scanResult =
    new FastClasspathScanner()
        .verbose()             // Enable verbose logging
        .enableAllInfo()       // Scan classes, methods, fields, annotations
        .whitelistPackages("com.xyz")    // Scan com.xyz and subpackages
        .scan();
ClassInfoList namesOfClassesWithRouteAnnotation =
        scanResult.getClassesWithAnnotation("com.xyz.Route");
```

### Find the names of classes that implement interface `com.xyz.Widget`

For convenience, you can get a list of class names from a [`ClassInfoList`](#classinfolist) by calling the `.getNames()` method:

```java
ClassInfoList widgetClasses =
    new FastClasspathScanner()
        .enableAllInfo()
        .whitelistPackages("com.xyz")
        .scan()
        .getClassesImplementing("com.xyz.Widget");
List<String> widgetClassNames = widgetClasses.getNames();
```

### Get `Class<?>` references for subclasses of `com.xyz.Control`

You can get `Class<?>` references from [`ClassInfo`](#classinfo) objects by calling the `.loadClass()` method, or from a [`ClassInfoList`](#classinfolist) by calling the  `.loadClasses()` method:

> 🛑 N.B. You should do all classloading through FastClasspathScanner, using `ClassInfo#loadClass()` or `ClassInfoList#loadClasses()`, and never using `Class.forName(className)`, otherwise you may end up with some classes loaded by the context classloader, and some by another classloader (FastClasspathScanner may need to create its own custom classloader to load classes from some jarfiles). This can cause `ClassCastException` or other problems at weird places in your code.

```java
ClassInfoList controlClasses =
    new FastClasspathScanner()
        .enableAllInfo()
        .whitelistPackages("com.xyz")
        .scan()
        .getSubclasses("com.xyz.Control");
List<Class<?>> controlClassRefs = controlClasses.loadClasses();
```

### Find methods, fields, and annotations for class `com.xyz.Form`

From a [`ClassInfo`](#classinfo) object, you can fetch a [`MethodInfoList`](#methodinfolist) of [`MethodInfo`](#methodinfo) objects, a [`FieldInfoList`](#fieldinfolist) of [`FieldInfo`](#fieldinfo) objects, and/or an [`AnnotationInfoList`](#annotationinfolist) of [`AnnotationInfo`](#annotationinfo) objects, which respectively provide information about the methods, fields and annotations of the class.

```java
ScanResult scanResult =
    new FastClasspathScanner()
        .enableAllInfo()
        .whitelistPackages("com.xyz")
        .scan();
ClassInfo form = scanResult.getClassInfo("com.xyz.Form");
if (form != null) {
   MethodInfoList formMethods = form.getMethodInfo();
   FieldInfoList formFields = form.getFieldInfo();
   AnnotationInfoList formAnnotations = form.getAnnotationInfo();
   // ...
}
```

### Find subclasses of `com.xyz.Box` with annotation `com.xyz.Checked`

This is compound query that requires a Boolean "**and**" operator. There is more than one way to accomplish this:

#### (1) Using `ClassInfo#intersect(ClassInfo)`:

[`ClassInfoList`](#classinfolist) provides union ("**and**"), intersection ("**or**"), and set difference / exclusion ("**and-not**") operators:

```java
ScanResult scanResult =
    new FastClasspathScanner()
        .enableAllInfo()
        .whitelistPackages("com.xyz")
        .scan();
ClassInfoList boxes = scanResult.getSubclasses("com.xyz.Box");
ClassInfoList checked = scanResult.getClassesWithAnnotation("com.xyz.Checked");
ClassInfoList checkedBoxes = boxes.intersect(checked);
```

#### (2) Using `ClassInfo#filter(ClassInfoFilter)`:

Equivalently, you could also apply a filter predicate to a [`ClassInfoList`](#classinfolist) to produce a new [`ClassInfoList`](#classinfolist) contanining a selected subset of elements:

```java
ClassInfoList checkedBoxes =
    new FastClasspathScanner()
        .enableAllInfo()
        .whitelistPackages("com.xyz")
        .scan()
        .getSubclasses("com.xyz.Box")
        .filter(classInfo -> classInfo.hasAnnotation("com.xyz.Checked"));
```

### Find the direct subclasses of `com.xyz.Box`

The `ClassInfoList#directOnly()` method restricts a list of [`ClassInfo`](#classinfo) objects to only those in *direct relationship*, given the relationship type that produced the [`ClassInfoList`](#classinfolist). For example, to restrict the list of subclasses of `com.xyz.Box` to just the direct subclasses, and not subclasses of the subclasses:

```java
ClassInfoList directBoxes =
    new FastClasspathScanner()
        .enableAllInfo()
        .whitelistPackages("com.xyz")
        .scan()
        .getSubclasses("com.xyz.Box")
        .directOnly();
```

### Read the content of all XML resource files in `META-INF/config`

This is a different type of query that finds resources with a matching file path, rather than classes based on class properties.

`.enableAllInfo()` is not needed if you are only scanning resources. Also, you can specify the whitelist using path separators (`/`) rather than package separators (`.`) by calling `.whitelistPaths()` rather than `.whitelistPackages()`. (Path and package whitelists work the same way internally, you can just choose one way or the other of specifying the whitelist/blacklist. However, calling `.whitelistPackages()` also implicitly enables classfile scanning, so if you only need to scan for resource files, make sure you call `.whitelistPaths()` and not `.whitelistPackages()`.)

```java
Map<String, String> pathToFileContent = new HashMap<>();
new FastClasspathScanner()
    .whitelistPaths("META-INF/config")
    .scan()
    .getResourcesWithExtension("xml")
    .forEachByteArray((Resource res, byte[] fileContent) -> {
        pathToFileContent.put(res.getPath(), new String(fileContent));
    });
```

## Configuring the `FastClasspathScanner` instance

After instantiating a `new FastClasspathScanner()`, you can call the following methods. (Methods return `this` for method chaining, so you can call several of these methods in succession.)

* **Logging:**
  * **`.verbose()`** enables logging to stderr.
* **Enabling class scanning:**
  > 💡 By default, classfiles are not scanned. You must call one or more of the methods below to enable classfile scanning. (Whitelisting packages or classes also implicitly calls `.enableClassInfo()`, see below.)

  > 💡 Resources are always scanned. If you only need to scan resources and not classes, then for speed, you should not call any of the following methods, and you should use `.whitelistPaths()` rather than `.whitelistPackages()`, so that classfile scanning is not enabled.
  * **`.enableAllInfo()`** calls each of the following eight methods for convenience. (You can instead call just the methods you need, to increase scanning speed.)
    * **`.enableClassInfo()`** enables the scanning of classes.
      * **`.ignoreClassVisibility()`** ignores class visibility modifiers (by default only public classes are scanned).
    * **`.enableFieldInfo()`** enables the scanning of fields within classes.
      * **`.ignoreFieldVisibility()`** ignores field visibility modifiers (by default only public fields are scanned).
      * **`.enableStaticFinalFieldConstantInitializerValues()`** enables the scanning of constant initializer values assigned to static final fields in classes.
    * **`.enableMethodInfo()`** enables the scanning of methods within classes.
      * **`.ignoreMethodVisibility()`** ignores method visibility modifiers (by default only public methods are scanned).
    * **`.enableAnnotationInfo()`** enables the scanning of annotations (class annotations, method annotations, method parameter annotations, and field annotations).
* **Whitelisting / blacklisting:** If no whitelist criteria are provided, all packages/paths are scanned.
  > 💡 **If no packages, classes or paths are whitelisted, then all packages or paths are scanned.** Note that package and path whitelisting work the same internally, they just accept different separator characters.

  > 💡 However, **`.whitelistPackages()` also implicitly enables classfile scanning**, so if you only need to scan for resources and not classes, make sure you call `.whitelistPaths()` and not `.whitelistPackages()`.
  * **Packages:** You can specify whitelist criteria using the package separator characer, `'.'` (useful for classfile scanning):
    > 🛑 **IMPORTANT:** It is usually a bad idea to use a `Class<?>` reference to produce package names for whitelisting, e.g. by calling `scanner.whitelistPackages(MyClass.class.getPackage().getName())`. The reason is that any use of a `Class<?>` reference causes the class to be loaded, and it is possible to end up in a situation where one class in a package (here `MyClass`) is loaded by the classloader for the context that FastClasspathScanner is running in, but the classes returned by `ClassInfo#loadClass()` are loaded by a different classloader. This can lead to a `ClassCastException`, where a subclass can't be cast to its own superclass. The recommendation is to only ever whitelist packages using constant literal package name strings, and do 100% of classloading through FastClasspathScanner methods like `ClassInfo#loadClass()`. (Yes, using constant literal class name strings will prevent refactoring from updating these class names, but it will save you from a range of weird exceptions.)
    * **`.whitelistPackages(String... packageNames)`** specifies packages to scan. May include a glob wildcard (`*`).
    * **`.whitelistPackagesNonRecursive(String... packageNames)`** specifies packages to scan, without recursing to sub-packages.
    * **`.blacklistPackages(String... packageNames)`** specifies packages that should not be scanned.
  * **Paths:** ...Or you can specify whitelist criteria using the path separator characer, `'/'` (useful for [`Resource`](#resource) scanning):
    * **`.whitelistPaths(String... paths)`** specifies paths to scan, relative to the package root of the classpath element. May include a glob wildcard (`*`).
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
    * **`.enableSystemPackages()`** enables system packages in JRE/JDK jars and modules to be scanned, e.g. the `rt.jar` JRE jar (for Java versions up to 8), the `java.*`, `jdk.*`, and `oracle.*` modules (for Java versions 9 or later), and all jars in the JRE/JDK `lib/` and `ext/` directories.
  * **Classpath element types:**
    * **`.disableJarScanning()`** causes jar classpath entries to not be scanned.
    * **`.disableDirScanning()`** causes directory classpath entries to not be scanned.
    * **`.disableModuleScanning()`** causes modules to not be scanned.
* **Manually overriding the classpath:** If needed, you can scan something other than the classpath.
  * **`.overrideClasspath(String|URL... classpath)`** allows you to specify which paths to scan, overriding the classpath.
  * **`.filterClasspathElements(ClasspathElementFilter filter)`** allows you to selectively include or exclude classpath elements before scanning.
  * **`.overrideClassLoaders(ClassLoader... classLoaders)`** allows you to choose which classLoaders to scan, overriding the context classloaders.

See also [Advanced FastClasspathScanner configuration options](#advanced-fastclasspathscanner-configuration-options) below.

## Starting the scan

With a configured `FastClasspathScanner` instance, you can call one of the following methods to start the scan.

* **Synchronous scanning (the standard scanning method):**
  > 💡 This causes FastClasspathScanner to scan in parallel with 6 threads, and blocks until scanning is complete.
  * **`.scan()`**, returns a [`ScanResult`](#scanresult).
* **Asynchronous scanning:**
  * **`.scanAsync(executorService, numParallelTasks)`**, returns a `Future<ScanResult>`.
  * **`.scanAsync(executorService, numParallelTasks, scanResultProcessor, failureHandler)`**, calls `scanResultProcessor` with the [`ScanResult`](#scanresult) on success, and `failureHandler` on failure.
* **Classpath resolution:**
  > 💡 Rather than perform a full scan, FastClasspathScanner can return all classpath elements resolved using FastClasspathScanner's support for [a wide range of classpath specification mechanisms](https://github.com/lukehutch/fast-classpath-scanner#classpath-specification-mechanisms-handled-by-fastclasspathscanner). (N.B. these same four methods are defined in both `FastClasspathScanner` and [`ScanResult`](#scanresult).)
  * **`.getClasspath()`**, returns the classpath as a path `String` separated by `File.pathSeparatorChar`.
  * **`.getClasspathFiles()`**, returns the classpath as a `List<File>`.
  * **`.getClasspathURLs()`**, returns the classpath as a `List<URL>`.
  * **`.getModules()`**, returns the module path as a `List<ModuleRef>` of [`ModuleRef`](#moduleref) objects.

## Processing the result of the scan

The `.scan()` method produces a `ScanResult`, which can be queried for either classes or resources (or both).

### `ScanResult`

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
    > 🛑 **IMPORTANT:** It is usually a bad idea to use the name of a `Class<?>` reference as a query criterion, e.g. by calling `scanResult.getSubclasses(MySuperclass.class.getName())`. The reason is that any use of a `Class<?>` reference causes the class to be loaded, and it is possible to end up in a situation where the query class (here `MySuperclass`) is loaded by the classloader for the context that FastClasspathScanner is running in, but the classes returned by `ClassInfo#loadClass()` are loaded by a different classloader. This can lead to a `ClassCastException`, where a subclass can't be cast to its own superclass. The recommendation is to only ever refer to classes using constant literal class name strings, and do 100% of classloading through FastClasspathScanner methods like `ClassInfo#loadClass()`. (Yes, using constant literal class name strings will prevent refactoring from updating these class names, but it will save you from a range of weird exceptions.)
    * **`.getSubclasses(String className)`** returns a list of classes that extend the named class.
    * **`.getSuperclasses(String className)`** returns a list ofsuperclasses of the named class.
    * **`.getInterfaces(String className)`** returns a list ofinterfaces implemented by the named class or by one of its superclasses, if this is a standard class, or the superinterfaces extended by this interface, if this is an interface.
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
* **Serialization to JSON / deserialization from JSON:** A `ScanResult` can also be serialized/deserialized for build-time scanning or annotation processing, e.g. for providing Android compatibility, since FastClasspathScanner cannot read Dalvik classfiles. (Note though that if all you need is a list of classes that satisfy certain criteria, it is much more efficient to just store the list of class names of matching classes to a file, rather than the entire serialized `ScanResult`.) The serialized JSON can also be used for debugging, to quickly examine what FastClasspathScanner found through the scan.
  * **`scanResult.toJSON([int indentWidth])`** serializes the `ScanResult` to JSON.
  * **`ScanResult.fromJSON(String jsonStr)`** deserializes from a JSON string, returning a `ScanResult`.
* **Classpath resolution:** You can obtain a list of all the classpath elements that were scanned. (N.B. these same four methods are defined in both `FastClasspathScanner` and `ScanResult`.)
  * **`.getClasspath()`**, returns the classpath as a path `String` separated by `File.pathSeparatorChar`.
  * **`.getClasspathFiles()`**, returns the classpath as a `List<File>`.
  * **`.getClasspathURLs()`**, returns the classpath as a `List<URL>`.
  * **`.getModules()`**, returns the module path as a `List<ModuleRef>` of [`ModuleRef`](#moduleref) objects.

## Class scan result types

### `ClassInfo`

Holds information about a class.

* **Properties:**
  * **`.getName()`** returns the name of the class as a `String`.
    > 🛑 **IMPORTANT:** Do not try to do your own classloading using the class name, e.g. using `Class.forName(classInfo.getName())`. Each `ClassInfo` object has its own classloader associated with it, and in some cases, that classloader has been created dynamically (e.g. when scanning Spring-Boot jars on the classpath, but the scanner is not itself running within the Spring-Boot classloader). The correct way to load classes is by calling `ClassInfo#loadClass()`, or you can load a whole list of classes from a [`ClassInfoList`](#classinfolist) by calling `ClassInfoList#loadClasses()`.
  * **`.getModifiers()`** returns the class modifier bits as an `int`.
  * **`.getModifiersStr()`** returns the class modifiers as a `String` (e.g. `"public abstract"`).
  * **`.isPublic()`** returns `true` if the class is public.
  * **`.isAbstract()`** returns `true` if the class is abstract.
  * **`.isSynthetic()`** returns `true` if the class is synthetic.
  * **`.isStatic()`** returns `true` if the class is static.
  * **`.isFinal()`** returns `true` if the class is final.
  * **`.getTypeSignature()`** returns the type signature of the class (including any generic type parameters) as a [`ClassTypeSignature`](#classtypesignature), if available, otherwise returns null.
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
* **Standard classes:** Unless otherwise indicated, these methods return a [`ClassInfoList`](#classinfolist) consisting of `ClassInfo` objects matching the given criterion.
  * **`.getSubclasses()`** returns all subclasses of the class.
  * **`.getSuperclasses()`** returns all superclasses of the class.
  * **`.getSuperclass()`** returns the single direct superclasses of the class, as a `ClassInfo` object, or null if none.
  * **`.extendsSuperclass(superclassName)`** returns `true` if the class extends the named superclass.
* **Inner classes:**
  * **`.getInnerClasses()`** returns the inner classes within this class, if this class is an outer class.
  * **`.getOuterClasses()`** returns the outer classes enclosing this class, if this class is an inner class.
  * **`.getFullyQualifiedDefiningMethodName()`** returns the fully-qualified method name (as a `String`) for the method that defined this class, if this class is an anonymous inner class, otherwise returns null.
* **Interfaces:** Unless otherwise indicated, these methods return a [`ClassInfoList`](#classinfolist) consisting of `ClassInfo` objects matching the given criterion.
  * **`.getInterfaces()`** returns the list of interfaces implemented by this class or by one of its superclasses, if this is a standard class, or the superinterfaces extended by this interface, if this is an interface. Returns the empty list if none.
  * **`.implementsInterface(interfaceName)`** returns `true` if the class implements the named interface.
  * **`.getClassesImplementing()`** returns the list of the classes (and their subclasses) that implement this interface, if this is an interface, otherwise returns the empty list.
* **Annotations:** (N.B. call `.enableAnnotationInfo()` before `.scan()` to enable annotation scanning, and call `.ignoreClassVisibility()` if you want to scan non-public annotations.)
  * **`.getClassesWithAnnotation()`** if this class is an annotation, returns all classes that are annotated with this annotation, as a [`ClassInfoList`](#classinfolist) of `ClassInfo` objects.
  * **`.getAnnotations()`** returns all annotations on this class, as a [`ClassInfoList`](#classinfolist) of `ClassInfo` objects (these do not include specific annotation parameters of the annotations -- call `.getAnnotationInfo()` instead if you need annotation parameter values).
  * **`.hasAnnotation(String annotationName)`** returns `true` if this class has the named annotation.
  * **`.getAnnotationInfo()`** returns all annotations on this class, as an [`AnnotationInfoList`](#annotationinfolist) consisting of [`AnnotationInfo`](#annotationinfo) objects, which contain the specific annotation parameters of each annotation.
  * **`.getAnnotationDefaultParameterValues()`** if this is an annotation class, and it has default parameter values, returns the default parameter values as a `List` of [`AnnotationParameterValue`](#annotationparametervalue) objects.
* **Methods:** Unless otherwise indicated, these methods return a [`MethodInfoList`](#methodinfolist) consisting of [`MethodInfo`](#methodinfo) objects matching the given criterion. (N.B. call `.enableMethodInfo()` before `.scan()` to enable method scanning, and call `.ignoreMethodVisibility()` to scan non-public methods.)
  * **`.getMethodInfo()`** returns methods of the class that are not constructors.
  * **`.getMethodInfo(String methodName)`** returns methods with the given name in the class (constructors have the name `"<init>"`). May return more than one method, due to overloading.
  * **`.hasMethod(String fieldName)`** returns `true` if this class has a method with the given name.
  * **`.getConstructorInfo()`** returns constructors of the class.
  * **`.getMethodAndConstructorInfo()`** returns methods and constructors of the class.
  * **`.getMethodAnnotations()`** returns the union of classes annotating any methods in this class, as a [`ClassInfoList`](#classinfolist) of `ClassInfo` objects. These annotations do not contain specific annotation parameters -- call `.getAnnotationInfo()` on a [`MethodInfo`](#methodinfo) instance to get details on specific method annotation instances.
  * **`.hasMethodAnnotation(String methodName)`** returns `true` if this class has a method that has the named annotation.
  * **`.getClassesWithMethodAnnotation()`** if this is an annotation class, returns all classes that have this class as a method annotation, as a [`ClassInfoList`](#classinfolist) of `ClassInfo` objects.
* **Fields:** Unless otherwise indicated, these methods return a [`FieldInfoList`](#fieldinfolist) consisting of [`FieldInfo`](#fieldinfo) objects matching the given criterion. (N.B. call `.enableFieldInfo()` before `.scan()` to enable field scanning, and call `.ignoreFieldVisibility()` to scan non-public fields.)
  * **`.getFieldInfo()`** returns fields of the class.
  * **`.getFieldInfo(String fieldName)`** returns the field with the given name in the class as a [`FieldInfo`](#fieldinfo) object, or null if the named field doesn't exist.
  * **`.hasField(String methodName)`** returns `true` if this class has a field with the given name.
  * **`.getFieldAnnotations()`** returns the union of classes annotating any fields in this class, as a [`ClassInfoList`](#classinfolist) of `ClassInfo` objects. These annotations do not contain specific annotation parameters -- call `.getAnnotationInfo()` on a [`FieldInfo`](#fieldinfo) instance to get details on specific field annotation instances.
  * **`.hasFieldAnnotation(String annotationName)`** returns `true` if this class has a field that has the named annotation.
  * **`.getClassesWithFieldAnnotation()`** if this is an annotation class, returns all classes that have this class as a field annotation, as a [`ClassInfoList`](#classinfolist) of `ClassInfo` objects.
* **Classloading:**
    > 🛑 Only use the methods taking a `Class<T> superclassOrInterfaceType` parameter if the superclass or interface type is loaded by the same classloader as the loaded class, otherwise you will get a `ClassCastException`.
  * **`.loadClass()`** loads the class (if it is not already loaded), using the classloader associated with the classpath element where this classfile was found, and returns a `Class<?>` reference.
  * **`.loadClass(boolean ignoreExceptions)`** loads the class, returning a `Class<?>` reference, unless there was an exception while trying to load the class, and `ignoreExceptions` is true, in which case returns `null`.
  * **`.loadClass(Class<T> superclassOrInterfaceType)`** loads the class, casts the class reference to the requested superclass or interface type, and returns a `Class<T>` reference.
  * **`.loadClass(Class<T> superclassOrInterfaceType, boolean ignoreExceptions)`** loads the class, casts the class reference to the requested superclass or interface type, and returns a `Class<T>` reference. If `ignoreExceptions` is true, and an error occurs during either classloading or casting, returns `null`.

### `ClassInfoList`

Extends `ArrayList<ClassInfo>` with the following convenience methods:

* **Working with class names:**
  * **`.getNames()`** returns a list of the names of the classes in this list, as a `List<string>`.
  * **`.getAsStrings()`** returns a list of the result of calling `.toString()` on each [`ClassInfo`](#classinfo) object in this list, as a `List<string>` of `String` representations of each class, including annotations, modifiers, generic type params, class name, etc.
  * **`.containsName(String className)`** returns `true` if a class of the given name is contained in this list.
  * **`.get(String className)`** returns the [`ClassInfo`](#classinfo) object in this list with the requested name, if present, otherwise returns null.
* **Filtering by class type**
  * **`.getStandardClasses()`** returns the subset of [`ClassInfo`](#classinfo) objects in the list that are standard classes (i.e. not interfaces or annotations).
  * **`.getInterfaces()`** returns the subset of [`ClassInfo`](#classinfo) objects in the list that are standard interfaces (i.e. interfaces that are not annotations).
  * **`.getInterfacesAndAnnotations()`** returns the subset of [`ClassInfo`](#classinfo) objects in the list that are interfaces or annotations (annotations are interfaces, and can be implemented).
  * **`.getImplementedInterfaces()`** returns the subset of [`ClassInfo`](#classinfo) objects in the list that are "implemented interfaces", i.e. interfaces or annotations that have been implemented by some class.
  * **`.getAnnotations()`** returns the subset of [`ClassInfo`](#classinfo) objects in the list that are annotations.
  * **`.getEnums()`** returns the subset of [`ClassInfo`](#classinfo) objects in the list that are enums.
* **Filtering by predicate**
  * **`.filter(ClassInfoFilter filter)`** returns a `ClassInfoList` that is a subset of the original list, obtained by applying the given filter predicate to each [`ClassInfo`](#classinfo) in the list. There are a number of predicate methods in [`ClassInfo`](#classinfo) (starting with `is`, `has`, `extends`, and `implements`) that you can use in a `ClassInfoFilter`.
    * **`ClassInfoFilter`** is a `FunctionalInterface` with the single abstract method `boolean accept(ClassInfo classInfo)`.
* **Set operations**
  * **`.directOnly()`** returns the subset of [`ClassInfo`](#classinfo) items that were obtained by *direct relationship*. For example, `classInfo.getInterfaces()` returns all interfaces implemented by a class, but `classInfo.getInterfaces().directOnly()` returns only the interfaces *directly implemented* by the class.
  * **`.union(ClassInfoList... others)`** returns a `ClassInfoList` that is the union of this list and the others.
  * **`.intersect(ClassInfoList... others)`** returns a `ClassInfoList` that is the intersection of this list and the others.
  * **`.exclude(ClassInfoList other)`** returns a `ClassInfoList` that is the set difference of this list and the other (i.e. this \ other).
* **Classloading:**
    > 🛑 Only use the methods taking a `Class<T> superclassOrInterfaceType` parameter if the superclass or interface type is loaded by the same classloader as each of the loaded classes, otherwise you will get a `ClassCastException`.
  * **`.loadClasses()`** loads each class in the list, if not already loaded, using the classloader associated with the classpath element where this classfile was found, and returns a `List` of `Class<?>` references.
  * **`.loadClasses(boolean ignoreExceptions)`** loads each class in the class, returning a`List` of `Class<?>` references. If `ignoreExceptions` is true, silently skip adding entries to the list for any classes that cannot be loaded.
  * **`.loadClasses(Class<T> superclassOrInterfaceType)`** loads each class in the list, if not already loaded, casts each class reference to the requested superclass or interface type, and returns a list of `Class<T>` references.
  * **`.loadClass(Class<T> superclassOrInterfaceType, boolean ignoreExceptions)`** loads each class in the list, casting the class reference to the requested superclass or interface type, and returning a `List` of `Class<T>` references. If `ignoreExceptions` is true, silently skip adding entries to the list for any classes that cannot be loaded or cast to the superclass or interface type.
* **Generating a [GraphViz](https://www.graphviz.org/) .dot file for class graph visualization:** [(see example here)](https://raw.githubusercontent.com/lukehutch/fast-classpath-scanner/master/src/test/java/com/xyz/classgraph-fig.png)
  * **`.generateGraphVizDotFile(File outputFile)`** can be called on any `ClassInfoList` to generate a `.dot` file that can be fed into GraphViz (e.g. using `dot -Tsvg < classgraph.dot > classgraph.svg`) to visualize the relationships between the classes in the list.

### `MethodInfo`

Holds information about the methods in a class.

* **Properties:** (N.B. call `.enableMethodInfo()` before `.scan()` to enable method scanning, and call `.ignoreMethodVisibility()` if you want to scan non-public methods.)
  * **`.getName()`** returns the name of the method as a `String`.
  * **`.getDefiningClassName()`** returns the name of the class the method was defined in as a `String`.
  * **`.getDefiningClassInfo()`** returns the class the method was defined in as a [`ClassInfo`](#classinfo) object.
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
* **Parameters:**
  * **`.getParameterInfo()`** returns an array of [`MethodParameterInfo`](#methodparameterinfo) objects, one per method parameter, or an empty array, if the method has no parameters.
* **Type:**
  * **`.getTypeSignature()`** returns the type signature of the method (including any generic type parameters) as a [`MethodTypeSignature`](#methodtypesignature), if available, otherwise returns null.
  * **`.getTypeDescriptor()`** returns the type descriptor of the method (without generic type parameters) as a [`MethodTypeSignature`](#methodtypesignature).
  * **`.getTypeSignatureOrTypeDescriptor()`** returns the type signature of the method, if available, otherwise returns the type descriptor.
  * **`.getTypeSignatureOrTypeDescriptor().getResultType()`** returns the result type for the method, as a [`TypeSignature`](#typesignature).
  * **`.getParameterInfo()[parameterIndex].getTypeSignatureOrTypeDescriptor()`** returns the type of the parameter at index `parameterIndex` (assuming there is at least one parameter).
* **Annotations:**
  * **`.getAnnotationInfo()`** returns the annotations on this method as an [`AnnotationInfoList`](#annotationinfolist).

### `MethodParameterInfo`

Holds information about the parameters of a method.

* **`.getName()`** returns the method parameter name as a `String`.
* **`.getModifiers()`** returns the method parameter modifier bits as an `int`.
* **`.getModifiersStr()`** returns the method parameter modifiers as a `String`, e.g. `"final"`.
* **`.getTypeSignature()`** returns the type signature of the method parameter as a [`TypeSignature`](#typesignature), if available, otherwise returns null.
* **`.getTypeDescriptor()`** returns the type descriptor of the method parameter as a [`TypeSignature`](#typesignature).
* **`.getTypeSignatureOrTypeDescriptor()`** returns the type signature of the method parameter, if available, otherwise returns the type descriptor.
* **`.getAnnotationInfo()`** returns an array of `AnnotationInfo[]` objects for annotations on the method parameter, or the empty array if none.

### `MethodInfoList`

Extends `ArrayList<MethodInfo>` with the following convenience methods:

* **`.getNames()`** returns a list of the names of the methods in this list, as a `List<String>`.
* **`.getAsStrings()`** returns a list of the result of calling `.toString()` on each [`MethodInfo`](#methodinfo) object in this list, producing a `List<string>` of `String` representations of each method, including annotations, modifiers, generic type params, method name, method parameters, etc.
* **`.containsName(String methodName)`** returns `true` if a method of the given name is contained in this list.
* **`.get(String methodName)`** returns a new `MethodInfoList` consisting of the [`MethodInfo`](#methodinfo) objects in this list with the requested name, or the empty list if none. (There may be multiple methods in the list with a given name, due to overloading.)
* **`.getSingleMethod(String methodName)`** returns the single [`MethodInfo`](#methodinfo) object in this list with the requested name, if there is exactly one method with the requested name. Returns null if there are no methods with the requested name. Throws `IllegalArgumentException` if there are two or more methods with the requested name.
* **`.filter(MethodInfoFilter filter)`** returns a `MethodInfoList` that is a subset of the original list, obtained by applying the given filter predicate to each [`MethodInfo`](#methodinfo) object in the list.
  * **`MethodInfoFilter`** is a `FunctionalInterface` with the single abstract method `boolean accept(MethodInfo methodInfo)`.

### `FieldInfo`

Holds information about the fields in a class.

* **Properties:** (N.B. call `.enableFieldInfo()` before `.scan()` to enable field scanning, and call `.ignoreFieldVisibility()` if you want to scan non-public fields.)
  * **`.getName()`** returns the name of the field as a `String`.
  * **`.getDefiningClassName()`** returns the name of the class the field was defined in as a `String`.
  * **`.getDefiningClassInfo()`** returns the class the field was defined in as a [`ClassInfo`](#classinfo) object.
  * **`.getModifiers()`** returns the field modifier bits as an `int`.
  * **`.getModifiersStr()`** returns the field modifiers as a `String` (e.g. `"public static"`).
  * **`.isPublic()`** returns `true` if the field is public.
  * **`.isStatic()`** returns `true` if the field is static.
  * **`.isFinal()`** returns `true` if the field is final.
  * **`.isTransient()`** returns `true` if the field is transient.
* **Type:**
  * **`.getTypeSignature()`** returns the type signature of the field (including any generic type parameters) as a [`TypeSignature`](#typesignature), if available, otherwise returns null.
  * **`.getTypeDescriptor()`** returns the type descriptor of the field (without generic type parameters) as a [`TypeSignature`](#typesignature).
  * **`.getTypeSignatureOrTypeDescriptor()`** returns the type signature of the field, if available, otherwise returns the type descriptor.
* **Constant initializer value:**
  * **`.getConstantInitializerValue()`** if this is a `static final` field, and it is initialized with a constant literal value, and `FastClasspathScanner#enableStaticFinalFieldConstantInitializerValues()` was called, this returns the constant initializer value.
* **Annotations:**
  * **`.getAnnotationInfo()`** returns the annotations on this field as an [`AnnotationInfoList`](#annotationinfolist).

### `FieldInfoList`

Extends `ArrayList<FieldInfo>` with the following convenience methods:

* **`.getNames()`** returns a list of the names of the fields in this list as a `List<String>`.
* **`.getAsStrings()`** returns a list of the result of calling `.toString()` on each [`FieldInfo`](#fieldinfo) object in this list, producing a `List<string>` of `String` representations of each field, including annotations, modifiers, generic type params, and field name.
* **`.containsName(String fieldName)`** returns `true` if a field of the given name is contained in this list.
* **`.get(String fieldName)`** returns the [`FieldInfo`](#fieldinfo) object in this list with the requested name, if present, otherwise returns null.
* **`.filter(FieldInfoFilter filter)`** returns a `FieldInfoList` that is a subset of the original list, obtained by applying the given filter predicate to each [`FieldInfo`](#fieldinfo) object in the list.
  * **`FieldInfoFilter`** is a `FunctionalInterface` with the single abstract method `boolean accept(FieldInfo fieldInfo)`.

### `AnnotationInfo`

Holds information about an annotation.

* **Properties:** (N.B. call `.enableAnnotationInfo()` before `.scan()` to enable annotation scanning, and call `.ignoreAnnotationVisibility()` if you want to scan non-public annotations.)
  * **`.getName()`** returns the name of the annotation as a `String`.
  * **`.getClassInfo()`** returns the [`ClassInfo`](#classinfo) object for the annotation class.
  * **`.isInherited()`** returns `true` if the annotation is meta-annotated with `@Inherited`, which means the annotation is inherited by the subclasses of annotated classes.
* **Parameters:**
  * **`.getParameterValues()`** returns the parameter values of this annotation (including possibly-overridden default parameter values) as a `List` of [`AnnotationParameterValue`](#annotationparametervalue) objects.
  * **`.getDefaultParameterValues()`** returns the default parameter values of this annotation as a `List` of [`AnnotationParameterValue`](#annotationparametervalue) objects.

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

### `AnnotationClassRef`

Represents a `Class<?>` reference in an annotation parameter value.

* **`.getName()`** returns the name of the referenced class as a `String`.
* **`.getClassInfo()`** returns the [`ClassInfo`](#classinfo) object for the referenced class, if the referenced class was encountered during scanning (causing a [`ClassInfo`](#classinfo) object to be created for it), otherwise returns null if the referenced class is an "external class" that was not encountered during scanning. Even if `.getClassInfo()` returns null, `.loadClass()` may still be able to load the class by name.
* **`.loadClass()`** loads the referenced class, if it has not yet been loaded, and returns a `Class<?>` reference for the loaded class.

### `AnnotationInfoList`

Extends `ArrayList<AnnotationInfo>` with the following convenience methods:

* **`.getNames()`** returns a list of the names of the annotations in this list, as a `List<String>`.
* **`.getAsStrings()`** returns a list of the result of calling `.toString()` on each [`AnnotationInfo`](#annotationinfo) object in this list, producing a `List<string>` of `String` representations of each annotation, including annotation parameters, etc.
* **`.containsName(String annotationName)`** returns `true` if the annotation of the given name is contained in this list.
* **`.get(String annotationName)`** returns the [`AnnotationInfo`](#annotationinfo) object in this list with the requested name, if present, otherwise returns null.
* **`.filter(AnnotationInfoFilter filter)`** returns an `AnnotationInfoList` that is a subset of the original list, obtained by applying the given filter predicate to each [`AnnotationInfo`](#annotationinfo) object in the list.
  * **`AnnotationInfoFilter`** is a `FunctionalInterface` with the single abstract method `boolean accept(AnnotationInfo annotationInfo)`.

### Type signature classes

Internal type signature and type descriptor strings (like `"Ljava/lang/String;"`) are parsed by FastClasspathScanner into a hierarchy of type signature objects.

#### `TypeSignature`

A parsed type signature or type descriptor. Subclasses are [`ReferenceTypeSignature`](#referencetypesignature) and [`BaseTypeSignature`](#basetypesignature).

#### `ReferenceTypeSignature`

A type signature for a reference type. Subclasses are [`ClassRefOrTypeVariableSignature`](#classrefortypevariablesignature) and [`ArrayTypeSignature`](#arraytypesignature).

#### `ClassRefOrTypeVariableSignature`

A type signature for a reference type. Subclasses are [`ClassRefTypeSignature`](#classreftypesignature) and [`TypeVariableSignature`](#typevariablesignature).

#### `ClassTypeSignature`

* **`.getTypeParameters`** returns the type parameters of the class as a `List` of [`TypeParameter`] objects.
* **`.getSuperclassSignature()`** returns a [`ClassRefTypeSignature`](#classreftypesignature) for the superclass of this class.
* **`.getSuperinterfaceSignatures()`** returns a `List` of [`ClassRefTypeSignature`](#classreftypesignature) objects for the interfaces implemented by this class.

#### `ClassRefTypeSignature`

* **`.getBaseClassName()`** returns the base name of the referenced class (without suffixes or type arguments).
* **`.getFullyQualifiedClassName()`** returns the fully-qualified name of the referenced class (with suffixes, but without type arguments).
* **`.getTypeArguments()`** returns the type arguments of the class reference as a `List` of [`TypeArgument`](#typeargument) objects.
* **`.getSuffixes`** returns the class suffixes (for inner classes).
* **`.getSuffixTypeArguments`** returns the type arguments of the class reference as a `List` of `List`s of [`TypeArgument`](#typeargument) objects, one list for each suffix.
* **`.getClassInfo()`** returns the [`ClassInfo`](#classinfo) object for the referenced class, if the referenced class was encountered during scanning (causing a [`ClassInfo`](#classinfo) object to be created for it), otherwise returns null if the referenced class is an "external class" that was not encountered during scanning. Even if `.getClassInfo()` returns null, `.loadClass()` may still be able to load the class by name.
* **`.loadClass()`** loads the referenced class, if it has not yet been loaded, and returns a `Class<?>` reference for the loaded class.

#### `TypeArgument`

* **`.getWildCard()`** returns a `Wildcard` enum value, which can be one of the values `NONE`, `ANY` (i.e. `?` in Java syntax), `EXTENDS` and `SUPER`.
* **`.getTypeSignature()`** returns a [`ReferenceTypeSignature`](#referencetypesignature) for the type bounded by the wildcard.

#### `TypeVariableSignature`

* **`.getName()`** returns the name of the type variable (e.g. `"T"`) as a `String`.
* **`.resolve()`** looks up a type variable (e.g. `T`) in the defining method (or if that fails, looks up a type variable in the enclosing class), and returns the [`TypeParameter`](#typeparameter) with the same name (e.g. `T extends com.xyz.Cls`).

#### `TypeParameter`

* **`.getName()`** returns the type parameter identifier (e.g. `"T"`) as a `String`.
* **`.getClassBound()`** returns the type parameter class bound as a [`ReferenceTypeSignature`](#referencetypesignature). May be null if there is no class bound.
* **`.getInterfaceBounds()`** returns the type parameter interface bounds as a `List` of [`ReferenceTypeSignature`](#referencetypesignature) objects. Returns the empty list if there are no interface bounds.

#### `ArrayTypeSignature`

* **`.getElementTypeSignature()`** returns the element type of the array.
* **`.getNumDimensions()`** returns the number of dimensions of the array.

#### `BaseTypeSignature`

* **`.getType()`** returns `int.class`, `long.class`, `short.class`, `double.class`, `float.class`, `char.class`, `boolean.class`, `byte.class`, or `void.class`.
* **`.getTypeStr()`** retuns `"int"`, `"long"`, `"short"`, `"double"`, `"float"`, `"char"`, `"boolean"`, `"byte"` or `"void"`.

#### `MethodTypeSignature`

* **`.getTypeParameters`** returns the type parameters of the class as a `List` of [`TypeParameter`] objects.
* **`.getResultType()`** returns a [`TypeSignature`](#typesignature) for the result type of the method.
* **`.getThrowsSignatures()`** returns a `List` of [`ClassRefOrTypeVariableSignature`](#classrefortypevariablesignature) objects for any exceptions or errors that can be thrown by the method.
* To obtain method parameter type signatures, first call `MethodInfo#getParameterInfo()` to obtain an array of [`MethodParameterInfo`](#methodparameterinfo) objects, one per method parameter, and then call `MethodParameterInfo#getTypeSignatureOrTypeDescriptor()`.

## Resource scan result types

### `Resource`

In addition to scanning classes on the classpath, FastClasspathScanner can scan resources (files) in classpath elements. These resources can be filtered by path, filename, or file extension, and the content of a resource can be opened as a `ByteBuffer` or `InputStream`, or loaded in its entirety as a `byte[]` array. Behind the scenes, FastClasspathScanner tries to open resources as memory-mapped files wherever possible for speed.

A [`Resource`](#resource) is a reference to a file found within a classath directory or jarfile, or within a module.

* **`.getPath()`** returns the path of the resource, relative to the package root, as a `String`. For example, for a resource path of `BOOT-INF/classes/com/xyz/resource.xml` and a package root of `BOOT-INF/classes/`, returns `com/xyz/resource.xml`.
* **`.getPathRelativeToClasspathElement()`** returns the path of the resource, relative to the classpath element, as a `String`. For example, for a resource path of `BOOT-INF/classes/com/xyz/resource.xml`, returns `BOOT-INF/classes/com/xyz/resource.xml`, even if the package root is `BOOT-INF/classes/`.
* **`.getURL()`** returns a `URL` for the resource.
* **`.getLength()`** returns the length of the resource in bytes, or `-1` if unknown. The value generally remains unknown until `.open()` or `.read()` is called.
* **`.open()`** opens the resource as an `InputStream`. Don't forget to call `resource.close()` when you are finished reading from the `InputStream`.
* **`.read()`** opens the resource as a `ByteBuffer`. Don't forget to call `resource.close()` when you are finished reading from the `ByteBuffer`.
* **`.load()`** loads the entire content of the resource as a `byte[]` array. Don't forget to subsequently call `resource.close()`, to free the `InputStream` or `ByteBuffer` that the `byte[]` array was copied from.
* **`.close()`** closes the underlying `InputStream` or releases the underlying `ByteBuffer` opened/allocated by `.open()`, `.read()` or `.load()`.

### `ResourceList`

Extends `ArrayList<Resource>` with the following convenience methods:

* **`.getPaths()`** returns a list of the paths of resources in this list relative to the package root, by calling `.getPath()` for each [`Resource`](#resource) in the list. Returns a `List<String>`.
* **`.getPathsRelativeToClasspathElement()`** returns a list of the paths of resources in this list relative to the package root, by calling `.getPathRelativeToClasspathElement()` for each [`Resource`](#resource) in the list. Returns a `List<String>`.
* **`.getURLs()`** returns a list of the URLs of resources in this list, as a `List<URL>`.
* **`.getAsStrings()`** returns a list of the result of calling `.toString()` on each [`Resource`](#resource) object in this list, producing a `List<string>` of `String` representations of each field, including annotations, modifiers, generic type params, and field name.
* **`.containsName(String fieldName)`** returns `true` if a field of the given name is contained in this list.
* **`.get(String fieldName)`** returns the [`Resource`](#resource) object in this list with the requested name, if present, otherwise returns null.
* **`.filter(ResourceFilter filter)`** returns a `ResourceList` that is a subset of the original list, obtained by applying the given filter predicate to each [`Resource`](#resource) in the list.
  * **`ResourceFilter`** is a `FunctionalInterface` with the single abstract method `boolean accept(Resource resource)`.
* **`.forEachByteArray(ByteArrayConsumer byteArrayConsumer)`** loads the complete content of each resource in the list, calls the `ByteArrayConsumer` with the content, then calls `Resource#close()` to clean up resources.
  * **`ByteArrayConsumer`** is a `FunctionalInterface` with the single abstract method `void accept(final Resource resource, final byte[] byteArray)`
* **`.forEachInputStream(InputStreamConsumer InputStreamConsumer)`** opens each resource in the list as an `InputStream`, calls the `InputStreamConsumer` with the content, then calls `Resource#close()` to close the `InputStream`.
  * **`InputStreamConsumer`** is a `FunctionalInterface` with the single abstract method `void accept(final Resource resource, final InputStream inputStream)`
* **`.forEachByteBuffer(InputStreamConsumer ByteBufferConsumer)`** opens each resource in the list as a `ByteBuffer` (memory-mapped if possible), calls the `ByteBufferConsumer` with the content, then calls `Resource#close()` to release the `ByteBuffer`.
  * **`ByteBufferConsumer`** is a `FunctionalInterface` with the single abstract method `void accept(final Resource resource, final ByteBuffer byteBuffer)`

## Advanced

### Advanced `FastClasspathScanner` configuration options

The following methods can be called on the `FastClasspathScanner` instance before calling `.scan()`:

* **`.enableExternalClasses()`** causes "external classes" to be returned in [`ClassInfoList`](#classinfolist) lists (i.e. classes that were not in a whitelisted package, but were referred to in a whitelisted class' classfile, as a superclass, implemented interface, or annotation).
* **`.disableRuntimeInvisibleAnnotations()`** causes only annotations with `RetentionPolicy.RUNTIME` to be scanned.
* **Class loading options:**
  * **`.createClassLoaderForMatchingClasses()`** causes a new `URLClassLoader` to be created for all whitelisted classes found on the classpath. Can help resolve situations where classes can't be loaded due to a class and its related classes being handled by different classloaders, resulting in a `ClassNotFoundException`, `UnsatisfiedLinkError`, `NoClassDefFoundError`, `TypeNotPresentException`, etc.
  * **`.initializeLoadedClasses()`** causes classes to be initialized when they are loaded, using `classInfo.loadClass()`. By default, classes are loaded but not initialized.
  * **`.ignoreParentClassLoaders()`** causes URLs to be extracted from classloaders, but not their parents.
* **`.removeTemporaryFilesAfterScan()`** causes temporary files (most often, nested jars that were extracted to temporary files) to be removed before the [`ScanResult`](#scanresult) is returned. You can use this if you need to scan many times, but don't want to wait until JVM shutdown to clean up temporary files. May prevent `classInfo.loadClass()` from working.
* **`.stripZipSFXHeaders()`** causes zip self-extracting archive headers to be removed (and the embedded zipfile to be copied to a temporary file) before jarfiles are opened.
* **`.registerClassLoaderHandler(ClassLoaderHandler customClassLoaderHandler)`** registers a custom handler for a `ClassLoader` for which FastClasspathScanner does not know how to fetch the classpath.

### Reading modules directly

You can get a list of visible modules by calling

```java
List<ModuleRef> modules =
    new FastClasspathScanner()
        .enableSystemPackages() // Optional, to return system modules
        .getModules();
```

Or you can call `scanResult.getModules()` after a scan has completed, to get a list of the modules that were scanned.

Two reflection-based wrapper classes are provided for accessing modules, `ModuleRef` which proxies calls to `ModuleReference`, and `ModuleReaderProxy` which proxies calls to `ModuleReader`, for backwards compatibility when compiling code for JDK 7 and JDK 8. These proxy classes provide some additional convenience methods over the JDK versions they wrap.

#### `ModuleRef`

Holds a reference to a module. This is an introspection-based wrapper for JPMS' `ModuleReference` class (for a `ResolvedModule`, which may be opened etc.).

* **`.getName()`** returns the name of the module as a `String`.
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
