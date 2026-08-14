The `classgraph-classpath` library works out where a running JVM loads its classes and resources from: the classpath elements, the module path, and the locations that a container's custom classloaders load from. It is the classpath finder that ClassGraph itself scans with, and it can be used on its own, without scanning anything.

```xml
<dependency>
    <groupId>io.github.classgraph</groupId>
    <artifactId>classgraph-classpath</artifactId>
    <version>LATEST</version>
</dependency>
```

If you already depend on `classgraph`, you have this library too: `classgraph` depends on `classgraph-classpath`, which depends on `classgraph-vfs`, which depends on `classgraph-base`.

## Contents

* [Finding the classpath](#finding-the-classpath)
* [What is searched, by default](#what-is-searched-by-default)
* [ClasspathFinder](#classpathfinder)
* [Classpath](#classpath)
* [ClasspathEntry](#classpathentry)
* [ModulePathInfo](#modulepathinfo)

## Finding the classpath

```java
import io.github.classgraph.classpath.*;

try (Classpath classpath = new ClasspathFinder().find()) {
    for (ClasspathEntry entry : classpath.getEntries()) {
        System.out.println(entry.location() + " (from " + entry.classLoaderName() + ")");
    }
    for (java.lang.module.ModuleReference module : classpath.getNonSystemModules()) {
        System.out.println(module.descriptor().name());
    }
}
```

`find()` opens the jarfiles on the classpath, in order to read their manifests, so `Classpath` is `AutoCloseable`: closing it closes those jarfiles again, and deletes any temporary files that were needed to open a jarfile nested inside another jarfile. **The classpath elements and the modules can still be read after `close()`**, so if you only want the list of locations, you can close the `Classpath` immediately:

```java
List<String> locations;
try (Classpath classpath = new ClasspathFinder().find()) {
    locations = classpath.getLocations();
}
```

## What is searched, by default

By default, the classloaders found in the environment are searched: the context classloader of the calling thread, the classloader of the caller's own class, the system classloader, and their parents, in the order in which they would be asked to load a class. The `java.class.path` system property and the module system are consulted too.

The classpath elements that a jarfile on the classpath *declares* are found as well, and added at the position they are reached from: the jarfiles in its automatic lib dirs, and the entries of its manifest's `Class-Path` and `Bundle-Classpath` attributes. Each of those may declare more, so this is recursive.

A classpath element that is reached more than once is listed only at the first position it is reached at, which is the position that decides which copy of a duplicated class is loaded. A classpath element that could not be opened, or that is not a jarfile, is still reported -- a classloader may name a jarfile or directory that is not there.

## ClasspathFinder

An instance is not thread-safe while it is being configured, but `find()` may be called any number of times, and returns a new `Classpath` each time. The configuration methods return `this`, so they can be chained.

| Method | Effect |
| --- | --- |
| `Classpath find()` | Find the classpath elements and the modules. Throws `IllegalStateException` if the thread was interrupted while the jarfiles were being read. |
| `ClasspathFinder verbose()` | Log what is found to the `io.github.classgraph.ClassGraph` logger, at `INFO` level. For diagnosis only; not a stable output format. |
| `ClasspathFinder enableURLScheme(String scheme)` | Allow classpath elements to be named by a URL with the given scheme, e.g. `"http"`. Only `file:` URLs are allowed by default. An element with a scheme that has not been enabled is still reported, but is not opened, so the elements it declares are not found. |

### Narrowing or widening what is searched

| Method | Effect |
| --- | --- |
| `overrideClasspath(String classpath)` | Search this classpath instead of the one the environment declares, with elements separated by `File.pathSeparatorChar`. The classloaders, `java.class.path` and the modules are all ignored. |
| `overrideClasspath(Object... elements)` | The same, but each argument is one classpath entry and is *not* split on `File.pathSeparatorChar`. An element may be of any type whose `toString()` is a location, e.g. `String`, `File` or `Path`. |
| `overrideClasspath(Iterable<?> elements)` | The same, for a collection. A single `Path` passed here is treated as one classpath entry, not as a sequence of its name elements. |
| `overrideClassLoaders(ClassLoader... classLoaders)` | Search these classloaders instead of the ones found in the environment. This also causes `java.class.path` to be ignored. |
| `addClassLoader(ClassLoader classLoader)` | Search this classloader as well as the ones found in the environment. Can only widen the search, never narrow it, and has no effect if the classpath is overridden. |
| `ignoreParentClassLoaders()` | Do not search the parents of the classloaders that are searched. Elements that only a parent declares are left out. |
| `registerClassLoaderHandler(ClassLoaderHandler handler)` | Teach this library how to read the classpath out of a classloader that it does not already know about. Registered handlers are offered each classloader before the built-in handlers are, so a registered handler can also override a built-in one. See [writing a `ClassLoaderHandler`](https://github.com/classgraph/classgraph/wiki/ClassGraph-Constructor-API#configuring-the-classgraph-instance) for an example. |
| `overrideModuleLayers(ModuleLayer... layers)` | Search these module layers instead of the ones visible from the caller. Use this if the calling code does not itself run within the module layer whose modules are wanted. |
| `addModuleLayer(ModuleLayer layer)` | Search this module layer as well as the ones visible from the caller. |
| `ignoreModules()` | Do not look for modules at all, so `Classpath#getModules()` is empty and only classpath elements are reported. |

## Classpath

| Method | Returns |
| --- | --- |
| `List<ClasspathEntry> getEntries()` | The classpath elements, in the order the classloaders would search them, including the elements declared by jarfiles on the classpath. Unmodifiable. |
| `List<String> getLocations()` | The `location()` of each entry, in the same order. Unmodifiable. |
| `List<ModuleReference> getModules()` | The modules this JVM can see, system modules first, each group in name order. Includes the automatic modules created for jars on the classpath. Empty if `ignoreModules()` was called, or if the classpath was overridden. |
| `List<ModuleReference> getSystemModules()` | The modules whose name starts with `java.`, `jdk.`, `javafx.` or `oracle.`, in name order -- the ones that ship with the JDK. |
| `List<ModuleReference> getNonSystemModules()` | The modules other than those, in name order. |
| `ModulePathInfo getModulePathInfo()` | The module path switches this JVM was launched with. |
| `Vfs getVfs()` | The [virtual filesystem](https://github.com/classgraph/classgraph/wiki/Vfs-API) that the jarfiles' manifests were read through, so that a classpath element can be read without opening it a second time. A `ClasspathEntry#location()` can be handed straight to `Vfs#open(String)`, whether it names a directory, a jarfile or a jarfile nested inside another jarfile. Closed by `close()`, so do not close it yourself, and do not let anything it hands out escape the block. |
| `void close()` | Close the jarfiles that were opened to read their manifests, and delete any temporary files. Calling it more than once has no further effect. |

`toString()` returns the classpath elements and then the modules, one per line.

Modules are reported as JDK [`ModuleReference`](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/module/ModuleReference.html) objects: `module.descriptor().name()` is the module name, and `module.location()` is an `Optional<URI>` naming where it was loaded from.

## ClasspathEntry

A `record` describing one element of the classpath: a directory or a jarfile that classes and resources are loaded from.

| Component | Meaning |
| --- | --- |
| `String location()` | Where the element is. An absolute path for a local directory or jarfile, with `/` as the separator on every platform. A jarfile nested inside another jarfile is written in the Java `outer.jar!/inner.jar` form. Anything that is not a local file, e.g. an element served over HTTP by a container, is the URL or URI it was found as. The location is not checked, so it may name something that does not exist. |
| `String classLoaderName()` | The `toString()` of the classloader this element was obtained from, or null if it did not come from a classloader -- for example an entry from `java.class.path`, or from an overridden classpath. Only the string is kept, so that finding the classpath does not keep a classloader alive. |
| `List<String> packageRootPrefixes()` | The directory prefixes to look for within this element and strip if present, because a classloader of this type can put the root of the package hierarchy below them, e.g. `"BOOT-INF/classes/"` for a Spring Boot jar. These are the layouts the classloader *could* have used, not the ones this element actually uses, so a prefix is listed whether or not a directory with that name is there. Empty for a classloader whose elements always have their classes at the root; never contains the empty string. |

`toString()` is the location, followed by the classloader name in square brackets if there is one.

## ModulePathInfo

The module system switches the JVM was launched with, read from the runtime's own commandline arguments. This covers only what was named on the commandline -- it does not include the traditional classpath, or the system modules, which the runtime adds by itself.

Each getter returns an unmodifiable, insertion-ordered `Set` of the switch's values, in the order they were given on the commandline. A switch that was not used gives an empty set, and a switch that was used more than once contributes all of its values to the same set.

| Method | Switch | One entry looks like |
| --- | --- | --- |
| `Set<String> getModulePath()` | `--module-path` / `-p` | one module path element (the switch value is split on `File.pathSeparatorChar`) |
| `Set<String> getAddModules()` | `--add-modules` | a module name (the switch value is split on `,`). `ALL-DEFAULT`, `ALL-SYSTEM` and `ALL-MODULE-PATH` are valid names here; see [JEP 261](https://openjdk.java.net/jeps/261) |
| `Set<String> getPatchModules()` | `--patch-module` | `<module>=<file>` |
| `Set<String> getAddExports()` | `--add-exports` | `<source-module>/<package>=<target-module>(,<target-module>)*` |
| `Set<String> getAddOpens()` | `--add-opens` | `<source-module>/<package>=<target-module>(,<target-module>)*` |
| `Set<String> getAddReads()` | `--add-reads` | `<source-module>=<target-module>` |

`getAddExports()` and `getAddOpens()` also include any `Add-Exports` and `Add-Opens` entries found in the manifests of jarfiles that were scanned, in the form `<source-module>/<package>=ALL-UNNAMED`. `addExportsEntry(String)` and `addOpensEntry(String)` are what the scanner calls to add those.
