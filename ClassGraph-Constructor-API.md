See also the [ClassGraph API overview](https://github.com/classgraph/classgraph/wiki/ClassGraph-API).

### Contents

* [Saying what to scan](#saying-what-to-scan)
* [Configuring the `ClassGraph` instance](#configuring-the-classgraph-instance)
* [Methods that call other methods for you](#methods-that-call-other-methods-for-you)
* [Starting the scan](#starting-the-scan)

## Saying what to scan

**Nothing is scanned unless it is enabled**, so a `ClassGraph` with no `enable` method called finds nothing at all:

```java
try (ScanResult scanResult = new ClassGraph()
        .enableNonSystemModules()    // scan the modules of the visible module layers
        .enableClasspath()           // scan the classpath of every classloader that can be found
        .enableClassInfo().acceptPackages("com.xyz").scan()) {
    // ...
}
```

The methods that say *where* to scan come in pairs. **The method with no arguments enables the sources that are found in the current runtime environment; the method that takes varargs enables exactly the sources it is given:**

| No arguments: scan what is in the environment | Varargs: scan exactly what is named |
| --- | --- |
| `.enableClasspath()` -- every classpath element of every classloader that can be found -- the thread context classloader, the system classloader, the classloader of the class in any frame of the call stack, and the ancestors of all of those, including `java.class.path` | `.enableClassLoaders(ClassLoader...)`, `.enableClasspathEntries(Object...)` |
| `.enableDetectedModuleLayers()` -- the module layers that are visible to the caller, and the boot layer | `.enableModuleLayers(ModuleLayer...)` |

So calling **only** the varargs method scans only what it names, and nothing from the environment -- this is how 4.x's `overrideClasspath()` and `overrideClassLoaders()` are now written. Calling **both** scans the environment as well as what you named, which is how 4.x's `addClassLoader()` and `addModuleLayer()` are now written. There is never a second overload of the same method name that changes the meaning of the call.

`.enableModules()`, `.enableSystemModules()` and `.enableNonSystemModules()` say which *kinds* of module to scan, not where to look for them. To save you calling `.enableDetectedModuleLayers()` as well in the common case, they scan the module layers that are visible to the caller if you name no layers of your own; name a layer with `.enableModuleLayers(...)`, and only the layers you named are scanned, unless you call `.enableDetectedModuleLayers()` too.

Each call adds to the end of the list of things to scan, so classpath sources are scanned in the order the calls were made. **Modules are always scanned before all of them**, whatever order they were enabled in, since that is the order in which the JVM resolves a class: a module is searched before the classpath, and even before a classloader delegates to its parent.

`.ignoreParentClassLoaders()` and `.ignoreParentModuleLayers()` narrow what is reached from an enabled source, and `.disableJarScanning()` and `.disableDirScanning()` narrow what kind of classpath element is read. After a scan, `ScanResult#getClasspathURIs()` and `ScanResult#getModuleReferences()` report exactly what was scanned.

> 💡 A class in a module that was not scanned can still have its classfile *read*, if it is needed to complete the class graph above an accepted class -- this is what completes a superclass chain up to `java.lang.Object`, even when no module was enabled. Such a class is an *external class*: the class graph is completed through it, but it is never itself reported in the scan results unless `.enableExternalClasses()` is called. Rejecting a module with `.rejectModules()` prevents even the read.

## Configuring the `ClassGraph` instance

After instantiating a `new ClassGraph()`, you can call the following methods. Methods return `this` for method chaining, so you can call several of these methods in succession.

* **Logging:**
  * **`.verbose()`** enables verbose logging. ClassGraph builds its own hierarchical log tree while scanning, and writes it out at the end of the scan to a `java.util.logging.Logger` named `io.github.classgraph.ClassGraph`, at level `INFO`. Configure that logger in your logging framework to see the output. The output can be large, and logging significantly increases the time and memory needed to scan, so this is for debugging only.
  * **`.verbose(boolean verbose)`** enables verbose logging only if the parameter is `true`, so that logging can be switched on by a flag without an `if` statement.
  * **`.enableRealtimeLogging()`** calls `.verbose()`, then causes all future log output to be written out as it is generated, rather than only in the log tree at the end of the scan. This can be useful for debugging issues where scanning is somehow getting stuck or taking much longer than expected.
* **Enabling class scanning:**
  > 💡 By default, classfiles are not scanned. You must call one or more of the methods below to enable classfile scanning. (Accepting packages or classes also implicitly calls `.enableClassInfo()`, see below.)

  > 💡 If you only need to scan resources files, and not classes, then for speed, you should not call any of the following methods. You should also use `.acceptPaths()` rather than `.acceptPackages()`, so that classfile scanning is not enabled.

  > 💡 **Important:** to be able to scan classes or resources in a package, the package must [`export` itself to the world or to ClassGraph](https://github.com/classgraph/classgraph/wiki#exporting-your-module-to-classgraph-scanning-classes-in-modules).
  * **`.enableAllInfo()`** calls each of the eight `.enable...()` / `.ignore...()` methods listed immediately below, for convenience, enabling all relevant [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfo), [`FieldInfo`](https://github.com/classgraph/classgraph/wiki/FieldInfo-API#fieldinfo), [`MethodInfo`](https://github.com/classgraph/classgraph/wiki/MethodInfo-API#methodinfo), [`MethodParameterInfo`](https://github.com/classgraph/classgraph/wiki/MethodInfo-API#methodparameterinfo) and [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationinfo) objects to be created from the classfiles for accepted classes, for both public and non-public classes, fields, methods and annotations.
    > 💡 If you need to scan classfiles, but don't necessarily know yet what information about classes, methods, fields or annotations you might need, or you don't care too much about speed, always call `.enableAllInfo()`, to save yourself any surprises where classes, fields, methods or annotations end up missing from results. Once you decide to optimize for performance, you can instead call just the individual methods you need from the following list, to increase scanning speed.
    * **`.enableClassInfo()`** enables the scanning of classes.
      * **`.ignoreClassVisibility()`** ignores class visibility modifiers (by default only public classes are scanned).
        > 💡 As noted above, in modular (JPMS / Project Jigsaw) projects, the classes in a package are not visible to ClassGraph unless the package or module [`export`s itself to the world or to ClassGraph](https://github.com/classgraph/classgraph/wiki#exporting-your-module-to-classgraph-scanning-classes-in-modules).
    * **`.enableFieldInfo()`** enables the scanning of fields within classes.
      * **[`.ignoreFieldVisibility()`](https://github.com/classgraph/classgraph/wiki/FieldInfo-API#the-effect-of-ignorefieldvisibility)** ignores field visibility modifiers (by default only public fields are scanned).
      * **`.enableStaticFinalFieldConstantInitializerValues()`** enables the scanning of constant initializer values assigned to static final fields in classes. These can be obtained from the [`FieldInfo`](https://github.com/classgraph/classgraph/wiki/FieldInfo-API#fieldinfo) object for the field, by calling `FieldInfo#getConstantInitializerValue()`. Note that only primitive-typed or `String`-typed initializer values are stored as initializer constants. Some languages (like Kotlin) may store constant initializer values for non-static / non-final fields (and these can be discovered by these methods), but technically this does not conform to the classfile spec, so you should not rely on this behavior not changing in future versions of the compiler.
    * **`.enableMethodInfo()`** enables the scanning of methods within classes.
      * **[`.ignoreMethodVisibility()`](https://github.com/classgraph/classgraph/wiki/MethodInfo-API#the-effect-of-ignoremethodvisibility)** ignores method visibility modifiers (by default only public methods are scanned).
    * **`.enableAnnotationInfo()`** enables the scanning of annotations (class annotations, method annotations, method parameter annotations, and field annotations).
* **Accepting / rejecting:** If no accept criteria are provided, all packages/paths are scanned.
  > 🛑 **The `accept` and `reject` methods only narrow what the `enable` methods enabled; neither of them adds anything to the scan.** `accept` says "don't scan everything that was enabled, but do scan this", and `reject` says "out of what you are scanning, ignore this". So `new ClassGraph().acceptPackages("com.xyz").scan()` scans nothing at all, because no source of classes was enabled -- see [Saying what to scan](#saying-what-to-scan).
  > 💡 **If no packages, classes or paths are accepted, then everything is accepted, i.e. all packages or paths that were enabled for scanning are scanned.**
  > 💡 As a corollary, if you accept a specific package or class, then other packages or classes will not be scanned unless they too are accepted. If you accept a specific class, other classes in the same package will not be scanned unless the package itself is also accepted (and if the package is accepted, you don't need to accept the specific class, because it resides in the package).
  > 💡 Note that package and path accepting/rejecting work the same internally, they just accept different separator characters (`'.'` for packages, `'/'` for paths), meaning that if you accept/reject a path, the corresponding package is accepted/rejected, and vice versa.

  * **Glob wildcard syntax:** Package and path accept/reject criteria may contain glob wildcards.
    * `*` matches zero or more characters **within a single segment**: it never crosses a `.` (package) or `/` (path) separator. So `com.*.internal` matches `com.a.internal` but not `com.a.b.internal`, and partial-segment globs such as `com.acme.proj*.widget` also work. Used alone as a segment, `*` must match one whole segment, so `java.awt.*` matches the sub-packages of `java.awt`, but not `java.awt` itself -- to scan `java.awt` and everything below it, use `java.awt`.
    * `**`, used as a complete segment, matches **zero or more whole segments**: `com.**.internal` matches `com.internal`, `com.a.internal` and `com.a.b.internal`. `**` may appear at the start, in the middle, or at the end of a pattern.
    * A trailing `.**` or `/**` (e.g. `com.acme.**`) is accepted but redundant, since accepting or rejecting a package or path always recursively covers everything below it.
    * `**` must form a complete segment: a pattern such as `com.a**b.impl` throws `IllegalArgumentException`.
    * Any number of wildcards may be used in a single pattern, e.g. `com.*.internal.**.impl`.
    * These rules apply to `.acceptPackages()`, `.rejectPackages()`, `.acceptPaths()` and `.rejectPaths()`. Class name globs (`.acceptClasses()` / `.rejectClasses()`), jar name globs and module name globs instead use the simpler glob syntax, where `*` matches zero or more of any character, including separators.

  * **Packages:** You can specify accept criteria using the package separator character, `'.'` (useful for classfile scanning):
    > 💡 Accept and reject packages using string literals (`"com.xyz.pkg"`) rather than a `Class` reference (`com.xyz.pkg.Cls.class.getPackage().getName()`), since a `Class` reference causes the class to be loaded and initialized by the JVM just to read its package name -- and the point of ClassGraph is to find out about classes without loading them.
    * **`.acceptPackages(String... packageNames)`** specifies packages to scan. May include glob wildcards (`*` and `**` -- see **Glob wildcard syntax** above).
      > 🛑 Omit this call to scan all packages. In other words, you never need `.acceptPackages("*")` or `.acceptPackages("")` -- by default, if no packages are accepted, all paths are scanned.
      > 💡 Automatically calls `.enableClassInfo()`, so call `.acceptPaths()` instead if  you don't need to scan classes.
    * **`.acceptPackagesNonRecursive(String... packageNames)`** specifies packages to scan, without recursing to sub-packages. May not include a glob wildcard (`*`).
      > 💡 e.g. you can specify `.acceptPackagesNonRecursive("com.xyz.widgets")` to scan only resources in that package, or `.acceptPackagesNonRecursive("")` to scan only the root package of each classpath element, but not any sub-packages.
      > 💡 Automatically calls `.enableClassInfo()`, so call `.acceptPathsNonRecursive()` instead if  you don't need to scan classes.
    * **`.rejectPackages(String... packageNames)`** specifies packages that should not be scanned. May include glob wildcards (`*` and `**` -- see **Glob wildcard syntax** above).
      > 💡 Automatically calls `.enableClassInfo()`, so call `.rejectPaths()` instead if  you don't need to scan classes.
      > 💡 Rejecting packages always works recursively (i.e. rejecting a package causes the package and its sub-packages to not be scanned).
  * **Paths:** ...Or you can specify accept criteria using the path separator characer, `'/'` (useful for [`Resource`](https://github.com/classgraph/classgraph/wiki/Resource-API#resource) scanning):
    > 💡 Note that if you just need to read a small number of specific resource files, you don't necessarily need to accept the paths that contain those files, you can also call **`ScanResult#getResourcesWithPathIgnoringAccept(String resourcePath)`** after the scan has completed, and all classpath elements will be searched for resources with the specific path, whether or not that path was accepted.
    * **`.acceptPaths(String... paths)`** specifies paths to scan, relative to the package root of the classpath element. May include glob wildcards (`*` and `**` -- see **Glob wildcard syntax** above).
      > 🛑 Omit this call to scan all paths. In other words, you never need to call `.acceptPaths("*")` or `.acceptPaths("")` -- by default, if no paths are accepted, all paths are scanned.
    * **`.acceptPathsNonRecursive(String... paths)`** specifies paths to scan, without recursing to sub-packages. May not include a glob wildcard (`*`).
      > 💡 e.g. you can specify `.acceptPathsNonRecursive("META-INF/config")` to scan only resources in that directory, or `.acceptPathsNonRecursive("")` to scan only the root directory of each classpath element, but not any sub-directories.
    * **`.rejectPaths(String... paths)`** specifies paths that should not be scanned. May include glob wildcards (`*` and `**` -- see **Glob wildcard syntax** above).
      > 💡 Rejecting paths always works recursively (i.e. rejecting a path causes the path and its sub-paths (sub-directories) to not be scanned).
  * **Classes:** You can accept/reject specific classes, not just whole packages.
    > 💡 If nothing is accepted, everything is. But if you accept a specific package or class, then other packages or classes will not be scanned unless they too are accepted. Therefore, if you accept a specific class, other classes in the same package will not be scanned unless the package itself is also accepted -- and if the package is accepted, you don't need to accept the specific class, because it resides within the accepted package.
    * **`.acceptClasses(String... classNames)`** accepts specific classes for scanning, even if they are not in an accepted package. May include a glob wildcard (`*`) in the class name, but it is not possible to match any package by glob prefix (e.g. `*Suffix`) without using a glob in the package name (e.g. `new ClassGraph().acceptClasses("*.*Suffix")`).
    * **`.rejectClasses(String... classNames)`** rejects specific classes so that they are not scanned, even if they are in an accepted package. May include a glob wildcard (`*`) in the class name, but it is not possible to match any package by glob prefix (e.g. `*Suffix`) without using a glob in the package name (e.g. `new ClassGraph().rejectClasses("*.*Suffix")`).
  * **Jars:**
    * **`.acceptJars(String... jarLeafNames)`** accepts specific jars for scanning (if not specified, all jars in the classpath are scanned to look for accepted packages). May include a glob wildcard (`*`). The leafname is matched ignoring case, since two filenames that differ only in case name the same file on Windows and macOS.
      > 💡 Only the leafname of the jar should be provided, not the full path.
    * **`.rejectJars(String... jarLeafNames)`** rejects specific jars that should not be scanned. May include a glob wildcard (`*`). The leafname is matched ignoring case.
      > 💡 Only the leafname of the jar should be provided, not the full path.
  * **Modules:**
    * **`.acceptModules(String... moduleNames)`** accepts specific modules for scanning. If no accept is provided, every module of an enabled kind is scanned. May include a glob wildcard (`*`).
      > 🛑 Accepting a module by name does not enable a module source: nothing is scanned from any module unless `.enableModules()`, `.enableSystemModules()`, `.enableNonSystemModules()` or `.enableModuleLayers()` is also called. Accepting a system module by name therefore needs `.enableSystemModules()`, which is what makes modules supplied by the running JVM (as identified by `ModuleFinder.ofSystem()`) eligible at all.
    * **`.rejectModules(String... moduleNames)`** rejects modules that should not be scanned. May include a glob wildcard (`*`). A rejected module is not even read from to complete the class graph.
  * **Classpath elements containing named resources:**
    * **`.acceptClasspathElementsContainingResourcePath(String... paths)`** accepts classpath elements that contain a resource with a specific path. For example, this can be used to scan only classpath elements that contain a specific configuration file.
    * **`.rejectClasspathElementsContainingResourcePath(String... paths)`** rejects classpath elements that contain a resource with a specific path.
  * **System jars:**
    * **`.enableSystemJars()`** enables the scanning of the JRE's own `lib` and `ext` jarfiles when they are found on the classpath. These are skipped by default for speed, since they hold the system classes of a pre-modular JRE. This adds to what is scanned; it does not turn on the reading of class information, so call `.enableClassInfo()` as well unless you are scanning for resources only.
      > 💡 This is about jars, not modules: call `.enableSystemModules()` to scan the system modules. (In 4.x, one method `enableSystemJarsAndModules()` did both.)
  * **Classpath element types:**
    * **`.disableJarScanning()`** stops ClassGraph from scanning jars on the traditional classpath.
      * **`.disableNestedJarScanning()`** causes nested jar classpath entries (jars within jars, specified using paths of the form `/path/to/outer.jar!/path/to/inner.jar`) to not be scanned. Call this method if you care about scanning speed, and you have nested jars in your project, but you are sure you will never need to scan any of the nested jars.
    * **`.disableDirScanning()`** stops ClassGraph from scanning directories on the traditional classpath.
      > 💡 There is no `disableModuleScanning()`: simply do not enable a module source, and no module is scanned, or even looked for.
    * **`.enableURLScheme(String scheme)`** allows classpath elements with the given URL scheme to be fetched and scanned. Every scheme the JVM has a handler for is allowed already -- including one the application registered itself, see [custom URL schemes](https://github.com/classgraph/classgraph/wiki/Vfs-API#custom-url-schemes) -- except `http`, `https`, `ftp` and `mailto`, which a `ClassGraph` denies to begin with, so this method is only needed for those four. It also keeps a `':'`-separated classpath string handed to `.enableClasspathEntries(String)` from being split at that scheme's own colon, which is worth doing for a custom scheme even though it needs no enabling to be fetched from. Throws `IllegalArgumentException` if the argument is not a URL scheme name, or is shorter than two characters, since a one-character scheme cannot be told apart from a Windows drive letter.
    * **`.disableURLScheme(String scheme)`** denies a further URL scheme. A classpath element with a denied scheme is still reported by `ScanResult#getClasspathURIs()` and friends, but is not fetched, so the classes and resources it holds are not found.
    * **`.enableRemoteJarScanning()`** enables classpath elements to be fetched from remote `http:` or `https:` URLs for scanning. Equivalent to calling `.enableURLScheme("http").enableURLScheme("https")`. Fetching over a network is off by default, as this may present a [security vulnerability](https://www.oracle.com/technical-resources/articles/javase/classloaders.html): a classpath is not always something the caller wrote.
* **Choosing the classpath / module path to scan:** See [Saying what to scan](#saying-what-to-scan) above for the rule that governs this whole group.
  > 💡 If you have named the classpath or the classloaders to scan, and you want to scan all packages within them, remember that simply not calling `.acceptPackages(pkgs)` means "scan everything".
  * **Classpath:**
    * **`.enableClasspath()`** scans **every classpath element of every classloader that can be found in the current runtime environment.** A classloader is found if it is any of the following:
      * the context classloader of the calling thread, as returned by `Thread.currentThread().getContextClassLoader()`;
      * the classloader that loaded ClassGraph itself;
      * the system classloader, as returned by `ClassLoader.getSystemClassLoader()` -- this is the application classloader, unless the JVM was launched with `-Djava.system.class.loader`;
      * the classloader of the class in **any frame of the current call stack**, so that the classloader of the code that called ClassGraph is scanned even when it is none of the above; or
      * an ancestor of any of those, reached through `ClassLoader#getParent()`.

      Every classpath element that every one of those classloaders loads classes from is scanned, whether or not the classloader exposes it publicly -- see [Classpath specification mechanisms](https://github.com/classgraph/classgraph/wiki/Classpath-Specification-Mechanisms) for how each supported classloader is read. Classpath elements are scanned in the order in which the classloaders that declared them would be asked to load a class, so a class that appears on the classpath more than once is reported from the copy the JVM would actually load, and each classpath element is scanned only once, however many of the classloaders declare it. The application classloader is normally one of the classloaders found, so the entries that the `java.class.path` system property lists are scanned too, at the position the application classloader takes in that order.

      The application classloader is one of the JPMS builtin classloaders, and none of those exposes the locations it loads from through any public API, so its classpath entries are read from its private `jdk.internal.loader.URLClassPath ucp` field where that is possible, and from the `java.class.path` system property otherwise. The `jdk.internal.loader` package is exported to only three modules and is never opened, so the field can be read only if [Narcissus](https://github.com/toolfactory/narcissus) is on the classpath, or the JVM was launched with `--add-opens java.base/jdk.internal.loader=ALL-UNNAMED`. Two kinds of classpath entry are therefore missed when the field cannot be read, since neither is listed in any system property the application can read:
      * the jars a Java agent appended by calling `Instrumentation.appendToSystemClassLoaderSearch(JarFile)`, which is specified not to change the value of `java.class.path` ([#537](https://github.com/classgraph/classgraph/issues/537)); and
      * the entries appended to the boot classpath with `-Xbootclasspath/a`, or with the `Boot-Class-Path` attribute of a Java agent's manifest, which the bootstrap classloader holds in a `URLClassPath` of its own.

      This method takes no arguments, because it scans what is in the environment. To scan specific classloaders or specific classpath elements instead, call `.enableClassLoaders(...)` or `.enableClasspathEntries(...)` and leave this call out; calling both scans the environment as well as what you named. It does not enable the scanning of modules -- that is what the module methods below are for, and modules are always scanned first.
    * **`.enableClasspathEntries(String classpath)`** scans the given classpath, with elements separated by `File.pathSeparatorChar`. No classloader is asked for it, so nothing else is scanned unless it is enabled as well.
    * **`.enableClasspathEntries(Object... classpathElements)`** does the same, but each argument is one classpath entry, and is *not* split on `File.pathSeparatorChar`. An element may be of any type whose `toString()` is a classpath element location, e.g. `String`, `File` or `Path`. Throws `IllegalArgumentException` if any element is a `ClassLoader` -- pass those to `.enableClassLoaders()` instead.
    * **`.enableClasspathEntries(Iterable<?> classpathElements)`** does the same, for a collection. A single `Path` passed here is treated as one classpath entry, not as a sequence of its name elements.
    * **`.filterClasspathElements(Predicate<String> filter)`** selectively includes or excludes classpath elements based on their directory or jarfile path. The predicate returns true for elements that should be scanned.
    * **`.filterClasspathElementsByURL(Predicate<URL> filter)`** does the same, based on the classpath element's URL.
  * **ClassLoaders:**
    * **`.enableClassLoaders(ClassLoader... classLoaders)`** scans the classpath elements declared by the given classloaders, and by their parents, rather than by the classloaders found in the current runtime environment. Call `.enableClasspath()` as well to scan both. Note that you may want to use this together with `.ignoreParentClassLoaders()`, so that classpath entries are obtained only from the classloaders you passed in, and not from their parent classloaders.
      > 💡 The JDK's own application and platform classloaders do not expose the locations they load classes from, so they cannot be scanned as classloaders. Passing one in -- e.g. the value returned by `ClassLoader#getSystemClassLoader()` or `Thread#getContextClassLoader()` -- is therefore not enough on its own. The application classloader's own classpath entries are still found, since its handler falls back to the `java.class.path` system property; but the platform classloader loads only from the system modules, so `.enableSystemModules()` is what reaches its classes. (In 4.x, passing one of these classloaders silently switched on a different scanning mechanism instead. It no longer does: say what you want scanned.)
    * **`.ignoreParentClassLoaders()`** causes parent classloaders to be ignored (i.e. classpath element paths are only obtained from classloaders that are not the parent of another classloader).
    * **`.registerClassLoaderHandler(ClassLoaderHandler classLoaderHandler)`** teaches ClassGraph how to read the classpath out of a classloader that it does not already know about. ClassGraph ships with handlers for the classloaders of the common application servers, build tools and frameworks (see [Classpath Specification Mechanisms](https://github.com/classgraph/classgraph/wiki/Classpath-Specification-Mechanisms)), so this is only needed for a classloader that none of those handle. Registered handlers are offered each classloader before the built-in handlers are, in the order they were registered, and are never dropped, so a registered handler can also override a built-in one. Of the built-in handlers, only those that name the most specific classloader class are used, so a handler that names a subclass of `URLClassLoader` takes the place of the built-in `URLClassLoader` handler rather than running alongside it, and has to add the classloader's own URLs itself. The handlers that are kept run in turn, and a classloader or classpath entry that has already been placed keeps the position the first handler to place it gave it.
      > 💡 A `ClassLoaderHandler` has to be stateless, since one instance is shared by every scan. For work that should only happen once per scan, such as reading a container-wide set of classpath entries that every one of its classloaders would yield, call `ClasspathOrder#claimOncePerScan(String)`, which returns true only for the first caller in each scan.

      ```java
      public class MyClassLoaderHandler implements ClassLoaderHandler {
          @Override
          public boolean canHandle(Class<?> classLoaderClass, ClassGraphLog log) {
              return classIsOrExtendsOrImplements(classLoaderClass, "com.example.MyClassLoader");
          }

          @Override
          public void findClassLoaderOrder(ClassLoader classLoader, ClassLoaderOrder classLoaderOrder,
                  ClassGraphLog log) {
              // This classloader resolves classes parent-last, so add it before delegating to its parent
              classLoaderOrder.add(classLoader, log);
              classLoaderOrder.delegateTo(classLoader.getParent(), /* isParent = */ true, log);
          }

          @Override
          public void findClasspathOrder(ClassLoader classLoader, ClasspathOrder classpathOrder,
                  ClassGraphLog log) {
              classpathOrder.addClasspathEntry(((MyClassLoader) classLoader).getClasspath(), classLoader, log);
          }
      }
      ```

      The `log` handed to each method is null unless verbose logging is switched on, which it is not by default. Pass it straight through to the methods that take one, as above -- every one of them accepts null -- and null-check it before calling it yourself.

      A handler can also override `getPackageRootPrefixes()` and `getLibDirPrefixes()`. The first names the directories the classloader may root the package hierarchy at, which are looked for within each classpath entry and stripped if present. The second names the directories the classloader loads jarfiles from without listing them as classpath entries; the jarfiles found in one, at any depth, are added to the classpath after the entry that contains them. Both default to empty, since a classloader normally loads classes only from the classpath elements it was given -- `URLClassLoader` has no automatic package roots or lib dirs at all. Override one only if your classloader's own code goes looking in a directory of a fixed name:

      ```java
      @Override
      public List<String> getLibDirPrefixes() {
          return List.of("my-container-lib/");
      }
      ```

      Declare a prefix only if the classloader really does look there. `BOOT-INF` and `WEB-INF` are unambiguous, because a hyphen is not legal in a Java identifier, so a directory with one of those names cannot be a package; an ordinary name like `classes/` or `lib/` can be, and declaring one wrongly either hides a real package or puts jarfiles that are only resources on the classpath.

      ```java
      try (ScanResult scanResult = new ClassGraph()
              .registerClassLoaderHandler(new MyClassLoaderHandler())
              .enableClasspath().enableAllInfo().scan()) {
          // ...
      }
      ```
  * **Module path / layers:**
    > 💡 (See also `.acceptModules(moduleName)` / `.rejectModules(moduleName)`)
    * **`.enableSystemModules()`** scans the modules supplied by the running JVM, as identified by `ModuleFinder.ofSystem()`, in the module layers that are visible from the caller: the layers of the classes on the call stack, and the boot layer.
    * **`.enableNonSystemModules()`** scans the non-system modules of those same layers. This is what almost every application wants.
    * **`.enableModules()`** scans the modules of both kinds, i.e. it is `.enableSystemModules().enableNonSystemModules()`.
    * **`.enableModuleLayers(ModuleLayer... moduleLayers)`** scans the non-system modules of the given module layers, and of their parent layers, rather than of the module layers that are visible from the caller. Use this if you define your own `ModuleLayer` but the scanning code is not running within it. The given layers replace the visible ones, so `.enableSystemModules()`, `.enableNonSystemModules()` and `.enableModules()` then apply to the given layers -- call `.enableSystemModules()` as well to include the system modules of the given layers.
    * **`.enableDetectedModuleLayers()`** scans the module layers that are visible from the caller as well as any named by `.enableModuleLayers(...)`. This is only needed alongside `.enableModuleLayers(...)`, since the visible layers are scanned anyway when a kind of module is enabled and no layer is named.
    * **`.ignoreParentModuleLayers()`** causes parent module layers to be ignored (i.e. only module layers that are not the parent of another module layer are scanned).
* **Finding inter-class dependencies:**
  * **`.enableInterClassDependencies()`** records all dependencies found between classes, by looking for class references in superclasses, interfaces, methods, fields, annotations, local variables, intermediate values within a method's code, concrete type parameters, etc. You can then call one of the following methods to determine inter-class dependencies. (You can also call `.enableExternalClasses()` if you want non-accepted classes in the results.)
    * `ClassInfo#getClassDependencies()` to find the dependencies for a single class.
    * `ScanResult#getClassDependencyMap()` to find the dependencies for all classes.
    * `ScanResult#getReverseClassDependencyMap()` to find the dependent classes for all classes (the inverse of the map in the previous method).
    * [`GraphVizDotFile#writeFromInterClassDependencies(scanResult, classInfoList, path)`](https://github.com/classgraph/classgraph/wiki/GraphViz-API), in the `classgraph-viz` library, to write a GraphViz `.dot` file showing the dependencies between classes (e.g. pass the result of `ScanResult#getAllClasses()` as the class list).
* **Advanced:**
  * **`.enableExternalClasses()`** causes "external classes" to be returned in [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfolist) lists. An external class is one that was not accepted for scanning, but whose classfile was read anyway, because an accepted class refers to it as a superclass, implemented interface or annotation. Scanning is always extended upwards in this way, so that the part of the class graph above an accepted class is complete, whether or not this method is called; what this method changes is only whether the external classes are *reported*. Without it, an external class is left out of `ScanResult#getAllClasses()` and out of the result of every query, including the "upward" queries such as `ClassInfo#getSuperclass()`, `#getAllSuperinterfaces()` and `#getAllAnnotations()`. (The predicates that report the class hierarchy as the JVM sees it -- `ClassInfo#extendsSuperclass()`, `#implementsInterface()`, `#hasAnnotation()`, `#isInnerClass()` and `#isOuterClass()` -- still take the external classes into account, as do the type signatures, the method override order, and the inheritance of `@Inherited` annotations.)
  * **`.disableRuntimeInvisibleAnnotations()`** causes only annotations with `RetentionPolicy.RUNTIME` to be scanned. This narrows what is scanned; it does not enable the scanning of annotations, so it takes effect only alongside `.enableAnnotationInfo()`.
  * **`.disableMultiReleaseVersions()`** causes every version of a multi-release resource to be returned, each under its own `META-INF/versions/<N>/` path prefix, rather than only the one version the running JVM would select. This shows what a jarfile holds, rather than what the JVM would load out of it, so it is what a tool that inspects or repackages jarfiles wants; anything that wants the classes and resources an application would actually run should leave multi-release versioning enabled (the default: each entry is served once, under its unversioned path, using the highest version that is less than or equal to the version of the running JVM -- the same choice the JVM itself makes).
    > 💡 Classfile scanning still works with this option, and reports the same classes that a JVM too old to know about multi-release jarfiles would load. The versioned copies are stored beneath `META-INF/versions/<N>/`, and neither `META-INF` nor `<N>` can be a package name, so a versioned classfile is not at a path any class could be loaded from: it is listed as a resource, but is not scanned as a classfile.
  * **`.setMaxBufferedJarRAMSize(int maxBufferedJarRAMSize)`** sets the maximum number of bytes, per jar, that ClassGraph will buffer in RAM before spilling over to a temporary file on disk. This applies to a nested jar that is stored deflated within an outer jar and has to be inflated before it can be read, and to a jar downloaded from an `http:` or `https:` classpath URL. Both are rare. The default is 64MB, i.e. writing to disk is avoided wherever possible; lowering it reduces ClassGraph's memory usage if either situation arises.
  * **`.setWorkerTimeout(Duration workerTimeout)`** sets how long the scan will wait for a worker thread to finish before giving up and throwing `ClassGraphException`, rather than blocking forever. The default is one minute, which no healthy scan will reach. There are two known ways a worker thread can fail to finish: a worker is blocked on a slow or unresponsive filesystem or network read of a classpath element, in which case a longer timeout is the fix; or the thread that called `.scan()` holds a lock that the classloader needs in order to load one of ClassGraph's own classes on a worker thread, which deadlocks the scan, in which case the fix is to call `.scan(1)` so that the whole scan runs on the calling thread and no class is loaded on a worker thread. A timeout of zero or less waits indefinitely.
  * **`.removeTemporaryFilesAfterScan()`** causes temporary files (most often, nested jars that were extracted to temporary files) to be removed before the [`ScanResult`](https://github.com/classgraph/classgraph/wiki/ScanResult-API#scanresult) is returned. You can use this if you need to scan many times, but don't want to wait until you call `ScanResult#close()` or the JVM shuts down before temporary files are cleaned up.
* **Version:**
  * **`ClassGraph.getVersion()`** is a static method returning the version number of the ClassGraph library, or `"unknown"` if it could not be determined.

## Methods that call other methods for you

A few methods call another method for you, always for the same reason: without it, the call you made would have no effect at all. Nothing else is implied by any method -- in particular, no method enables a *source*, so a `ClassGraph` still scans nothing until you call `.enableClasspath()`, `.enableModules()` or one of the other methods that says where to scan.

| Method | Also calls |
| --- | --- |
| `.enableAllInfo()` | `.enableClassInfo()`, `.enableFieldInfo()`, `.enableMethodInfo()`, `.enableAnnotationInfo()`, `.enableStaticFinalFieldConstantInitializerValues()`, `.ignoreClassVisibility()`, `.ignoreFieldVisibility()`, `.ignoreMethodVisibility()` |
| `.enableFieldInfo()`, `.enableMethodInfo()`, `.enableAnnotationInfo()`, `.enableExternalClasses()`, `.ignoreClassVisibility()` | `.enableClassInfo()` |
| `.ignoreFieldVisibility()`, `.enableStaticFinalFieldConstantInitializerValues()` | `.enableClassInfo()`, `.enableFieldInfo()` |
| `.ignoreMethodVisibility()` | `.enableClassInfo()`, `.enableMethodInfo()` |
| `.enableInterClassDependencies()` | `.enableClassInfo()`, `.enableFieldInfo()`, `.enableMethodInfo()`, `.enableAnnotationInfo()`, `.ignoreClassVisibility()`, `.ignoreFieldVisibility()`, `.ignoreMethodVisibility()` |
| `.enableModules()` | `.enableSystemModules()`, `.enableNonSystemModules()` |
| `.acceptPackages(...)`, `.acceptPackagesNonRecursive(...)`, `.rejectPackages(...)`, `.acceptClasses(...)`, `.rejectClasses(...)` | `.enableClassInfo()` |

  > 💡 The last row is the one to know about: naming *packages* or *classes* turns on class scanning, because a package or class name is a thing only a classfile has. The path, jar and module filters -- `.acceptPaths()`, `.acceptPathsNonRecursive()`, `.rejectPaths()`, `.acceptJars()`, `.rejectJars()`, `.acceptModules()`, `.rejectModules()`, `.acceptClasspathElementsContainingResourcePath()`, `.rejectClasspathElementsContainingResourcePath()` -- call nothing, so use those to narrow a resource-only scan: `.acceptPaths("com/xyz/")` narrows the same directory tree that `.acceptPackages("com.xyz")` does, without turning on class scanning.

Two more methods imply something, for the same "it would otherwise do nothing" reason, though there is no method of their own to call: `.enableModuleLayers(...)` and `.enableDetectedModuleLayers()` also enable the scanning of non-system modules, since naming a place to look for modules while scanning no kind of module would find nothing. (Add `.enableSystemModules()` if you want the system modules of those layers too.)

Everything else changes only the one setting it names. In particular, `.enableSystemJars()`, `.enableSystemModules()` and `.disableRuntimeInvisibleAnnotations()` do **not** enable class info (they did in 4.x -- see the [porting guide](https://github.com/classgraph/classgraph/wiki/Porting-ClassGraph-4.x-code-to-ClassGraph-5.x#methods-that-no-longer-call-other-methods-for-you)), and `.enableModuleLayers(...)` replaces the module layers that would otherwise be scanned rather than adding to them.

## Starting the scan

With a configured `ClassGraph` instance, you can call one of the following methods to start the scan, producing a [`ScanResult`](https://github.com/classgraph/classgraph/wiki/ScanResult-API), which holds all the [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfo) objects and [`Resource`](https://github.com/classgraph/classgraph/wiki/Resource-API#resource) objects found during a scan.

  > 🛑 Make sure you call `ScanResult#close()` when you have finished with the `ScanResult`, or allocate the `ScanResult` in a [try-with-resources block](https://github.com/classgraph/classgraph/wiki/ScanResult-API#scanresult-lifecycle).

  > 💡 If a synchronous scan fails, it throws `ClassGraphException`, which extends `RuntimeException`, so it does not have to be declared or caught. Whatever went wrong is its cause: an `InterruptedException` if the calling thread was interrupted while waiting for the scan (the thread's interrupt status is restored before the exception is thrown), otherwise the exception thrown by the scan. The asynchronous methods do not wrap anything: `Future#get()` throws the usual `ExecutionException`, and the failure handler is passed the original `Throwable`.

* **Synchronous scanning (the standard scanning method):**
  > 💡 This causes ClassGraph to scan in parallel with the default number of worker threads: 1.25x the number of available processors for scanning, plus up to 4 more for I/O, and never fewer than 2 in total. Blocks until scanning is complete.
  * **`.scan()`** returns a [`ScanResult`](https://github.com/classgraph/classgraph/wiki/ScanResult-API#scanresult).
  * **`.scan(int numParallelTasks)`** scans with the given number of parallel tasks, rather than the default number. The value must be at least 1. The calling thread participates in the work, so this is not necessarily the number of worker threads created.
  * **`.scan(ExecutorService executorService, int numParallelTasks)`** scans using your own `ExecutorService`. The task count must be at least 1, and the calling thread also participates.
  > 💡 A scan cannot load classes on a worker thread if the thread that called `.scan()` is holding a lock that the classloader also needs, because the classloader would then block forever waiting for a lock the calling thread cannot release until the scan returns. A thread blocked on class loading cannot be interrupted, so the scan would never finish ([#933](https://github.com/classgraph/classgraph/issues/933)). ClassGraph detects the two commonest ways to be holding such a lock -- calling `.scan()` from a static initializer, and calling it from a `ClassLoader` that is in the middle of loading a class -- and runs the whole scan on the calling thread in that case, whatever number of threads you asked for, noting it in the verbose log. Scanning from a static initializer is worth avoiding for this reason: it makes the scan single-threaded, and so slower.
* **Asynchronous scanning:**
  * **`.scanAsync(ExecutorService executorService, int numParallelTasks)`** returns a `Future<ScanResult>`. The task count must be at least 1. The caller owns the returned result and must close it.
  * **`.scanAsync(ExecutorService executorService, int numParallelTasks, Consumer<ScanResult> scanResultProcessor, Consumer<Throwable> failureHandler)`** calls `scanResultProcessor` with the [`ScanResult`](https://github.com/classgraph/classgraph/wiki/ScanResult-API#scanresult) on success, and `failureHandler` on failure. The task count must be at least 1. The callback borrows the result only for the duration of the callback; ClassGraph closes it when the callback returns, so do not close it or retain it there.
* **Reading the classpath / module path:**
  > 💡 Rather than perform a full scan, ClassGraph can return all classpath elements resolved using its support for [a wide range of classpath specification mechanisms](https://github.com/classgraph/classgraph/wiki/Classpath-Specification-Mechanisms). (N.B. these same methods are defined in both `ClassGraph` and [`ScanResult`](https://github.com/classgraph/classgraph/wiki/ScanResult-API#scanresult), except that the `ClassGraph` versions do not extract nested jarfiles, but the [`ScanResult`](https://github.com/classgraph/classgraph/wiki/ScanResult-API#scanresult) versions do return URLs/files for nested jars, if any nested jars were extracted during classpath scanning.)
  > 💡 If reading the classpath is all you need, you can depend on the [`classgraph-classpath`](https://github.com/classgraph/classgraph/wiki/Classpath-API) library on its own, without pulling in the scanner.
  * **`.getClasspath()`**, returns the classpath as a path `String` separated by `File.pathSeparatorChar`. Returns only the base file of each classpath entry (i.e. will not include compound URLs with package roots within a jar, or nested jars within jars, since the URL scheme separator char and the path separator char are both `:` on Linux and macOS).
  * **`.getClasspathFiles()`**, returns classpath entries as a `List<File>`. Returns only the base file of each classpath entry (i.e. will not include compound URLs with package roots within a jar, or nested jars within jars).
  * **`.getClasspathURIs()`**, returns classpath entries and modules as a `List<URI>`.
  * **`.getClasspathURLs()`**, returns classpath entries and modules as a `List<URL>`, including `jrt:` URLs for system modules and modules obtained from a jlink'd runtime image on JDK 9+.
  * **`.getModuleReferences()`**, returns the modules that would be scanned, as a `List<ModuleReference>`. Empty if no module source was enabled.
  * **`.getModulePathInfo()`** returns an immutable snapshot of the module-path switches with which the JVM was launched: `--module-path`, `--add-modules`, `--patch-module`, `--add-exports`, `--add-opens`, and `--add-reads`, as a [`ModulePathInfo`](https://github.com/classgraph/classgraph/wiki/Classpath-API#modulepathinfo) object.
