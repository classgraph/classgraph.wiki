<img alt="ClassGraph Logo" height="240" width="240" src="https://github.com/classgraph/classgraph/wiki/ClassGraphLogo.png">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img alt="Duke Award Logo" height="240" src="https://github.com/classgraph/classgraph/wiki/Duke-noborder.png">

ClassGraph is a fast classpath scanner and module scanner for JVM languages, enabling *lightweight metaprogramming* in JVM languages: the ability to write code that analyzes or responds to the properties of other code.

> **ClassGraph 5.x.** This wiki describes ClassGraph 6.x, which requires JDK 25 or newer. ClassGraph 5.x has the same API and the same behavior, runs on JDK 17 or newer, and is kept in sync with 6.x for critical bug-fix releases, so everything here applies to 5.x as well. On JDK 17 to 24, two things behave differently, because the JDK does: below JDK 22, reading a memory-mapped `ByteBuffer` after the `ScanResult` or `Vfs` that owns it has been closed takes a `SIGSEGV` that kills the JVM, rather than throwing `IllegalStateException` (files are memory-mapped only on Windows, so this can only happen there); and on JDK 17 to 23, if you enable the Security Manager with `-Djava.security.manager=allow`, ClassGraph does not run its reflective calls inside `AccessController#doPrivileged`, so grant the calling code the permissions ClassGraph needs.

## Contents

* [Saying what to scan](#saying-what-to-scan)
* [ClassGraph API](#classgraph-api)
* [The five libraries](#the-five-libraries)
* [Downloading/Building](#downloadingbuilding)
* [Reading the classpath of a hidden classloader](#reading-the-classpath-of-a-hidden-classloader)
* [Use with maven-shade-plugin](#use-with-maven-shade-plugin)
* [Use as a module](#use-as-a-module)

## Saying what to scan

**Nothing is scanned unless it is enabled**, so a `ClassGraph` with no `enable` method called finds nothing at all:

```java
try (ScanResult scanResult = new ClassGraph()
        .enableNonSystemModules()   // scan the modules of the visible module layers
        .enableClasspath()          // scan the classpath of every classloader that can be found
        .enableClassInfo().acceptPackages("com.xyz").scan()) {
    // ...
}
```

The methods that say *where* to scan come in pairs. The method with **no arguments** enables the sources found in the current runtime environment; the method that takes **varargs** enables exactly the sources it is given:

| No arguments: scan what is in the environment | Varargs: scan exactly what is named |
| --- | --- |
| `enableClasspath()` -- every classpath element of every classloader that can be found -- the thread context classloader, the system classloader, the classloader of the class in any frame of the call stack, and the ancestors of all of those, including `java.class.path` | `enableClassLoaders(ClassLoader...)`, `enableClasspathEntries(Object...)` |
| `enableDetectedModuleLayers()` -- the module layers that are visible to the caller, and the boot layer | `enableModuleLayers(ModuleLayer...)` |

Calling only the varargs method scans just what you name, and nothing from the environment. Calling both scans the environment as well. (`enableSystemModules()` and `enableNonSystemModules()` say which *kinds* of module to scan, and scan the visible module layers unless `enableModuleLayers(...)` named layers of its own.) Modules are always scanned before the classpath, since that is the order in which the JVM resolves a class. See [Saying what to scan](https://github.com/classgraph/classgraph/wiki/ClassGraph-Constructor-API#saying-what-to-scan) for the full rule.

## ClassGraph API

* **Start here:**
  * [Code examples](https://github.com/classgraph/classgraph/wiki/Code-examples)
  * [ClassGraph API overview](https://github.com/classgraph/classgraph/wiki/ClassGraph-API)
  * [Recipes](https://github.com/classgraph/classgraph/wiki/Recipes) -- over sixty worked examples, from setting up a scan to reading jarfiles without scanning
* **Additional documentation:**
  * [JavaDoc](https://javadoc.io/doc/io.github.classgraph/classgraph/)
  * [Porting ClassGraph 4.x code to ClassGraph 6.x](https://github.com/classgraph/classgraph/wiki/Porting-ClassGraph-4.x-code-to-ClassGraph-6.x)
  * [Classpath specification mechanisms](https://github.com/classgraph/classgraph/wiki/Classpath-Specification-Mechanisms) -- what ClassGraph can find, and where
  * [Build-time scanning](https://github.com/classgraph/classgraph/wiki/Build-Time-Scanning) -- scanning in Maven or Gradle, for Android, and for GraalVM `native-image`
  * [How fast is ClassGraph?](https://github.com/classgraph/classgraph/wiki/How-fast-is-ClassGraph)
  * [Memory mapping benchmark](https://github.com/classgraph/classgraph/wiki/Memory-Mapping-Benchmark) -- why ClassGraph memory-maps jarfiles on Windows and not anywhere else
  * [Shading ClassGraph](https://github.com/classgraph/classgraph/wiki/Shading-ClassGraph)

## The five libraries

ClassGraph is published as five Maven artifacts, each of which is also a Java module. Each artifact depends on the one above it in this table, so a project needs only the dependency for the widest part of ClassGraph it uses:

| Artifact | Module | Contents | Documentation |
| --- | --- | --- | --- |
| `io.github.classgraph:classgraph-base` | `io.github.classgraph.base` | Shared internals, and the verbose-log types `ClassGraphLog` and `LogNode` | — |
| `io.github.classgraph:classgraph-vfs` | `io.github.classgraph.vfs` | A read-only virtual filesystem over directories, jarfiles and modules | [Vfs API](https://github.com/classgraph/classgraph/wiki/Vfs-API) |
| `io.github.classgraph:classgraph-classpath` | `io.github.classgraph.classpath` | Finding the classpath and the module path | [Classpath API](https://github.com/classgraph/classgraph/wiki/Classpath-API) |
| `io.github.classgraph:classgraph` | `io.github.classgraph` | Scanning, and the class graph API | [ClassGraph API](https://github.com/classgraph/classgraph/wiki/ClassGraph-API) |
| `io.github.classgraph:classgraph-viz` | `io.github.classgraph.viz` | GraphViz `.dot` file generation | [GraphViz API](https://github.com/classgraph/classgraph/wiki/GraphViz-API) |

Depending on `classgraph` therefore brings in `classgraph-classpath`, `classgraph-vfs` and `classgraph-base` too, and that is all most projects need. Replace `X.Y.Z` with the latest [release number](https://github.com/classgraph/classgraph/releases):

```xml
<dependency>
    <groupId>io.github.classgraph</groupId>
    <artifactId>classgraph</artifactId>
    <version>X.Y.Z</version>
</dependency>
```

A project that depends on only one ClassGraph artifact needs nothing more, since that artifact brings in the others at its own version. A bill of materials, `io.github.classgraph:classgraph-bom` (published from 6.0.1 and 5.0.1 on), is useful only for a project that depends directly on more than one ClassGraph artifact, or whose other dependencies bring in a ClassGraph artifact at a different version; see the [project homepage](https://github.com/classgraph/classgraph#maven-dependency).

The two lower libraries can also be used on their own, without scanning anything: `classgraph-classpath` finds the classpath and the module path of the running JVM, and `classgraph-vfs` reads directories, jarfiles and modules -- including jarfiles nested inside other jarfiles to any depth -- through one read-only virtual filesystem.

`classgraph-base` exports only two types, `ClassGraphLog` and `LogNode`, which together are the verbose log that ClassGraph writes to and hands to any code it calls out to, such as a `ClassLoaderHandler`. It is rarely named directly by a project that uses ClassGraph -- it is listed here mostly because it appears in dependency trees.

## Downloading/Building

See the [GitHub project homepage](https://github.com/classgraph/classgraph#downloading) for downloading/building instructions.

## Reading the classpath of a hidden classloader

The JDK enforces strong encapsulation, which means that ClassGraph may not be able to find the classpath of your project, if all of the following are true:

* You are using a legacy classloader (rather than the module system)
* The legacy classloader does not expose its classpath via a public field or method
* The classloader is loaded in a different module from your user code

**If ClassGraph cannot find your classes, and the classes are loaded by a classloader like this, you have probably run into this problem.**

ClassGraph can use the library [Narcissus](https://github.com/toolfactory/narcissus) (also by the ClassGraph author) to circumvent Java's access checks and strong encapsulation, in order to read the classpath from private fields and methods of classloaders. Narcissus reads fields and invokes methods through JNI, which is not subject to Java's access controls.

To use Narcissus, add it to your project as an extra dependency, with `X.Y.Z` replaced by the latest [Narcissus release number](https://github.com/toolfactory/narcissus/releases):

```xml
<dependency>
    <groupId>io.github.toolfactory</groupId>
    <artifactId>narcissus</artifactId>
    <version>X.Y.Z</version>
</dependency>
```

ClassGraph looks Narcissus up reflectively, and uses it automatically if it is on the classpath -- there is nothing to configure. If Narcissus is on the module path rather than the classpath, it is used only if the module system resolves it, which it does not do just because the jar is there: add `requires io.github.toolfactory.narcissus;` to your `module-info.java`, or launch the JVM with `--add-modules io.github.toolfactory.narcissus`. If it is not present, or its native library cannot be loaded, ClassGraph falls back to ordinary reflection.

Two caveats:

* Narcissus includes a native library, and only Linux x64, Linux arm64, Windows x64, Windows arm64, macOS x64 and macOS arm64 are currently supported. (Feel free to contribute native code builds for other platforms or architectures.)
* To avoid the warning `WARNING: java.lang.System::load has been called by io.github.toolfactory.narcissus.LibraryLoader in an unnamed module` on the commandline, add `--enable-native-access=ALL-UNNAMED` to your JVM launch arguments (`--enable-native-access=io.github.toolfactory.narcissus` if Narcissus is on the module path). The JDK always warns when a native library is loaded without this argument.

If you need Narcissus to read your classpath, **please ask the maintainers of your runtime environment to expose the full classpath from their classloader using a public method or field.** Narcissus is a stopgap, not a permanent answer: the JDK is progressively restricting the use of JNI, and the `--enable-native-access` warning above is scheduled to become a hard error, at which point Narcissus will not load at all unless the JVM is launched with that flag. A public accessor on the classloader is the only fix that keeps working without a commandline flag.

## Use with maven-shade-plugin

If you use ClassGraph with maven-shade-plugin, you need to shade [`io.github.classgraph.`](https://github.com/classgraph/classgraph/wiki/Shading-ClassGraph).

## Use as a module

Every ClassGraph jarfile includes a `module-info.class` file, which means it can be added to your project as a Java module. If you are calling ClassGraph from code in a named module, ClassGraph *must* be added to the module path as a module, rather than included in the traditional classpath (you can't call non-modular code from modular code).

### Requiring the ClassGraph module

To use ClassGraph as a Java module, add the jar dependency to your project's module path, then add the following to your `module-info.java`:

```
requires io.github.classgraph;
```

The `io.github.classgraph` module requires the classpath finder, the archive reader and the shared internals transitively, so this one `requires` clause is all that is needed. If you are using the GraphViz library, `requires io.github.classgraph.viz;` transitively requires `io.github.classgraph` in turn, so it can replace the clause above.

If when trying to run your code, you get the following exception, the problem is that the code you are trying to run is modular, but the ClassGraph jar was added to the regular classpath, not the module path, *or* vice versa:

```
java.lang.NoClassDefFoundError: io/github/classgraph/ClassGraph
```

In this case, if you manually added the ClassGraph jar to an Eclipse project, go to *Project Properties > Java Build Path > Libraries > Classpath > classgraph-X.Y.Z.jar*, open the dropdown, double click on *Is not modular*, and check the box at the top, *Defines one or more modules*, then *OK*, then *Apply and Save*.

If you are launching from the commandline, make sure both your project and ClassGraph are on the module path, not the classpath.

### Exporting your module to ClassGraph (scanning classes in modules)

The Java Platform Module System enforces strict encapsulation on both classes and resources. ClassGraph reads classfiles directly, so to some degree it can get around visibility restrictions, as long as the module <i>exports</i> the package that the classfile is contained within, since classfiles are just like any other files from the point of view of listing resources. If the classfile can be read, even if the class itself is non-public or its fields or methods are non-public, ClassGraph can still build `ClassInfo`, `FieldInfo` and `MethodInfo` objects, as long as you call `ClassGraph#ignoreClassVisibility()`, `ClassGraph#ignoreFieldVisibility()` and/or `ClassGraph#ignoreMethodVisibility()` before starting the scan.

Note also that ClassGraph uses reflective access (often to private fields and/or methods) to get the classpath URLs and paths from classloaders. If a classloader is in a module that is not open to ClassGraph, this can fail; see [Reading the classpath of a hidden classloader](#reading-the-classpath-of-a-hidden-classloader) above.

In short:

1. If you want ClassGraph to be able to scan classfiles or resources in a package, the package or the module must be *exported*, either to ClassGraph or to the world.
2. If ClassGraph cannot read your classpath from your classloader, you need to open the module containing your classloader to ClassGraph, or add Narcissus to your project.

Your options for opening the module or package to ClassGraph or to the world, given a module name of `your.module` and a package name of `your.pkg`, are:

1. Open the entire module for reflection:
  ```java
    open module your.module {
        requires io.github.classgraph;
    }
  ```
2. Open only selected package(s) for reflection:
  ```java
    module your.module {
        requires io.github.classgraph;
        opens your.pkg;
    }
  ```
3. Open selected package(s) to ClassGraph specifically:
  ```java
    module your.module {
        requires io.github.classgraph;
        opens your.pkg to io.github.classgraph;
    }
  ```
