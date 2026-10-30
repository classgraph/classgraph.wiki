> **Use ClassGraph 6.x wherever you can, i.e. on JDK 25 or newer.** All legacy code has been removed
> from 6.x, including the workarounds for older JDKs and the reflection-based workarounds, so it is
> the most future-proof version. ClassGraph 4.x and 5.x are stop-gaps for projects that cannot yet
> run on a recent JDK.
>
> **ClassGraph 5.x.** This page describes ClassGraph 6.x, which requires JDK 25 or newer. ClassGraph
> 5.x has the same API and the same behavior, runs on JDK 17 or newer, and is kept in sync with 6.x
> for critical bug-fix releases. To port to 5.x, follow this page and read "6.x" as "5.x" throughout.
> On JDK 17 to 24, two things behave differently, because the JDK does: below JDK 22, reading a
> memory-mapped `ByteBuffer` after the `ScanResult` or `Vfs` that owns it has been closed takes a
> `SIGSEGV` that kills the JVM, rather than throwing `IllegalStateException` (files are memory-mapped
> only on Windows, so this can only happen there); and on JDK 17 to 23, if you enable the Security
> Manager with `-Djava.security.manager=allow`, ClassGraph does not run its reflective calls inside
> `AccessController#doPrivileged`, so grant the calling code the permissions ClassGraph needs.

ClassGraph 6.x does not maintain source or binary compatibility with ClassGraph 4.x. This page is a
complete, step-by-step guide to porting a project from the 4.x API to the 6.x API.

**NOTE: The best way to port your ClassGraph-4.x code to Classgraph-6.x is to point your coding agent at this porting guide.**

## Contents

* [Porting with Claude Code](#porting-with-claude-code)
* [The biggest change: nothing is scanned unless it is enabled](#the-biggest-change-nothing-is-scanned-unless-it-is-enabled)
* [Step 1: Update the dependency](#step-1-update-the-dependency)
* [Step 2: Update `module-info.java`](#step-2-update-module-infojava)
* [Step 3: Rename the deprecated methods](#step-3-rename-the-deprecated-methods)
* [Step 4: Rename the hierarchy and annotation queries](#step-4-rename-the-hierarchy-and-annotation-queries)
* [Step 5: Rename everything else](#step-5-rename-everything-else)
* [Step 6: Replace the removed features](#step-6-replace-the-removed-features)
* [Step 7: Fix the code that no longer compiles](#step-7-fix-the-code-that-no-longer-compiles)
* [Step 8: Review the changes that compile but behave differently](#step-8-review-the-changes-that-compile-but-behave-differently)
* [Step 9: Rebuild and test](#step-9-rebuild-and-test)
* [Optional: adopt the new capabilities](#optional-adopt-the-new-capabilities)
* [Appendix A: internal package moves](#appendix-a-internal-package-moves)
* [Appendix B: the ClassGraph 4.x documentation](#appendix-b-the-classgraph-4x-documentation)

## Porting with Claude Code

This guide is written to be followed literally, by a person or by a coding agent. If you use
[Claude Code](https://claude.com/claude-code), open a terminal in your project's git repository and
give it this prompt:

> Port this repository from the ClassGraph 4.x API to the ClassGraph 6.x API, by following
> https://github.com/classgraph/classgraph/wiki/Porting-ClassGraph-4.x-code-to-ClassGraph-6.x
> exactly. Start with "The biggest change: nothing is scanned unless it is enabled", then work
> through the steps in order. Do not skip Step 8: those are the changes that still
> compile but behave differently, so the compiler will not find them for you. When you are done,
> build the project and run its tests, and tell me every place where you had to make a judgment call.

Commit your work first, so that you can read the diff afterward and revert if you need to.

Two things to tell it if they apply to your project: that you are porting a **library** whose own API
exposes ClassGraph types (so the renames propagate to your users), and any place where you rely on
ClassGraph's behavior in a way the guide should not silently change.

## The biggest change: nothing is scanned unless it is enabled

In 4.x, `new ClassGraph().scan()` scanned the classpath and the visible module layers, and the
`override*` methods took that away again. **In 6.x nothing is scanned at all until you say what to
scan**, so a `ClassGraph` with no source-enabling method called finds nothing:

```java
try (ScanResult scanResult = new ClassGraph()
        .enableNonSystemModules()   // scan the modules of the visible module layers
        .enableClasspath()          // scan the classpath of every classloader that can be found
        .enableClassInfo().acceptPackages("com.xyz").scan()) {
    // ...
}
```

Those two lines are the 4.x default, written out. If your 4.x code called none of the `override*` or
`add*` methods, adding them to every `ClassGraph` you construct is the whole of this change.

The methods that say *where* to scan now come in pairs. **The method with no arguments enables the
sources found in the current runtime environment; the method that takes varargs enables exactly the
sources it is given:**

| No arguments: scan what is in the environment | Varargs: scan exactly what is named |
| --- | --- |
| `enableClasspath()` -- the classpath of every classloader that can be found, including `java.class.path` | `enableClassLoaders(ClassLoader...)`, `enableClasspathEntries(String \| Iterable<?> \| Object...)` |
| `enableDetectedModuleLayers()` -- the module layers visible to the caller, and the boot layer | `enableModuleLayers(ModuleLayer...)` |

Calling **only** the varargs method scans only what it names and nothing from the environment, which
is what 4.x's `override*` methods did. Calling **both** scans the environment as well as what you
named, which is what 4.x's `add*` methods did. A method that scans the environment has no overload
that scans only what is named, and a method that scans what is named has no overload that scans the
environment. That is the reason for the rename: in 4.x the difference between "instead of" and "as
well as" was carried by the method name, and was easy to get wrong.

`enableSystemModules()` and `enableNonSystemModules()` say which *kinds* of module to scan, not where
to look for them. They search the module layers visible to the caller if you name no layers of your
own; name a layer with `enableModuleLayers(...)`, and only the layers you named are searched, unless
you call `enableDetectedModuleLayers()` too. There is no `enableModules()` in 6.x -- it existed only
to call the other two, which [all configuration is explicit](#all-configuration-is-explicit) no longer
allows -- so write `.enableSystemModules().enableNonSystemModules()` if you want both kinds.

Because the layer methods say only *where* to look, `enableModuleLayers(...)`,
`enableDetectedModuleLayers()` and `ignoreParentModuleLayers()` do nothing unless a kind of module is
enabled as well, and a scan that calls one of them without `enableSystemModules()` or
`enableNonSystemModules()` is refused.

The 4.x methods map across as follows:

| ClassGraph 4.x | ClassGraph 6.x |
| --- | --- |
| `new ClassGraph()` with no `override*` call | `.enableClasspath().enableNonSystemModules()` |
| `overrideClasspath(cp)` | `.enableClasspathEntries(cp)` -- and do not call `.enableClasspath()` |
| `overrideClassLoaders(cl...)` | `.enableClassLoaders(cl...)` -- and do not call `.enableClasspath()` |
| `addClassLoader(cl)` | `.enableClassLoaders(cl).enableClasspath()` |
| `overrideModuleLayers(layer...)` | `.enableModuleLayers(layer...)` |
| `addModuleLayer(layer)` | `.enableModuleLayers(layer).enableDetectedModuleLayers()` |
| `disableModuleScanning()` | enable no module source and no kind of module: leave out `.enableNonSystemModules()` / `.enableSystemModules()` / `.enableModuleLayers(...)` / `.enableDetectedModuleLayers()` |
| `enableSystemJarsAndModules()` | `.enableSystemJars()` for the JRE's own `lib`/`ext` jars, `.enableSystemModules()` for system modules -- see [`acceptLibOrExtJars()` and `rejectLibOrExtJars()`](#acceptliborextjars-and-rejectliborextjars) |
| `ignoreParentClassLoaders()`, `ignoreParentModuleLayers()` | unchanged -- they narrow what is reached from an enabled source, so a scan that calls one without enabling a source of its kind is refused |

The rows after the first change what the first row gives you, since 4.x scanned the classpath and the
non-system modules unless told otherwise: `new ClassGraph().overrideModuleLayers(layer)` becomes
`.enableClasspath().enableNonSystemModules().enableModuleLayers(layer)`. The exception is
`overrideClasspath(...)`, after which 4.x scanned no non-system modules, so leave out
`.enableNonSystemModules()` as well as `.enableClasspath()`. After `overrideClassLoaders(...)`, 4.x
scanned the non-system modules only if one of the classloaders was the JDK's application classloader;
see [Other behavior changes](#other-behavior-changes) for how 6.x treats that classloader.

4.x's `overrideClasspath(Iterable)` and `overrideClasspath(Object...)` read every element other than a
`String`, `URL` or `URI` by its `toString()`, so an element that was itself a collection or an array
became a string such as `[/x/a.jar]`, which names no file, and was skipped.
`enableClasspathEntries(Iterable)` and `enableClasspathEntries(Object...)` replace a nested collection
or array by its own elements, to any depth, so `enableClasspathEntries(List.of(jarA), jarB)` now scans
both jars. A `String` element is still one entry, and is not split at `File.pathSeparatorChar`; to
combine a classpath string with other entries, chain the calls:
`.enableClasspathEntries(cp).enableClasspathEntries(extraJar)`. A `null` at any depth throws
`NullPointerException`, and a `ClassLoader` at any depth throws `IllegalArgumentException`, as does a
call whose elements hold no entry at all, such as `enableClasspathEntries(List.of(List.of()))`.
A `Stream`, `Iterator` or `Enumeration` at any depth (unless it is also an `Iterable`) throws
`IllegalArgumentException` too, since it cannot be read without being used up; 4.x read it by its
`toString()`, such as `java.util.stream.ReferencePipeline$Head@1b6d3586`, and skipped it, so the
entries it held were silently not scanned. Collect it into a `List` first. An `Iterable` that is not a
`Collection` and yields only itself, such as an Ant `Resource`, is still one entry, read by its
`toString()`, as in 4.x.

There is no `enableJavaClassPath()`: the `java.class.path` system property stands in for the
inaccessible classpath of the application classloader, and `enableClasspath()` contributes it at that
classloader's own position in the classloader order.

Each call adds to the end of the list of things to scan, so classpath sources are scanned in the
order the calls were made. **Modules are always scanned before all of them**, whatever order they
were enabled in, since that is the order in which the JVM resolves a class: a module is searched
before the classpath, and even before a classloader delegates to its parent.

> 💡 A class in a module that was not scanned can still have its classfile *read*, if it is needed to
> complete the class graph above an accepted class -- this is what completes a superclass chain up to
> `java.lang.Object`, even when no module was enabled. Such a class is an *external class*: the class
> graph is completed through it, but it is never itself reported in the scan results unless
> `.enableExternalClasses()` is called. Rejecting a module with `.rejectModules()` prevents even the
> read. Accepting a module by name with `.acceptModules()` does **not** enable
> a module source: `acceptModules()` narrows what is scanned, it does not add anything to scan.

See [Saying what to scan](https://github.com/classgraph/classgraph/wiki/ClassGraph-Constructor-API#saying-what-to-scan)
for the full rule. The same rule and the same method names apply to `ClasspathFinder` in the
`classgraph-classpath` library -- see [Saying what to search](https://github.com/classgraph/classgraph/wiki/Classpath-API#saying-what-to-search).

## Step 1: Update the dependency

ClassGraph 4.x shipped as one jar. ClassGraph 6.x is split into several, so that a project depends
only on the part of ClassGraph it uses. Each artifact depends on the one above it:

| Artifact | Java module | Contents |
| --- | --- | --- |
| `io.github.classgraph:classgraph-base` | `io.github.classgraph.base` | Shared support, including the public `ClassGraphLog` and `LogNode` logging API |
| `io.github.classgraph:classgraph-vfs` | `io.github.classgraph.vfs` | A read-only virtual filesystem over directories, jarfiles and modules |
| `io.github.classgraph:classgraph-classpath` | `io.github.classgraph.classpath` | Finding the classpath and the module path |
| `io.github.classgraph:classgraph` | `io.github.classgraph` | Scanning, and the class graph API |
| `io.github.classgraph:classgraph-viz` | `io.github.classgraph.viz` | GraphViz .dot file generation |

**If you use the scanning API** (`new ClassGraph()`, `ScanResult`, `ClassInfo` and the rest), keep
depending on `classgraph`. The artifact id and group id are unchanged, and the other artifacts come
in transitively:

```xml
<dependency>
    <groupId>io.github.classgraph</groupId>
    <artifactId>classgraph</artifactId>
    <version>6.0.0</version>
</dependency>
```

**If you also generate GraphViz .dot files**, add `classgraph-viz` as well, since the generators are no
longer in the core artifact (see [Step 6](#graphviz-dot-file-generation)).

**If you use only the classpath finder or only the virtual filesystem**, you can now depend on
`classgraph-classpath` or `classgraph-vfs` alone. See
[the new capabilities](#optional-adopt-the-new-capabilities).

ClassGraph 6.x requires **JDK 25 or newer**, to build and to run (for JDK 17 to 24, see the note at
the top of this page). If your project still targets JDK 8 through 16, stay on the last 4.x release;
it is not going away.

## Step 2: Update `module-info.java`

If your project is modular, the `requires io.github.classgraph;` line still covers the scanning API,
and nothing needs to change. Add a `requires` line for each further ClassGraph module you use:

```java
requires io.github.classgraph;          // Scanning and the class graph API
requires io.github.classgraph.viz;      // Only if you generate .dot files
requires io.github.classgraph.classpath; // Only if you use ClasspathFinder directly
requires io.github.classgraph.vfs;      // Only if you use Vfs directly
```

Only the `io.github.classgraph.viz` line is ever strictly needed: `io.github.classgraph` requires
`io.github.classgraph.classpath` transitively, which requires `io.github.classgraph.vfs`, which
requires `io.github.classgraph.base`, so a module that requires `io.github.classgraph` can already
read all four. Naming the ones you use directly is still worth doing, and is required if you depend
on `classgraph-classpath` or `classgraph-vfs` without depending on `classgraph`.

ClassGraph no longer requires the `java.xml` or `jdk.unsupported` modules, which 4.x did, so a
`jlink` image for an application that uses ClassGraph need not include them.

If you use `maven-shade-plugin`, the packages to relocate have changed: there is no longer a `nonapi`
top-level package, so relocating `io.github.classgraph` now covers all of ClassGraph. See
[Shading ClassGraph](https://github.com/classgraph/classgraph/wiki/Shading-ClassGraph).

## Step 3: Rename the deprecated methods

Everything that was deprecated in 4.x is gone under its 4.x name. Most of them are pure renames, with
a direct replacement that behaves the same way:

| ClassGraph 4.x | ClassGraph 6.x |
| --- | --- |
| `ClassGraph#whitelistPackages` | `ClassGraph#acceptPackages` |
| `ClassGraph#whitelistPackagesNonRecursive` | `ClassGraph#acceptPackagesNonRecursive` |
| `ClassGraph#whitelistPaths` | `ClassGraph#acceptPaths` |
| `ClassGraph#whitelistPathsNonRecursive` | `ClassGraph#acceptPathsNonRecursive` |
| `ClassGraph#whitelistClasses` | `ClassGraph#acceptClasses` |
| `ClassGraph#whitelistJars` | `ClassGraph#acceptJars` |
| `ClassGraph#whitelistModules` | `ClassGraph#acceptModules` |
| `ClassGraph#whitelistClasspathElementsContainingResourcePath` | `ClassGraph#acceptClasspathElementsContainingResourcePath` |
| `ClassGraph#blacklistPackages` | `ClassGraph#rejectPackages` |
| `ClassGraph#blacklistPaths` | `ClassGraph#rejectPaths` |
| `ClassGraph#blacklistClasses` | `ClassGraph#rejectClasses` |
| `ClassGraph#blacklistJars` | `ClassGraph#rejectJars` |
| `ClassGraph#blacklistModules` | `ClassGraph#rejectModules` |
| `ClassGraph#blacklistClasspathElementsContainingResourcePath` | `ClassGraph#rejectClasspathElementsContainingResourcePath` |
| `ScanResult#getResourcesWithPathIgnoringWhitelist` | `ScanResult#getResourcesWithPathIgnoringAccept` |
| `FieldInfo#getModifierStr` | `FieldInfo#getModifiersString` |

The rest of the 4.x deprecations are not renames, and are covered in
[Step 6](#step-6-replace-the-removed-features): `whitelistLibOrExtJars` and `blacklistLibOrExtJars`
are [removed outright](#acceptliborextjars-and-rejectliborextjars);
`generateGraphVizDotFileFromClassDependencies()` is one of
[the .dot file methods that moved](#graphviz-dot-file-generation); and the deprecated
[`ResourceList#forEach*` overloads](#resourcelistforeachthrowingioexception) are replaced by a
smaller set of methods that reuses two of their names, so ⚠️ a `forEachByteArray(consumer)`,
`forEachInputStream(consumer)` or `forEachByteBuffer(consumer)` call still compiles but
[behaves differently](#foreach-now-throws-ioexception).

## Step 4: Rename the hierarchy and annotation queries

In 4.x, `getSubclasses()`, `getInterfaces()`, `getAnnotationInfo()` and the rest returned the
**transitive** answer, and you narrowed it to the directly-related classes by calling `.directOnly()`.
Nothing in the name said which one you were getting. Each query is now spelled out as either
`getAll...` (transitive, which is what 4.x returned) or `getDirect...` (what `.directOnly()` gave you).

**Read this table carefully.** The 4.x name is gone, so your code will not compile until you choose
one of the two columns. The safe default, which keeps the 4.x behavior, is the middle column, not the
right one.

| ClassGraph 4.x | Same behavior as 4.x | Direct only |
| --- | --- | --- |
| `ClassInfo#getSubclasses()` | `ClassInfo#getAllSubclasses()` | `ClassInfo#getDirectSubclasses()` |
| `ClassInfo#getSuperclasses()` | `ClassInfo#getAllSuperclasses()` | `ClassInfo#getSuperclass()` (single) |
| `ClassInfo#getInterfaces()` | `ClassInfo#getAllSuperinterfaces()` | `ClassInfo#getDirectSuperinterfaces()` |
| `ClassInfo#getClassesImplementing()` | `ClassInfo#getAllClassesImplementing()` | `ClassInfo#getDirectClassesImplementing()` |
| `ClassInfo#getSubinterfaces()` | `ClassInfo#getAllSubinterfaces()` | `ClassInfo#getDirectSubinterfaces()` |
| `ClassInfo#getAnnotations()` | `ClassInfo#getAllAnnotations()` | `ClassInfo#getDirectAnnotations()` |
| `ClassInfo#getAnnotationInfo()` | `ClassInfo#getAllAnnotationInfo()` | `ClassInfo#getDirectAnnotationInfo()` |
| `ClassInfo#getAnnotationInfo(Class \| String)` | `ClassInfo#getAllAnnotationInfo(Class \| String)` | `ClassInfo#getDirectAnnotationInfo(Class \| String)` |
| `ClassInfo#getAnnotationInfoRepeatable(Class \| String)` | `ClassInfo#getAllAnnotationInfoRepeatable(...)` | `ClassInfo#getDirectAnnotationInfoRepeatable(...)` |
| `ClassMemberInfo` / `MethodInfo` / `FieldInfo` `#getAnnotationInfo(...)` | `#getAllAnnotationInfo(...)` | `#getDirectAnnotationInfo(...)` |
| `ClassMemberInfo` / `MethodInfo` / `FieldInfo` `#getAnnotationInfoRepeatable(...)` | `#getAllAnnotationInfoRepeatable(...)` | `#getDirectAnnotationInfoRepeatable(...)` |
| `MethodParameterInfo#getAnnotationInfo(...)` | `#getAllAnnotationInfo(...)` | `#getDirectAnnotationInfo(...)` |
| `MethodParameterInfo#getAnnotationInfoRepeatable(...)` | `#getAllAnnotationInfoRepeatable(...)` | `#getDirectAnnotationInfoRepeatable(...)` |
| `PackageInfo` / `ModuleInfo` `#getAnnotationInfo(...)` | *(see the warning below)* | `#getDirectAnnotationInfo(...)` |
| `ScanResult#getSubclasses(Class \| String)` | `ScanResult#getAllSubclasses(...)` | `ScanResult#getDirectSubclasses(...)` |
| `ScanResult#getSuperclasses(Class \| String)` | `ScanResult#getAllSuperclasses(...)` | `getSuperclass()` on the `ClassInfo` |
| `ScanResult#getInterfaces(Class \| String)` | `ScanResult#getAllSuperinterfaces(...)` | `ScanResult#getDirectSuperinterfaces(...)` |
| `ScanResult#getClassesImplementing(Class \| String)` | `ScanResult#getAllClassesImplementing(...)` | `ScanResult#getDirectClassesImplementing(...)` |
| `ScanResult#getSubinterfaces(Class \| String)` | `ScanResult#getAllSubinterfaces(...)` | `ScanResult#getDirectSubinterfaces(...)` |
| `ScanResult#getAnnotationsOnClass(String)` | `ScanResult#getAllAnnotationsOnClass(...)` | `ScanResult#getDirectAnnotationsOnClass(...)` |

Five notes:

* **`PackageInfo` and `ModuleInfo` are the exception.** Their 4.x `getAnnotationInfo(...)` returned
  only the annotations written on `package-info.class` / `module-info.class`, without expanding
  meta-annotations. So for these two classes, the 4.x behavior is `getDirectAnnotationInfo(...)`,
  **not** `getAllAnnotationInfo(...)`. Both classes now have the same twelve annotation methods as
  `ClassInfo`, so `getAllAnnotationInfo()` on a package or module now expands
  meta-annotations, and `hasAnnotation()` (which asks the "all" list) answers true for a
  meta-annotation.
* **`.directOnly()` still works**, on `ClassInfoList` and `AnnotationInfoList`. If your code already
  says `getSubclasses().directOnly()`, `getAllSubclasses().directOnly()` is a correct port; but
  `getDirectSubclasses()` is the direct way to ask.
* **The reverse queries deliberately keep their names**:
  `ScanResult#getClassesWithAnnotation(...)`, `#getClassesWithAllAnnotations(...)`,
  `#getClassesWithAnyAnnotation(...)`, `#getClassesWithMethodAnnotation(...)`,
  `#getClassesWithFieldAnnotation(...)` and the rest. They return the transitive answer, as in 4.x.
* `ClassInfoList#getInterfaces()` and `ClassInfoList#getAnnotations()` are **unchanged**. They are
  list filters ("keep the entries of this list that are interfaces"), not hierarchy queries. Do not
  rename them.
* The no-argument `ScanResult#getAllInterfaces()` ("every interface in the scan result") is
  **unchanged**. Only the two per-class overloads are renamed.

All twelve annotation methods now come from a new public interface, `HasAnnotations`, implemented by
`ClassInfo`, `ClassMemberInfo` (and so `FieldInfo` and `MethodInfo`), `MethodParameterInfo`,
`PackageInfo` and `ModuleInfo`. Every
method keeps its name and signature, so nothing needs to change, but it lets you write a method that
accepts any annotated element:

```java
static boolean isDeprecated(HasAnnotations element) {
    return element.hasAnnotation(Deprecated.class);
}
```

## Step 5: Rename everything else

### `Str` is now spelled `String`

| ClassGraph 4.x | ClassGraph 6.x |
| --- | --- |
| `ClassInfo#getModifiersStr()` | `ClassInfo#getModifiersString()` |
| `ClassInfo#getTypeSignatureStr()` | `ClassInfo#getTypeSignatureString()` |
| `ClassMemberInfo#getModifiersStr()` | `ClassMemberInfo#getModifiersString()` |
| `ClassMemberInfo#getTypeDescriptorStr()` | `ClassMemberInfo#getTypeDescriptorString()` |
| `ClassMemberInfo#getTypeSignatureStr()` | `ClassMemberInfo#getTypeSignatureString()` |
| `ClassMemberInfo#getTypeSignatureOrTypeDescriptorStr()` | `ClassMemberInfo#getTypeSignatureOrTypeDescriptorString()` |
| `FieldInfo#getModifiersStr()` | `FieldInfo#getModifiersString()` |
| `MethodInfo#getModifiersStr()` | `MethodInfo#getModifiersString()` |
| `MethodParameterInfo#getModifiersStr()` | `MethodParameterInfo#getModifiersString()` |
| `ArrayClassInfo#getTypeSignatureStr()` | `ArrayClassInfo#getTypeSignatureString()` |
| `ArrayTypeSignature#getTypeSignatureStr()` | `ArrayTypeSignature#getTypeSignatureString()` |
| `BaseTypeSignature#getTypeStr()` | `BaseTypeSignature#getTypeName()` |

`BaseTypeSignature`'s method is the exception to the pattern: it returns the name of a primitive type
(`"int"`, `"void"`), not a signature string, so it is named after `Class#getTypeName()`, which returns
the same string for the same type.

### Getters, predicates and units

| ClassGraph 4.x | ClassGraph 6.x |
| --- | --- |
| `Resource#getLastModified()` | `Resource#getLastModifiedMillis()` |
| `ScanResult#classpathContentsLastModifiedTime()` | `ScanResult#getClasspathContentsLastModifiedMillis()` |
| `ScanResult#classpathContentsModifiedSinceScan()` | `ScanResult#isClasspathContentsModifiedSinceScan()` |
| `ModuleInfo#getLocation()` | `ModuleInfo#getLocationURI()` |
| `ClassGraph#setWorkerTimeout(long, TimeUnit)` | `ClassGraph#setWorkerTimeout(Duration)` |
| `ClassInfo#isAnonymousInnerClass()` | `ClassInfo#isAnonymousClass()` |
| `ClassInfo#isInnerClass()` | `ClassInfo#isNestedClass()` |
| `ClassInfo#isOuterClass()` | `ClassInfo#hasNestedClasses()` |
| `ClassInfo#getInnerClasses()` | `ClassInfo#getNestedClasses()` |
| `ClassInfo#getOuterClasses()` | `ClassInfo#getEnclosingClasses()` |

The nested-class methods now use the terms of the Java Language Specification. 4.x's
`isInnerClass()` returned true for any nested class, static or not, but the JLS calls only a
non-static nested class an inner class. The 6.x name, `isNestedClass()`, returns the same value; to
test for an inner class, use `isNestedClass() && !isStatic()`. The kind of nested class is told apart
by `isMemberClass()`, `isLocalClass()` and `isAnonymousClass()`, which match the `Class` methods of
the same names; `isMemberClass()` and `isLocalClass()` are new. A local record, enum or interface is
implicitly static, so it is a local class but not an inner class.

Both time values were already in milliseconds since the epoch, and are unchanged; the names now say
so. `Resource#getLastModifiedMillis()` still returns `0L` when the time is unknown.
`getClasspathContentsLastModifiedMillis()` reads the current timestamp of each file, as its
documentation says. 4.x before 4.8.191 returned the timestamps recorded during the scan, so the value
never changed, however the files changed.

**A scan that stops making progress now fails after one minute.** 4.x had no worker timeout: a
worker thread that never finished, for example one stuck reading a jarfile from a server that stopped
responding, blocked the scan forever. 6.x throws `ClassGraphException` once no thread of the scan
has made progress for one minute. `setWorkerTimeout(Duration)` changes the limit, and a timeout of
zero or less restores the 4.x behavior of waiting indefinitely. (4.8.195 to 4.8.198 also have a
worker timeout, set by `setWorkerTimeout(long, TimeUnit)`, with the same default of one minute; if
you call it, pass a `Duration` instead, as shown below.)

The time counts only time in which no thread of the scan made progress, where progress is a unit
of work finishing, bytes arriving while a jarfile is downloaded, bytes read while a deflated nested
jarfile is inflated, bytes written while either is spilled to a temporary file, or an entry listed in
a directory classpath element. A pause of the whole JVM, for example at a breakpoint that suspends
all threads, counts as at most one tenth of the timeout or one second, whichever is shorter. The timeout messages also say so: "Timed out
after ...ms with no progress, waiting for ...". It applies both while the calling thread waits for
the worker threads and while a thread waits for another thread that is already opening the same
classpath element, jarfile or directory, so a worker thread stuck opening a jarfile, for example one
served very slowly over the network, makes the scan fail with `ClassGraphException` rather than hang.

4.8.198 counts the time in the same way. If you used `setWorkerTimeout(long, TimeUnit)` in 4.8.195
to 4.8.197, note three differences. There the time counted from when a unit of work (opening or scanning a classpath element, or scanning a
classfile) last finished, so a single large jarfile downloaded from a slow server could make the scan
fail while it was still downloading; it did not apply while the calling thread waited for the worker
threads; and the wait for another thread opening the same element had no limit. In every version
that has it, the argument type changed: `setWorkerTimeout(5, TimeUnit.MINUTES)` becomes
`setWorkerTimeout(Duration.ofMinutes(5))`. A `Vfs` used on its own takes this limit from
`VfsSpec#setOpenWaitTimeout(Duration)` (read back with `getOpenWaitTimeout()`), whose default,
`Duration.ZERO`, waits indefinitely.

### `enableURLScheme()` is now `allowURLScheme()`

| ClassGraph 4.x | ClassGraph 6.x |
| --- | --- |
| `ClassGraph#enableURLScheme(String)` | `ClassGraph#allowURLScheme(String)` |

6.x keeps a list of denied URL schemes (see
[Other behavior changes](#other-behavior-changes)), and the new `denyURLScheme(String)` adds a
scheme to it. `allowURLScheme` takes a scheme back off it, so the pair is named allow and deny, to
match `VfsSpec#getDeniedURLSchemes()`. `enableRemoteJarScanning()` keeps its name.

### `Resource#getContentAsString()` is now `Resource#loadAsString()`

| ClassGraph 4.x | ClassGraph 6.x |
| --- | --- |
| `Resource#getContentAsString()` | `Resource#loadAsString()` |

The two methods that copy a resource's whole content out now share one name stem: `load()` for the
bytes and `loadAsString()` for the text, the same pair that
[`VfsEntry`](Vfs-API#vfsentry) uses. Both still close the `Resource` for you, and `loadAsString()`
still decodes as UTF-8. The new `loadAsString(Charset)` overload decodes in any other charset.

### `AnnotationInfo#getParameterValues(boolean)` is now two methods

| ClassGraph 4.x | ClassGraph 6.x |
| --- | --- |
| `getParameterValues()` | `getParameterValues()` |
| `getParameterValues(true)` | `getParameterValues()` |
| `getParameterValues(false)` | `getDeclaredParameterValues()` |

`getDefaultParameterValues()`, which returns the defaults declared by the annotation type, is
unchanged.

### Modules are now `java.lang.module.ModuleReference`

`ModuleRef` was a wrapper written when ClassGraph had to run on JDK 7 and 8, where
`java.lang.module` did not exist. It is gone, and the JDK's own type is used:

| ClassGraph 4.x | ClassGraph 6.x |
| --- | --- |
| `ClassInfo#getModuleRef()` | `ClassInfo#getModuleReference()` |
| `ModuleInfo#getModuleRef()` | `ModuleInfo#getModuleReference()` |
| `Resource#getModuleRef()` | `Resource#getModuleReference()` |
| `ScanResult#getModules()` | `ScanResult#getModuleReferences()` |
| `ClassGraph#getModules()` | `ClassGraph#getModuleReferences()` |

Then rewrite the accessor calls on the returned object:

| `ModuleRef` (4.x) | `ModuleReference` (6.x) |
| --- | --- |
| `getName()` | `descriptor().name()` |
| `getReference()` | the object itself |
| `getDescriptor()` | `descriptor()` |
| `getPackages()` | `descriptor().packages()` |
| `getRawVersion()` | `descriptor().rawVersion().orElse(null)` |
| `getLocation()` | `location().orElse(null)` |
| `getLocationStr()` | `location().map(URI::toString).orElse(null)` |
| `open()` | `open()` |

`ModuleRef#getPackages()` returned the package names **sorted**; `descriptor().packages()` returns
them in no particular order. Sort them yourself if the order matters.

Five `ModuleRef` members have no equivalent:

* `getLayer()`: you supplied the layer to `enableModuleLayers()`, or it is `ModuleLayer.boot()`.
  ClassGraph no longer holds it, because holding it kept that layer's classloaders alive.
* `getClassLoader()`: loading classes is now your job; see [Step 6](#classloading).
* `isSystemModule()`: in 6.x this is a scanning-time classification, not a property of a module, and
  is internal to ClassGraph. The 4.x method only tested the name, so to keep its result, test whether
  `descriptor().name()` starts with `java.`, `jdk.`, `javafx.` or `oracle.`. To find which modules
  ClassGraph treats as system modules, call `new ClassGraph().enableSystemModules().getModuleReferences()`,
  adding `enableModuleLayers(...)` if your modules are in a layer of your own; see
  [Other behavior changes](#other-behavior-changes) for the rule it uses.
* `compareTo(ModuleRef)`: `ModuleReference` is not `Comparable`, so sorting a list of them, or putting
  them in a `TreeSet`, no longer compiles. To sort by name as 4.x did, pass
  `Comparator.comparing((ModuleReference ref) -> ref.descriptor().name())`. (`ModuleRef#equals` also
  compared the module layers; `ModuleReference#equals` cannot, since a `ModuleReference` has no layer.)
* `getLocationFile()`: use `location()`, which gives you the `URI`.

### Module arguments are now strongly typed

| ClassGraph 4.x | ClassGraph 6.x |
| --- | --- |
| `ClassGraph#addModuleLayer(Object)` | `ClassGraph#enableModuleLayers(ModuleLayer...)`, with `#enableDetectedModuleLayers()` |
| `ClassGraph#overrideModuleLayers(Object...)` | `ClassGraph#enableModuleLayers(ModuleLayer...)`, alone |

The parameter type is now `ModuleLayer` rather than `Object`, so a layer that was passed as an
`Object` needs its declared type tightened. See
[the biggest change](#the-biggest-change-nothing-is-scanned-unless-it-is-enabled) for why the two
4.x methods have become one method that is called with or without `enableDetectedModuleLayers()`.

### `ModuleReaderProxy` has been removed

Open a module with `ModuleReference#open()`, which returns a `java.lang.module.ModuleReader`:

```java
// ClassGraph 4.x
try (ModuleReaderProxy moduleReader = moduleRef.open()) {
    List<String> paths = moduleReader.list();
    ByteBuffer content = moduleReader.read(path);
    // ... use content ...
    moduleReader.release(content);
}

// ClassGraph 6.x
try (ModuleReader moduleReader = moduleReference.open()) {
    List<String> paths;
    try (Stream<String> names = moduleReader.list()) {
        paths = names.toList();
    }
    ByteBuffer content = moduleReader.read(path).orElseThrow();
    // ... use content ...
    moduleReader.release(content);
}
```

Four differences to handle: `list()` returns a `Stream<String>`, not a `List<String>`, and the stream
must be closed, since for an exploded module it holds open directories
(`ModuleReaderProxy#list()` closed it for you); `open(String)`,
`read(String)` and `find(String)` return `Optional` values and throw `IOException` rather than
wrapping it in an unchecked exception; `close()` throws `IOException`, where `ModuleReaderProxy#close()`
swallowed it; and a `ModuleReader` whose `list()` breaks its contract by returning null makes the code
above throw `NullPointerException`, where `ModuleReaderProxy#list()` returned an empty list.

### `ModulePathInfo` has moved and its fields are now getters

`ModulePathInfo` has moved from `io.github.classgraph` to `io.github.classgraph.classpath`, so update
the import. It is still reachable from `ScanResult#getModulePathInfo()`, and now also from
`Classpath#getModulePathInfo()`.

Its six `public final Set<String>` fields are now private, behind getters that return an unmodifiable
`Set<String>`:

| ClassGraph 4.x | ClassGraph 6.x |
| --- | --- |
| `modulePathInfo.modulePath` | `modulePathInfo.getModulePath()` |
| `modulePathInfo.addModules` | `modulePathInfo.getAddModules()` |
| `modulePathInfo.patchModules` | `modulePathInfo.getPatchModules()` |
| `modulePathInfo.addExports` | `modulePathInfo.getAddExports()` |
| `modulePathInfo.addOpens` | `modulePathInfo.getAddOpens()` |
| `modulePathInfo.addReads` | `modulePathInfo.getAddReads()` |

The class is also now `final`, as are the other classes of the new API that are not designed for
extension, so a subclass of `ModulePathInfo` no longer compiles. Its public constructor is gone. In
4.x, `new ModulePathInfo()` returned an object whose six sets were empty, since only
`ClassGraph#getModulePathInfo()` and `ScanResult#getModulePathInfo()` read the command line into one.
If you used it to get the JVM's switches, write `ModulePathInfo.current()`, which returns the one
instance for the JVM, with the command line already read; it is the same instance that
`ClassGraph#getModulePathInfo()` returns. If you used it as an empty holder that you filled yourself,
there is no replacement, since the sets can no longer be changed: use your own `Set<String>` fields
instead. When `--module-path` is given more than once, only the last occurrence is now reported, as the
JVM uses only that one; 4.x merged all of them.

A `ModulePathInfo` now describes the switches the JVM was launched with, and nothing else. In 4.x,
the `addExports` and `addOpens` fields also gained the `Add-Exports` and `Add-Opens` entries found in
the manifests of the jarfiles that were scanned, in the form `<source-module>/<package>=ALL-UNNAMED`,
so the same object held more entries after a scan than before it. In 6.x, `ModulePathInfo` is an
immutable snapshot, and `ClassGraph#getModulePathInfo()` and `ScanResult#getModulePathInfo()` both
return it unchanged. Those two manifest attributes are read by the launcher when a jar is run with
`java -jar`, and have no effect on a jar that is merely on the classpath of some other program, so
listing them alongside the commandline switches said the JVM had been given access it had not been
given. If you need them, read them yourself from the `META-INF/MANIFEST.MF` resource, with `Resource#loadAsString()`.

## Step 6: Replace the removed features

### Classloading

**ClassGraph reads classfiles; it does not load them any more.**

Class loading was the source of many of the hardest-to-understand bugs in 4.x. Loading a class means
picking a classloader for it, and the right choice depends on details that cannot be reliably
predicted from outside the application: which loader delegates to which, which one has the class
visible to it, whether loading it will run static initializers with side effects, and what the
framework the code is running under expects. 4.x tried to anticipate the right answer in every
environment, and every environment it had not anticipated produced another bug. The application knows
which classloader it wants; ClassGraph does not, so it no longer guesses.

Everything that turned a scan result into a live `Class`, `Method`, `Field`, `Constructor`, enum
constant or annotation instance has been removed, along with the `ClassGraphClassLoader` that did the
loading:

| Removed in 6.x |
| --- |
| `ScanResult#loadClass(String, boolean)` and `#loadClass(String, Class<T>, boolean)` |
| `ClassInfo#loadClass()`, `#loadClass(boolean)`, `#loadClass(Class<T>)`, `#loadClass(Class<T>, boolean)` |
| `ClassInfo#getEnumConstantObjects()` |
| `ClassInfoList#loadClasses()`, `#loadClasses(boolean)`, `#loadClasses(Class<T>)`, `#loadClasses(Class<T>, boolean)` |
| `ArrayClassInfo#loadClass()`, `#loadClass(boolean)`, `#loadElementClass()`, `#loadElementClass(boolean)` |
| `ArrayTypeSignature#loadClass()`, `#loadClass(boolean)`, `#loadElementClass()`, `#loadElementClass(boolean)` |
| `ClassRefTypeSignature#loadClass()` and `#loadClass(boolean)` |
| `AnnotationClassRef#loadClass()` and `#loadClass(boolean)` |
| `AnnotationEnumValue#loadClassAndReturnEnumValue()` and `#loadClassAndReturnEnumValue(boolean)` |
| `AnnotationInfo#loadClassAndInstantiate()` |
| `FieldInfo#loadClassAndGetField()` |
| `MethodInfo#loadClassAndGetMethod()` and `#loadClassAndGetConstructor()` |
| `ClassGraph#initializeLoadedClasses()` |
| `ClassInfo#getClassLoader()` |
| The public class `ClassGraphClassLoader` |

Load classes yourself, with a classloader you hold:

```java
// ClassGraph 4.x
Class<?> cls = classInfo.loadClass();

// ClassGraph 6.x
Class<?> cls = Class.forName(classInfo.getName(), /* initialize = */ false, myClassLoader);
```

The natural classloader to hold is the one you scanned with:

```java
try (URLClassLoader classLoader = new URLClassLoader(urls);
        ScanResult scanResult = new ClassGraph().enableClassLoaders(classLoader)
                .enableClassInfo().scan()) {
    ClassInfo classInfo = scanResult.getClassInfo("com.xyz.Widget");
    Class<?> cls = Class.forName(classInfo.getName(), false, classLoader);
}
```

From the loaded `Class`, reflection gives you methods, fields, constructors, enum constants and
annotation instances directly, from the JDK, with the JDK's semantics.

**Before you write any of that, check whether you needed to load the class at all.** Most 4.x code
that called `loadClass()` did so only to reach information that the scan already has:

| If you loaded a class in order to... | Read it from the scan result instead |
| --- | --- |
| read an annotation's parameters | `AnnotationInfo#getParameterValues()` (includes defaults) |
| read an annotation's parameters as written | `AnnotationInfo#getDeclaredParameterValues()` |
| read an enum constant in an annotation | `AnnotationEnumValue#getClassName()` / `#getValueName()` |
| read a class reference in an annotation | `AnnotationClassRef#getName()` |
| list an enum's constants | `ClassInfo#getEnumConstants()` |
| read method or field signatures and modifiers | `MethodInfo` / `FieldInfo` |

`ClassInfo#getClassLoaderString()` replaces `ClassInfo#getClassLoader()`. It returns the `toString()`
of the classloader the classfile was found under: an identifier for logging and for working out where
a class came from, not a classloader you can load with. It is null if the class was not itself scanned,
or was found in a module loaded by the bootstrap classloader.

More generally: **no object a 6.x scan produces holds a classloader.** Not `ScanResult`, not
`ClassInfo`, not `Resource`. The classloaders and module layers you pass to `enableClassLoaders()`
and `enableModuleLayers()` are held by the `ClassGraph`
instance itself, so the same instance can still be scanned with more than once, but they are not
reachable from the `ScanResult`. If your code was relying on a `ScanResult` keeping a classloader
alive, hold your own reference to it.

### JSON serialization

`ScanResult` can no longer be serialized to JSON, or read back from it:

| Removed in 6.x |
| --- |
| `ScanResult#toJSON()` and `#toJSON(int indentWidth)` |
| `ScanResult#fromJSON(String json)` |
| `ScanResult#isObtainedFromDeserialization()` |

There is no replacement, and pointing a JSON library at a `ScanResult` (or at `ClassInfo`,
`MethodInfo`, `FieldInfo` and the rest) is not supported either. If you need scan results as JSON,
read the values you need out of the `ScanResult` and generate your own JSON from them. That also
gives you a format you control, rather than one that changed whenever ClassGraph's internal fields
changed. A serialized 4.x `ScanResult` could only ever be read back by the same version of ClassGraph
that wrote it.

If you were using this to cache a scan across JVM runs, the replacement is to define a small record of
just the facts you need, and serialize that.

The general-purpose serializer behind it is gone as well, with no replacement: the
`nonapi.io.github.classgraph.json` package, with `JSONSerializer#serializeObject(...)` and
`#serializeFromField(...)`, `JSONDeserializer#deserializeObject(...)` and `#deserializeToField(...)`,
and the `@Id` annotation. If you were using it to serialize your own objects, use a JSON library such as
Jackson or Gson.

### GraphViz .dot file generation

.dot file generation has moved out of the core artifact, and is no longer reached through
`ClassInfoList`. Add the `io.github.classgraph:classgraph-viz` dependency, and call the static methods
of `io.github.classgraph.viz.GraphVizDotFile`, which take the `ScanResult` the classes came from,
followed by the classes to graph:

```java
// ClassGraph 4.x
String dot = scanResult.getAllClasses().generateGraphVizDotFile();

// ClassGraph 6.x
String dot = GraphVizDotFile.generate(scanResult, scanResult.getAllClasses());
```

The eight overloads, the widest of which took two floats and six booleans, are replaced by
`GraphVizDotFileOptions`, whose no-argument constructor holds the defaults and whose methods each
set one option, with a method for each of an option's two settings (such as `showFields()` and
`hideFields()`), so a call can say which setting it wants:

```java
GraphVizDotFile.generate(scanResult, scanResult.getAllClasses(),
        new GraphVizDotFileOptions().setLayoutSize(12, 8).hideFields().hideMethods());
```

| ClassGraph 4.x (on `ClassInfoList`) | ClassGraph 6.x (on `GraphVizDotFile`) |
| --- | --- |
| `generateGraphVizDotFile()` | `generate(scanResult, classes)` |
| `generateGraphVizDotFile(float, float)` | `generate(scanResult, classes, options)` |
| `generateGraphVizDotFile(float, float, boolean × 5)` | `generate(scanResult, classes, options)` |
| `generateGraphVizDotFile(float, float, boolean × 6)` | `generate(scanResult, classes, options)` |
| `generateGraphVizDotFile(File)` | `write(scanResult, classes, path)` |
| `generateGraphVizDotFileFromInterClassDependencies()` | `generateFromInterClassDependencies(scanResult, classes)` |
| `generateGraphVizDotFileFromInterClassDependencies(float, float)` | `generateFromInterClassDependencies(scanResult, classes, options)` |
| `generateGraphVizDotFileFromInterClassDependencies(float, float, boolean)` | `generateFromInterClassDependencies(scanResult, classes, options)` |
| `generateGraphVizDotFileFromClassDependencies()` (deprecated) | `generateFromInterClassDependencies(scanResult, classes)` |

The options, with their defaults: `setLayoutSize(10.5f, 8.0f)`; `hideFields()`,
`hideFieldTypeDependencyEdges()`, `hideMethods()`, `hideMethodTypeDependencyEdges()`,
`hideAnnotations()` and `hideAnnotationDependencyEdges()` (everything is shown by default, subject to
the corresponding `ClassGraph#enable*Info()` call having been made before the scan);
`useFullyQualifiedNames()` (simple names by default); and `showUnlistedDependencies()` /
`hideUnlistedDependencies()` (by default the inter-class dependency graph also draws each class that
a listed class depends on but that is not in the list; an external class is a dependency only if
`enableExternalClasses()` was called before the scan).

The 4.x boolean argument of `generateGraphVizDotFileFromInterClassDependencies` maps to
`showUnlistedDependencies()` (true) and `hideUnlistedDependencies()` (false). The default changed:
with a filtered class list on a scan without `enableExternalClasses()`, 4.x drew only the listed
classes, while 6.x also draws the classes they depend on. Call `hideUnlistedDependencies()` to get the
4.x output. The option never filters out external classes; to leave them out, pass
`classes.filter(ci -> !ci.isExternalClass())` and call `hideUnlistedDependencies()`.

Four things to check when porting a call:

* **`showAnnotations = false` maps to `hideAnnotationDependencyEdges()`, not `hideAnnotations()`.** In
  4.x that flag hid only the annotation *edges*, and there was no way to leave annotations out of the
  class boxes. `hideAnnotations()` is the new option that does the latter. An annotation that applies
  only to types (`@Target(TYPE_USE)`, such as JSpecify `@NonNull`) is part of the type, and stays
  shown either way.
* **`write` takes a `java.nio.file.Path`**, not a `java.io.File`, and returns that `Path` rather than
  the list it was called on. It writes UTF-8; 4.x wrote the platform default charset, which mangled
  non-ASCII class and member names on any platform whose default was not UTF-8.
* **An empty list of classes now produces an empty graph**, where 4.x threw
  `IllegalStateException("List is empty")`. Scanning without `enableClassInfo()`, or calling
  `generateFromInterClassDependencies` without `enableInterClassDependencies()`, still throws
  `IllegalStateException`.
* **The rendering has changed slightly**: annotation edges no longer include the shortcut edges that
  4.x drew from a class to its annotations' meta-annotations and to its superclasses' `@Inherited`
  annotations (those annotations are still in the graph, still reachable along a path of edges);
  annotations within a class box are now sorted rather than in classfile order, and are shown with
  simple names unless `useFullyQualifiedNames()` is set, as types already were; and long annotation
  lists now wrap instead of making the node very wide. Field-type and method-type edges are now drawn
  from the types of the members only: the field type, and the return type, parameter types and type
  parameter bounds of a method, including type arguments and array element types. Annotations on
  members, classes named in annotation values, and thrown exceptions no longer give type edges. Each
  class gets at most one field-type edge and one method-type edge from each class, and is never joined
  to itself, so enums no longer have self-loops. Interfaces and annotations now get type edges as
  classes do. An annotation on a field, method or method parameter gives one hollow-dot edge per class
  (in 4.x, parameter annotations gave none). Class nodes no longer list members the compiler
  generated (synthetic and bridge fields and methods, such as lambda bodies, `$VALUES`, `this$0` and
  the bridge `compareTo(Object)`), nor synthetic method parameters such as an enum constructor's name
  and ordinal; these no longer give type edges or annotation edges either, and nor do the other
  members a node leaves out, such as `toString()` and `serialVersionUID`. Classes the compiler
  generated, such as the `$1` class that holds the table for a `switch` on an enum, are left out of
  both graphs, including as an unlisted dependency. A class node's name row now shows the class
  name relative to its package, so a nested class is labeled `Outer$Nested` rather than `Nested`, and
  shows the type parameters of a generic class after its name, as in `Generic<E extends Entity>`.
  Records are labeled `record`; a class that was referred to but not scanned is labeled with its kind
  only when the reference showed it (an implemented interface, an annotation), and otherwise shows no
  kind. Class nodes now show the type parameters of generic methods and constructors, show variadic
  parameters as `T...`, and no longer fail on a parameter with no type. A lone surrogate, U+FFFE or
  U+FFFF in a class or member name is written as the text `\uXXXX`. Annotations longer than 200
  characters are cut short and end with `...`. If you compare generated .dot files against stored
  expected output, regenerate that output.

`writeFromInterClassDependencies(scanResult, classes, path)` is new. In 4.x the dependency graph
could only be generated as a string.

### The callback interfaces

ClassGraph's single-method interfaces are gone. Nine are replaced by the JDK functional interfaces they
duplicated:

| Removed interface | Now takes |
| --- | --- |
| `ClassInfoList.ClassInfoFilter` | `Predicate<ClassInfo>` |
| `AnnotationInfoList.AnnotationInfoFilter` | `Predicate<AnnotationInfo>` |
| `FieldInfoList.FieldInfoFilter` | `Predicate<FieldInfo>` |
| `MethodInfoList.MethodInfoFilter` | `Predicate<MethodInfo>` |
| `PackageInfoList.PackageInfoFilter` | `Predicate<PackageInfo>` |
| `ModuleInfoList.ModuleInfoFilter` | `Predicate<ModuleInfo>` |
| `ResourceList.ResourceFilter` | `Predicate<Resource>` |
| `ClassGraph.ClasspathElementFilter` | `Predicate<String>` |
| `ClassGraph.ClasspathElementURLFilter` | `Predicate<URL>` |

**A lambda or method reference compiles unchanged**, since the shape of the argument is the same. What has
to change is code that *names* one of the types (an anonymous class, a field holding a filter, a class
that implements one), and the method name inside it: `accept(...)` in the first seven, and
`includeClasspathElement(...)` in `ClassGraph.ClasspathElementFilter` and
`ClassGraph.ClasspathElementURLFilter`, both become `Predicate#test(...)`.

In exchange you get the JDK's combinators: `filter(p.negate())`, `filter(p1.and(p2))`,
`filter(p1.or(p2))`.

`ClassGraph.ScanResultProcessor` and `ClassGraph.FailureHandler` are removed along with the
`scanAsync(...)` methods that took them; see [`scanAsync()`](#scanasync) below.

`ResourceList`'s `ByteArrayConsumer`, `InputStreamConsumer` and `ByteBufferConsumer` are **kept**,
because their methods throw `IOException` and no JDK functional interface does.

### `scanAsync()`

Both `scanAsync(...)` methods are removed, together with `ScanResultProcessor` and `FailureHandler`.
Use one of the `scan` methods instead. Each one blocks until the scan is finished, and in each one the
calling thread does part of the work:

| Method | Threads used |
| --- | --- |
| `scan()` | ClassGraph's own thread pool, with the default number of parallel tasks |
| `scan(int numParallelTasks)` | ClassGraph's own thread pool, with the given number of parallel tasks |
| `scan(ExecutorService executorService, int numParallelTasks)` | Your `ExecutorService`, with the given number of parallel tasks |

**Search for:** `scanAsync`, `ScanResultProcessor`, `FailureHandler`.

```java
// 4.x
try (ScanResult scanResult = classGraph.scanAsync(executorService, numParallelTasks).get()) { ... }
// 6.x
try (ScanResult scanResult = classGraph.scan(executorService, numParallelTasks)) { ... }
```

The code in a `ScanResultProcessor` moves into the `try` block, and the code in a `FailureHandler`
moves into a `catch (ClassGraphException e)` clause, whose cause is the exception thrown by the scan.
An `Error` such as `OutOfMemoryError` is not wrapped, but is thrown unchanged. **The code in the
`try` block must not store a reference to `scanResult`** anywhere (in a field, a collection, or
another task), because it is closed once the `try` block exits. Copy out what you need instead, for
example the names of the classes you found.

`scan` also runs the whole scan on the calling thread if that thread holds a class loading lock, which
is what makes a scan from a static initializer deadlock
([#933](https://github.com/classgraph/classgraph/issues/933)). `scanAsync` could not do this, because
the thread that held the lock was the one waiting on the `Future`.

**The environment is read on the thread that calls `scan`.** `enableClasspath()` and
`enableDetectedModuleLayers()`, and `enableSystemModules()` and `enableNonSystemModules()` when no
layers were named, find what to scan from that thread's context classloader and from the classes on
its call stack. `scanAsync` read them on the thread that called `scanAsync`. If the thread that calls
`scan()` is not in the classloading environment that should be scanned, as when a scan runs in a task
on a thread pool, call `enableClassLoaders(...)`, `enableClasspathEntries(...)` or
`enableModuleLayers(...)` before `scan()` to name what to scan.

### Narcissus is now automatic

In 4.x you added Narcissus to your project *and* selected it in code. In 6.x, adding the dependency is
the whole of it on the classpath: ClassGraph looks for Narcissus when it starts up and uses it if it is
present:

| Removed in 6.x | Use instead |
| --- | --- |
| `ClassGraph.CircumventEncapsulationMethod` (enum) | Nothing; just add the Narcissus dependency |
| `ClassGraph.CIRCUMVENT_ENCAPSULATION` (public static field) | Nothing |

**Search for:** `CIRCUMVENT_ENCAPSULATION`, and delete the assignment to it.

On the module path, also add `requires io.github.toolfactory.narcissus;` to your `module-info.java`
or launch the JVM with `--add-modules io.github.toolfactory.narcissus`, since an optional module is
not resolved just because its jar is there. Otherwise ClassGraph does not find Narcissus, and uses
standard reflection.

⚠️ If your 4.x project has Narcissus on its classpath but never set `CIRCUMVENT_ENCAPSULATION` to
`NARCISSUS` (for example because another library brings it in), 6.x uses it: its native library is
loaded, with the warning described below, and the scan can find more classpath entries. There is no
setting to turn this off; to keep the 4.x behavior, exclude the Narcissus dependency from your build.
If Narcissus is present but cannot be used, for example because its native library is not built for
the platform, ClassGraph prints one line to `System.err` saying so, and uses standard reflection.

One thing to be ready for: loading Narcissus's native library draws a warning unless the
JVM was launched with `--enable-native-access=ALL-UNNAMED` ([JEP 472](https://openjdk.org/jeps/472)),
or with `--enable-native-access=io.github.toolfactory.narcissus` when Narcissus is on the module path.
Add that flag to your launch command. The warning will not stay harmless: the JEP states that
restricted methods will be refused outright in a later release.

Adding Narcissus can change what a scan finds, which is the reason to add it: without it, ClassGraph
cannot read the JDK classloaders' private `ucp` field, and falls back to the
`java.class.path` system property, which does not cover classpath entries added by a Java agent, boot
classpath appends, the parents of a classloader passed to `enableClassLoaders()`, or entries a
search path holds only in internal bookkeeping.

### `enableMemoryMapping()`

Removed; delete the call. ClassGraph now decides for you: it memory-maps on Windows, and reads
through the file channel everywhere else. There is nothing to configure.

The decision came out of a benchmark across all three platforms, two JDKs, three workloads and both
warm and cold page caches. Its conclusions:

* **Windows: mapping is 16% to 38% faster**, on both JDKs and all three workloads, with the ranges not
  even overlapping. This is the largest single effect measured.
* **Linux: 0% to 10% faster warm, no different cold**, except that it is up to **37% slower** on a cold page cache when
  the classpath is mostly resources rather than classfiles, which is what a real Maven repository
  looks like. A page fault on a mapping fetches the kernel's whole fault-around window, so classfiles
  scattered among resources that ClassGraph never reads cost extra device traffic: measured device
  reads went from 31% of the corpus to 50% of it.
* **macOS: inside the noise**, in both directions.
* Mapping also **handles errors worse**: a jar truncated mid-scan gives a clean end-of-file through a
  positioned read, but a `java.lang.InternalError` from a signal handler through a mapping.
* Mapping **can lock a jar on Windows** while the `ScanResult` is open: a mapped jar cannot be
  overwritten on Windows Server 2022, Windows Server 2025 or Windows 11, and cannot be deleted on
  Windows Server 2022, although the other two delete it. A jar read through the file channel without
  mapping can be deleted on all three, and on Linux and macOS a jar can be deleted either way.
* `FileChannel` monitor contention is not what mapping is avoiding on Linux, since the gap is the
  same 4% at 1 thread and at 32.

A mapping is released before the close of the `ScanResult` that owns it returns, since a close that
left its mappings in place would leave the scanned jars locked. The file is mapped in a shared
`Arena`, and closing that arena unmaps it at the instant of the close; a thread still reading gets an `IllegalStateException`, which
ClassGraph reports as the `IOException` that any other read interrupted by a close throws. The
details, and the measurements behind them, are under
[releasing a mapping](https://github.com/classgraph/classgraph/wiki/Memory-Mapping-Benchmark#releasing-a-mapping).

Mapping everywhere would regress the cold, resource-heavy Linux case; mapping nowhere would give up
the Windows win; and leaving it as an opt-in asks a question no one can answer without repeating the
whole exercise on their own workload. The numbers, the method and the tools are on the
[Memory mapping benchmark](https://github.com/classgraph/classgraph/wiki/Memory-Mapping-Benchmark)
page.

### `acceptLibOrExtJars()` and `rejectLibOrExtJars()`

Removed; delete the calls. The JRE/JDK extension mechanism they searched was removed from the JDK in
JDK 9 (JEP 220), so on every JDK that ClassGraph 6.x supports there are no such jars to match.
Relatedly, `ClassGraph#enableSystemJarsAndModules()` did two unrelated things, and is now two
methods: `#enableSystemJars()` enables the scanning of the JRE's own `lib` and `ext` jars when they
are found on the classpath (which on a modular JDK is nowhere), and `#enableSystemModules()` enables
the system modules as a scan source. Call whichever one you actually meant, or both. Neither of them
turns on the reading of class information, which 4.x's `#enableSystemJarsAndModules()` did: call
`#enableClassInfo()` yourself, or the system jars and modules are scanned for resources only.

### `removeTemporaryFilesAfterScan()`

Removed, with no replacement; delete the call. A jarfile nested inside another jarfile that is
stored deflated, or that is too large to buffer in RAM, is extracted to a temporary file. In 4.x this
flag deleted those files before the `ScanResult` was returned, which left the `ScanResult` unable to
read resources or load classes from any nested jarfile that had been extracted (#916). In 6.x a
temporary file belongs to the jarfile that was extracted to it, and is deleted when that jarfile is
closed, which closing the `ScanResult` does, so nothing stays on disk for longer than the
`ScanResult` is open. (If deleting a file fails, as can happen on Windows while something still
has the file mapped, deleting it is tried again when the JVM exits.) Close the `ScanResult` when you are finished with it, as every example in this
guide does with a try-with-resources block. Nothing you were handed outlasts that close: a
`CloseableByteBuffer` from `resource.read()` that you have not closed is closed by the `ScanResult`,
so it cannot keep an extracted jarfile mapped and stop it being deleted.

### `ResourceList#forEach*ThrowingIOException`

Each of the three `forEach*` families had grown three method names and two consumer interfaces. Each
is now two methods, one that propagates `IOException` and one that ignores it:

| ClassGraph 4.x | ClassGraph 6.x |
| --- | --- |
| `forEachByteArrayThrowingIOException(ByteArrayConsumerThrowsIOException)` | `forEachByteArray(ByteArrayConsumer)` |
| `forEachByteArray(ByteArrayConsumer, boolean)` | `forEachByteArray` or `forEachByteArrayIgnoringIOException` |
| `forEachByteArray(ByteArrayConsumer)` | `forEachByteArray(ByteArrayConsumer)`, but see the warning below |
| `forEachByteArrayIgnoringIOException(ByteArrayConsumer)` | unchanged |

and likewise for `forEachInputStream` and `forEachByteBuffer`. The
`ByteArrayConsumerThrowsIOException`, `InputStreamConsumerThrowsIOException` and
`ByteBufferConsumerThrowsIOException` interfaces are deleted; `ByteArrayConsumer`,
`InputStreamConsumer` and `ByteBufferConsumer` now declare `throws IOException` on `accept`.

⚠️ **`forEachByteArray(consumer)` is a silent behavior change.** See
[Step 8](#foreach-now-throws-ioexception).

These six methods now return the `ResourceList`, rather than `void`, so they can be chained. Code that
ignores the return value is unaffected.

## Step 7: Fix the code that no longer compiles

By this point the renames are done, and the compiler will point at everything that is left. The
remaining errors will be one of these:

### Arrays are now unmodifiable lists

| ClassGraph 4.x | ClassGraph 6.x |
| --- | --- |
| `MethodInfo#getParameterInfo()` → `MethodParameterInfo[]` | → `List<MethodParameterInfo>` |
| `MethodInfo#getThrownExceptionNames()` → `String[]` | → `List<String>` |

Replace `array.length` with `list.size()`, `array[i]` with `list.get(i)`, and `for (X x : array)` needs
no change. `MethodInfo#getThrownExceptions()` already returned a `ClassInfoList` and is unchanged, and
`Resource#load()` still returns `byte[]` (it is file content, not a collection, and each call already
returns a fresh array).

### `Resource#read()` returns a `CloseableByteBuffer`, and `readCloseable()` is gone

There was one way to read a resource as a buffer and get it back closeable, and another way to read
it and have to remember to close the `Resource` yourself. There is now one way:

```java
// ClassGraph 4.x
ByteBuffer byteBuffer = resource.read();
try {
    // ... use byteBuffer ...
} finally {
    resource.close();
}

// ClassGraph 4.x, the other way
try (CloseableByteBuffer buf = resource.readCloseable()) {
    ByteBuffer byteBuffer = buf.getByteBuffer();
    // ... use byteBuffer ...
}

// ClassGraph 6.x
try (CloseableByteBuffer buf = resource.read()) {
    ByteBuffer byteBuffer = buf.getByteBuffer();
    // ... use byteBuffer ...
}
```

`CloseableByteBuffer` has also moved from `io.github.classgraph` to `io.github.classgraph.vfs`, since
it is part of the virtual filesystem. Update the import. (A module that requires
`io.github.classgraph` can already read `io.github.classgraph.vfs`, so `module-info.java` needs no
change.)

Delete the `readCloseable` in a `readCloseable()` call and it compiles unchanged. A `read()` call
needs `.getByteBuffer()` adding to reach the buffer, and its result belongs in a try-with-resources.
Closing the returned buffer closes the `Resource` it came from, so a separate `resource.close()` is
no longer needed, though it is still harmless. `ResourceList#forEachByteBuffer()` is unaffected:
it still hands the consumer a plain `ByteBuffer`, and still closes it afterward.

### `CloseableByteBuffer#close()` no longer declares `IOException`

Nothing in it can throw one. Drop the `catch (IOException)` around a `CloseableByteBuffer` used in a
try-with-resources: if there is nothing else in the block that can throw `IOException`, the `catch`
has to go, since catching a checked exception that cannot be thrown does not compile.

### `Closeable` is now `AutoCloseable`

`ScanResult`, `Resource` and `CloseableByteBuffer` implement `java.lang.AutoCloseable` rather than
`java.io.Closeable`. None of their `close()` methods throws `IOException`, which is the only thing
`Closeable` adds. try-with-resources is unaffected, and so is any call to `close()`. Only code that
names the interface breaks: assigning one of these to a `Closeable` variable, or passing it to a
method that takes a `Closeable`. Use `AutoCloseable` instead.

### `ClassGraphException` no longer extends `IllegalArgumentException`

It extends `RuntimeException` directly, since a failed scan is not a bad argument, and catching
`IllegalArgumentException` around `scan()` also caught unrelated argument errors. Nothing fails to
compile, since both are unchecked, but a `catch (IllegalArgumentException e)` around `scan()` no
longer catches it. Catch `ClassGraphException` by name.

### Reduced visibility

Several members were `public` or `protected` even though their types are internal, so nothing outside
ClassGraph could usefully call or override them. They are now package-private. If your code touches
any of these, it was reaching into ClassGraph's internals and needs a different approach:

* `ScanResult#reflectionUtils`
* the `public Resource(ClasspathElement, long)` constructor
* the `protected findReferencedClassInfo(Map, Set, LogNode)` methods of `ClassInfo`, `MethodInfo`,
  `MethodInfoList`, `FieldInfo`, `FieldInfoList`, `AnnotationInfo`, `AnnotationInfoList`,
  `AnnotationParameterValue`, `AnnotationParameterValueList`, `TypeSignature`, `ClassTypeSignature`
  and `MethodTypeSignature`
* the `protected addTypeAnnotation` methods of `HierarchicalTypeSignature`, `TypeSignature` and their
  subclasses (removed from `ClassTypeSignature` and `MethodTypeSignature`, where they only threw
  `IllegalArgumentException`)
* `TypeArgument#findReferencedClassNames(Set)`
* the `protected findReferencedClassNames(Set)` methods of `TypeSignature`, `ArrayTypeSignature`,
  `BaseTypeSignature`, `ClassRefTypeSignature`, `ClassTypeSignature`, `MethodTypeSignature`,
  `TypeParameter` and `TypeVariableSignature`. (Their `protected toStringInternal(...)` methods are
  still `protected`, but their middle parameter is now a `List<AnnotationInfo>` rather than an
  `AnnotationInfoList`.) Only a subclass could call these, and none of these classes could be
  subclassed outside ClassGraph: five were already `final` in 4.x, and for `TypeSignature`,
  `ArrayTypeSignature` and `BaseTypeSignature` see the bullets on constructors and on `final` classes
  below
* the `protected` fields of `ClassInfo` (`name`, `typeSignatureStr`, `isExternalClass`,
  `isScannedClass`, `classfileResource`), `ClassMemberInfo` (`declaringClassName`, `name`,
  `modifiers`, `typeDescriptorStr`, `typeSignatureStr`, `annotationInfo`), `Resource`
  (`inputStream`, `byteBuffer`, `length`) and `HierarchicalTypeSignature` (`typeAnnotationInfo`).
  Every one of these already had a public getter, so use that
* the `protected` constructors of `ClassInfo`, `TypeSignature`, `ReferenceTypeSignature`,
  `ClassRefOrTypeVariableSignature` and `TypeParameter`, the `public` constructors of `ClassMemberInfo`
  and `HierarchicalTypeSignature`, and `MethodParameterInfo#setScanResult`. These objects only ever
  come from a scan. A subclass of `HierarchicalTypeSignature`, `TypeSignature`, `ReferenceTypeSignature`
  or `ClassRefOrTypeVariableSignature` could not compile outside ClassGraph even in 4.x, since it had
  to implement their abstract `addTypeAnnotation` method, which takes a package-private type, and
  `TypeParameter` was already `final`; for `ClassInfo` and `ClassMemberInfo`, see the `sealed` bullet
  below
* `AnnotationClassRef`, `AnnotationEnumValue`, `AnnotationInfo`, `AnnotationParameterValue`,
  `ArrayClassInfo`, `ArrayTypeSignature`, `BaseTypeSignature`, `ClassGraphException`, `FieldInfo`,
  `MethodInfo`, `MethodParameterInfo`, `ModuleInfo`, `PackageInfo` and `Resource` are now `final`.
  None of them could be subclassed outside ClassGraph in 4.x either, because each had only
  package-private constructors, or (for `Resource`) a package-private abstract method
* `ClassGraph`, `ClassInfoList`, `MethodInfoList`, `FieldInfoList`, `AnnotationInfoList`,
  `AnnotationParameterValueList`, `ResourceList`, and the readers `RandomAccessArrayReader`,
  `RandomAccessByteBufferReader` and `RandomAccessFileChannelReader` are now `final`. These had public
  constructors in 4.x, so a subclass of one of them compiled then, and no longer does. To add behavior,
  wrap an instance, or write a static helper method that takes one. `ModuleInfoList` and
  `PackageInfoList` are now `final` too, and `InfoList` and `MappableInfoList` are now `sealed`, but
  none of these four had a public constructor in 4.x, so no subclass of them could have existed
* `ClassInfo` and `ClassMemberInfo` are now `sealed`: `ClassInfo` permits only `ArrayClassInfo`, and
  `ClassMemberInfo` only `FieldInfo` and `MethodInfo`. In 4.x `ClassInfo` had a `protected`
  constructor and `ClassMemberInfo` a `public` one, so a subclass of either compiled then, and no
  longer does; but only a scan ever creates these objects, so such a subclass was never returned by
  the API

### Nullability is now declared

The API is annotated [`@NullMarked`](https://jspecify.dev/): **every type in a signature is non-null
unless it is explicitly annotated `@Nullable`.** Nothing changes at runtime (this documents behavior
that was already the case), but if you use a null-analysis tool that understands JSpecify (IntelliJ
IDEA, Eclipse JDT, NullAway, Kotlin), it will now flag calls that dereference a nullable ClassGraph
result without checking it, and calls that pass null where ClassGraph does not accept null. **Those
are pre-existing latent bugs in your code, not new restrictions.** Fix them rather than suppressing
them.

Kotlin callers see ClassGraph types as proper platform-free types: a `@Nullable` return is `T?`, and
everything else is `T` rather than `T!`. Kotlin code that was written against `T!` may now fail to
compile where it was implicitly treating a `@Nullable` return as non-null; that is the same latent
bug, made visible.

You do not need to add a JSpecify dependency: ClassGraph declares it in `provided` scope, so it is not
a transitive dependency of your project, and the JVM ignores annotations whose type is absent. Add
`org.jspecify:jspecify` to your own build only if you want your tools to read the annotations.

## Step 8: Review the changes that compile but behave differently

**This is the step the compiler cannot do for you.** Each item below names what to search for.

### All configuration is explicit

**No configuration method in 6.x calls another configuration method.** In 4.x many of them did, so a
scan often got information it had not asked for, and the cost of collecting it was invisible. In 6.x
every option changes exactly the one thing it names, which means every option you rely on has to be
called for by name.

Two 4.x methods existed only to call other methods, and are gone:

| ClassGraph 4.x | ClassGraph 6.x |
| --- | --- |
| `enableAllInfo()` | `.enableClassInfo().enableFieldInfo().enableMethodInfo().enableAnnotationInfo().enableStaticFinalFieldConstantInitializerValues().ignoreClassVisibility().ignoreFieldVisibility().ignoreMethodVisibility()` -- or, far better, just the ones your queries actually use |
| `enableModules()` (on `ClassGraph` and on `ClasspathFinder`) | `.enableSystemModules().enableNonSystemModules()` -- or just the kind you want |

Everything else that used to be called for you now has to be written out. Each row of the following
table lists what a 4.x call quietly turned on, and what to add alongside it in 6.x:

| Method | What it also called in 4.x |
| --- | --- |
| `enableFieldInfo()`, `enableMethodInfo()`, `enableAnnotationInfo()`, `enableExternalClasses()`, `ignoreClassVisibility()` | `enableClassInfo()` |
| `ignoreFieldVisibility()`, `enableStaticFinalFieldConstantInitializerValues()` | `enableClassInfo()`, `enableFieldInfo()` |
| `ignoreMethodVisibility()` | `enableClassInfo()`, `enableMethodInfo()` |
| `enableInterClassDependencies()` | `enableClassInfo()`, `enableFieldInfo()`, `enableMethodInfo()`, `enableAnnotationInfo()`, `ignoreClassVisibility()`, `ignoreFieldVisibility()`, `ignoreMethodVisibility()` |
| `disableRuntimeInvisibleAnnotations()` | `enableClassInfo()` -- and it needs `enableAnnotationInfo()`, since it only narrows *which* annotations are read |
| `enableSystemJarsAndModules()` | `enableClassInfo()`, alongside the `enableSystemJars()` / `enableSystemModules()` it has become |
| `acceptPackages(...)`, `acceptPackagesNonRecursive(...)`, `rejectPackages(...)`, `acceptClasses(...)`, `rejectClasses(...)` | `enableClassInfo()` |
| `enableRealtimeLogging()` | `verbose()` |

`enableInterClassDependencies()` is the row most likely to change what a scan returns. In 4.x it
turned on the reading of fields, methods and annotations, so the dependency graph included the types
those members name. In 6.x it reads the constant pool of each class and nothing else unless you ask:
add `enableFieldInfo()`, `enableMethodInfo()` and `enableAnnotationInfo()` to get the 4.x graph back.

An option that is only ever read by another option is refused rather than silently ignored: calling it
without the option that reads it makes `scan()` throw `IllegalArgumentException`, naming both methods.
`getClasspath()`, `getClasspathFiles()`, `getClasspathURIs()`, `getClasspathURLs()` and
`getModuleReferences()` make the same check, and throw the same exception.

```java
new ClassGraph().enableClasspath().ignoreMethodVisibility().scan();
// java.lang.IllegalArgumentException: ClassGraph#ignoreMethodVisibility() has no effect
//     unless ClassGraph#enableMethodInfo() is also called
```

The options this applies to are `enableFieldInfo()`, `enableMethodInfo()`, `enableAnnotationInfo()`,
`ignoreClassVisibility()`, `enableInterClassDependencies()` and `enableExternalClasses()` (which need
`enableClassInfo()`); `ignoreFieldVisibility()` and
`enableStaticFinalFieldConstantInitializerValues()` (which need `enableFieldInfo()`);
`ignoreMethodVisibility()` (which needs `enableMethodInfo()`);
`disableRuntimeInvisibleAnnotations()` (which needs `enableAnnotationInfo()`);
`enableRealtimeLogging()` (which needs `verbose()`); and `enableModuleLayers(...)`,
`enableDetectedModuleLayers()` and `ignoreParentModuleLayers()` (which need `enableSystemModules()` or
`enableNonSystemModules()`); and `ignoreParentClassLoaders()` and `registerClassLoaderHandler(...)`
(which need `enableClasspath()` or `enableClassLoaders(...)`). `ClasspathFinder#find()` enforces the
module layer and classloader rules the same way, and refuses `filterClasspathEntries(...)` unless
`enableClasspath()`, `enableClassLoaders(...)` or `enableClasspathEntries(...)` is also called.

The `accept`/`reject` methods are deliberately not covered by that check: they only narrow a scan, so
a filter for something that was never enabled is not an error -- it matches nothing, exactly as
`acceptPaths()` always has.

The 4.x deprecated aliases are gone rather than changed: `whitelist*`/`blacklist*` called
`accept*`/`reject*`, and `enableRealtimeLogging()` called `verbose()` -- see
[Step 3](#step-3-rename-the-deprecated-methods).

`enableRealtimeLogging()` also changed scope. In 4.x it set a flag for the whole JVM, so every later
scan by any `ClassGraph` instance wrote its log in realtime, even when that instance had not asked
for it. In 6.x it applies only to the scans of the instance it is called on. `ClasspathFinder` has
an `enableRealtimeLogging()` of its own, which also needs `verbose()`.

### `getSuperclass()` now returns `Object` rather than null

4.x hid `java.lang.Object` from the class graph. 6.x does not, which changes four things:

* `ClassInfo#getSuperclass()` now returns `Object` for a standard class that extends no other class,
  instead of null. As with `Class#getSuperclass()`, null is now returned only for `Object` itself and
  for interfaces -- and for a superclass that is an external class, when `enableExternalClasses()` was
  not called (see [the section on external classes](#no-query-returns-an-external-class-unless-external-classes-are-enabled)).
* `ClassInfo#getAllSuperclasses()` and `ScanResult#getAllSuperclasses(...)` now end with `Object`, if
  `Object` was scanned or `enableExternalClasses()` was called. In 4.x `Object` was always excluded.
* If `java.lang.Object` is accepted, it is now scanned like any other class, so it appears in
  `getAllClasses()` and its members can be read. It also appears in `getAllClasses()` and
  `getAllStandardClasses()` whenever `enableExternalClasses()` is called.
* `getAllSubclasses("java.lang.Object")` still returns every standard class in the scan result, as
  before.

**Search for:** `getSuperclass`, and any loop that walks up a superclass chain. A loop that runs until
`getSuperclass()` returns null now takes one more step, and a null check that read as "this class
extends nothing" now needs to compare the name against `"java.lang.Object"`:

```java
// ClassGraph 4.x
for (ClassInfo ci = classInfo; ci != null; ci = ci.getSuperclass()) { ... }

// ClassGraph 6.x, if you do not want to visit Object
for (ClassInfo ci = classInfo; ci != null && !ci.getName().equals("java.lang.Object");
        ci = ci.getSuperclass()) { ... }
```

Neither the .dot file nor `getClassDependencies()` includes `Object`. `ClassInfo#toString()` and the
type signature classes still leave out an `extends java.lang.Object` clause, and now leave out the
other supertypes that the compiler adds and that cannot be written in Java source. See
[`toString()` output has changed](#tostring-output-has-changed) below.

### Type annotation getters return an empty list rather than null, and need `enableAnnotationInfo()`

`HierarchicalTypeSignature#getTypeAnnotationInfo()` (and so `getTypeAnnotationInfo()` on every type
signature class), `MethodTypeSignature#getReceiverTypeAnnotationInfo()` and
`ClassRefTypeSignature#getSuffixTypeAnnotationInfo()` returned null in 4.x when there were no type
annotations. They now return an empty list. `getSuffixTypeAnnotationInfo()` returns one list per
suffix, with an empty list for a suffix that has no type annotations, and an empty list if there are
no suffixes.

Type annotations are read only when `enableAnnotationInfo()` is called. Without it, 4.x returned null
from these getters, which could not be told apart from a type with no type annotations. All three
now throw `IllegalStateException` ("Please call ClassGraph#enableAnnotationInfo() before #scan()"),
as every other annotation getter does.

The lists these getters return are now sorted by name, since a classfile does not specify the order
of type annotations; annotations with the same name keep the order they were read in. 4.x returned
them in the order they were read. The container of a repeatable annotation applied more than once to
a type, as in `List<@T("b") @T("a") String>`, is now unpacked as it is in the declaration annotation
lists: the container stays in the list and the repeats are added, so `getRepeatable("T")` returns
both, where in 4.x it returned an empty list. `toString()`, `equals()` and `hashCode()` of a type
signature are unchanged by this.

**Search for:** `getTypeAnnotationInfo() == null`, `getTypeAnnotationInfo() != null` and the same
checks on the other two getters. A null check is now always false (or always true), so a branch for
"no type annotations" has to test `isEmpty()` instead. If you call these getters, make sure
`enableAnnotationInfo()` is called before `scan()`.

### There is now one glob syntax, used everywhere

4.x had three different glob dialects, and which one you got depended on which method you called.
There is now one, shared by every accept/reject criterion and by
`ScanResult#getResourcesMatchingWildcard()`:

| Wildcard | Matches |
| --- | --- |
| `*` | zero or more characters **within one** package or path segment |
| `**` | zero or more whole segments; must form a complete segment on its own |
| `?` | exactly one character, other than the separator |

Every other character is matched literally, including regex metacharacters.

**Package and path globs barely change.** `acceptPackages`, `rejectPackages`, `acceptPaths` and
`rejectPaths` use the same rules in 4.x, except that 4.x matched `?` literally, and 6.x matches it
as one character. So their arguments port unchanged unless they contain `?`.

**What does change** is every other glob. **Search for:** each string literal passed to
`acceptClasses`, `rejectClasses`, `acceptModules`, `rejectModules`, `acceptJars`, `rejectJars`,
`acceptClasspathElementsContainingResourcePath`,
`rejectClasspathElementsContainingResourcePath` and `getResourcesMatchingWildcard`. A glob with no
wildcard in it, or with a `*` that was only ever meant to match within one segment, needs no change.
Otherwise:

| What you wrote in 4.x | What to write in 6.x | Why |
| --- | --- | --- |
| `acceptClasses("*.*Suffix")` | `acceptClasses("**.*Suffix")` | `*` no longer crosses `.` |
| `acceptModules("java.*")` | `acceptModules("java.**")` | same: `"java.*"` now matches `java.base` but not `java.xml.crypto` |
| `acceptClasspathElementsContainingResourcePath("META-INF/*")` | `...("META-INF/**")` | same, for `/` |
| `getResourcesMatchingWildcard("**.txt")` | `getResourcesMatchingWildcard("**/*.txt")` | `**` must be a whole segment; the old form now throws `IllegalArgumentException` |
| `getResourcesMatchingWildcard("[abc].txt")` | `getResourcesMatchingPattern(Pattern)` | regex syntax is no longer passed through to the regex engine |
| a jar or resource glob containing `?` | `getResourcesMatchingPattern(Pattern)`, or escape it | `?` was matched literally by the class/jar/module globs, and now matches one character |

Two 4.x behaviors change in the direction of matching *more*, so a glob that used to match nothing may
now start matching. Both are bug fixes:

* A class, jar or module glob containing a regex metacharacter other than `.` had that character
  copied into the pattern unescaped, so it was interpreted as regex syntax. The `$` in the binary
  name of a nested class acted as an end-of-input anchor, and `acceptClasses("com.Outer$Inner*")`
  matched nothing.
* `getResourcesMatchingWildcard("**/*.txt")` required at least one directory level, because `**` did
  not absorb the separator after it. It now also matches a `.txt` resource at the classpath root.

### `forEach*` now throws `IOException`

**Search for:** `forEachByteArray`, `forEachInputStream`, `forEachByteBuffer`.

4.x code that calls `forEachByteArray(consumer)` **from a method that already declares
`throws IOException` still compiles**, but where it used to see an `IllegalArgumentException` wrapping
the cause, it now sees the `IOException` itself. Code that catches `IllegalArgumentException` around a
`forEach*` call must catch `IOException` instead. Everywhere else, the compiler will point at the
call, because `IOException` is checked.

Two smaller changes to the same methods:

* When a `forEach*` method reaches a resource that is already open, it throws
  `IllegalStateException` ("Resource is already open -- cannot open it again without first calling
  close()"), as in 4.x, but it now leaves that resource
  open. 4.x closed it on the way out, so the code that had opened it found its stream or buffer
  closed.
* An `IOException` thrown by the consumer (which the consumer interfaces now allow, see
  [Step 6](#resourcelistforeachthrowingioexception)) is propagated by `forEach*()`,
  while `forEach*IgnoringIOException()` skips that resource and carries on with the next one, in the
  same way as for an `IOException` thrown while loading the resource.

### No query returns an external class unless external classes are enabled

An *external class* is one that was reached during a scan without being accepted itself, typically
the superclass or an interface of an accepted class. 4.x decided whether to report external classes
based on whether the class the query started from was itself external, so the same query could include
or exclude them depending on where in the hierarchy it was asked. The rule in 6.x is the same rule
that governs everything else in 6.x: **nothing is reported unless you asked for it.** An external
class is left out of the result of *every* query, whether it looks upwards or downwards, unless you
call `ClassGraph#enableExternalClasses()`.

That covers the upward queries (`getSuperclass()`, `getAllSuperclasses()`,
`getAllSuperinterfaces()`, `getDirectSuperinterfaces()`, `getAllAnnotations()`,
`getDirectAnnotations()`, `getFieldAnnotations()`, `getMethodAnnotations()`, `getEnclosingClasses()` and
`getNestedClasses()`) and the downward queries (`getAllSubclasses()`, `getDirectSubclasses()`,
`getAllClassesImplementing()`, `getDirectClassesImplementing()`, `getAllSubinterfaces()`,
`getDirectSubinterfaces()`, `getClassesWithAnnotation()`, `getClassesWithMethodAnnotation()`,
`getClassesWithFieldAnnotation()` and the rest of that family).

In practice this means `getAllSuperclasses()` no longer ends with `java.lang.Object` unless
`java.lang.Object` was itself accepted or external classes were enabled, and `getSuperclass()`
returns null rather than an external superclass.

The methods that answer a question about the class hierarchy *as the JVM sees it*, rather than
returning a list of classes, are unaffected, and still take the external classes into account:
`extendsSuperclass()`, `implementsInterface()`, `hasAnnotation()`, `isNestedClass()` and
`hasNestedClasses()`. So is the machinery that resolves type signatures, method override order and
`@Inherited` annotations: `getTypeSignatureOrTypeDescriptor()` still renders the full `extends` and
`implements` clauses, and `getMethodInfo()` still reports the methods inherited from an external
superclass.

The `toString()` methods are not affected either. They render a declaration as it would be written in
Java source, so they name every supertype and every annotation the classfile declares, whether or not
the class it names is external. Filtering them would leave a class that extends `java.util.ArrayList`
rendered as `class com.xyz.MyList`, reading as though it extended `Object`. Use `getSuperclass()`,
`getDirectSuperinterfaces()` and `getDirectAnnotations()` when you want the filtered view.

Scanning is still extended upwards from an accepted class in every case, so that the part of the
class graph above an accepted class is complete; what changed is only whether those classes are
reported. Classes reachable only *through* an external class are therefore still found: if an
accepted class extends an external class that implements `I`, the accepted class is still returned by
`getAllClassesImplementing(I)`. (4.x could drop these, because it filtered partway through the
traversal rather than at the end.) In the same way, `ClassInfo#getClassesWithFieldAnnotation()`,
`#getClassesWithMethodAnnotation()` and `#getClassesWithMethodParameterAnnotation()` (and the
`ScanResult` methods built on them) return an accepted class that inherits a non-private annotated
field or method from an external or rejected superclass. The external superclass itself is returned
only with `enableExternalClasses()`. For an annotated non-private member of an interface, such as a
default method or a field, these methods now also return the classes that implement the interface,
their subclasses, and the interface's subinterfaces, since all of them inherit the member; 4.x
returned only the interface. A static method of an interface is not inherited, so it adds no other
class.

When a class that scanning is extended to has more than one classfile, 6.x reads the copy the JVM
would load: the copy in the module that contains the class's package, if there is one, and otherwise
the first copy in classpath order. 4.x read the copy in the same classpath element as the class that
referred to it, when there was one, so the superinterfaces and annotations reported for a shadowed
class could differ from those of the class that is loaded, and could change from one run to the next.

This lookup order describes one class namespace. ClassGraph keys its graph by fully qualified class
name, not by the JVM's `(defining classloader, name)` identity. If independent classloaders or sibling
module layers define different classes with the same name, scan those namespaces separately. A
combined scan retains one first-wins graph node per name, not one node per classloader or module
layer.

Relatedly, **external classes are no longer listed as members of their package or module.**
`PackageInfo#getClassInfo()`, `PackageInfo#getClassInfoRecursive()` and `ModuleInfo#getClassInfo()`
now list only the classes that `getAllClasses()` returns; a package or module containing nothing but
external classes no longer appears in `ScanResult#getPackageInfo()` or `#getModuleInfo()`; and
`ClassInfo#getPackageInfo()` and `#getModuleInfo()` return null for an external class. Again,
`enableExternalClasses()` restores the 4.x listing.

### Inherited members from JDK supertypes are now reported

In 4.x, the class hierarchy above an accepted class stopped as soon as it reached a JDK class, because
system modules are not scanned unless asked for. A class extending `java.util.TimerTask` did not
report `Runnable` among its interfaces, and its superclass chain ended at `TimerTask`. In 6.x the
classfile is read from its module even though that module is not being scanned.

**What this changes for you:** with `enableMethodInfo()`, `enableFieldInfo()` or
`enableAnnotationInfo()`, the queries that include inherited members (`getMethodInfo()`,
`getFieldInfo()`, `getAllAnnotationInfo()` and their variants) now report the members a class inherits
from JDK supertypes. An annotation type, for example, now reports `annotationType()`, `equals()`,
`hashCode()` and `toString()`, inherited from `java.lang.annotation.Annotation`. **The
`getDeclared...` queries are unaffected**, so if you want only what the class itself declares, use
those.

No JDK class, package or module is added to the scan result by this: the classes read this way are
external classes, so they do not appear in `getAllClasses()` unless `enableExternalClasses()` is
called. `java.lang.Object` is still never read, so its methods and fields are never reported.

Only **reject** criteria stop a classfile being read this way: a module excluded with
`rejectModules()` is never read from, but a module that was only left out of the accepted modules can still have
individual classfiles read out of it. This is the rule that already applied to classes.

This happens even when no module source was enabled at all. A scan that only calls
`enableClasspath()`, `enableClassLoaders(...)` or `enableClasspathEntries(...)` still reads the
classfiles of the boot layer's modules when it needs them to complete the class graph above an
accepted class. Nothing from those modules is scanned, and nothing from them enters the results
unless `enableExternalClasses()` is called; only `rejectModules()` stops the classfile being read.

### Collections returned by the API are now unmodifiable

**Every `List` and `Map` handed back by the public API is unmodifiable.** In 4.x some were and some
were not, with no way to tell from the signature, and several of the modifiable ones were
ClassGraph's own internal lists, so writing to a returned list silently corrupted the scan result.

`add`, `remove`, `set`, `clear`, `sort`, `removeIf`, `replaceAll`, `put` and the rest now throw
`UnsupportedOperationException`, as do the iterators, list iterators, sublists and reversed lists
obtained from them.
This includes derived lists (`filter()`, `union()`, `intersect()`, `exclude()`, `directOnly()`), the
plain `List` returns such as `InfoList#getNames()` and `ResourceList#getPaths()`, the lists nested
inside returned maps such as `MethodInfoList#asMap()` and `ResourceList#asMap()`, and the entries
returned by `ResourceList#findDuplicatePaths()`, whose `setValue()` also throws.

`ClassInfoList#filter()`, and the methods built on it such as `getStandardClasses()`, now keep a
repeated entry. `MethodInfo#getThrownExceptions()` repeats a class when the `throws` clause names
two type variables with the same erasure, as in `<T extends Exception, U extends Exception> void m()
throws T, U`. 4.x's `filter()` dropped the repeat, so even `filter(ci -> true)` could return a
shorter list.

**Search for:** any call to a mutating method on a value that came from ClassGraph, and any
`Collections.sort(...)` over one. Copy first: `new ArrayList<>(list)`, `new HashMap<>(map)`.

The mutating methods of the result lists (`ClassInfoList`, `ResourceList` and the rest) are marked
`@Deprecated`, so `javac -Xlint:deprecation`, IDEs and the Kotlin compiler flag a call to one made
through a result-list type. A call made through a variable of type `List` is not flagged, because
`List`'s own methods are not deprecated. Kotlin still treats the result lists as `MutableList`, so
it does not reject these calls outright
([#948](https://github.com/classgraph/classgraph/issues/948)).

The public no-argument and size-hint constructors of the result lists are gone. Each list's public
`Collection` constructor is the only one left, and it copies the supplied collection into an
unmodifiable snapshot, so neither the list nor the collection can be used to change the other
afterward. Assemble elements in an `ArrayList` and pass the completed collection to the result-list
constructor if you need one of these concrete types.

Each list's `Collection` constructor now also sorts its copy: `FieldInfoList` by declaring class,
then name; `MethodInfoList` by declaring class, then name, then type descriptor;
`AnnotationParameterValueList` by name, then value; `AnnotationInfoList` by name, with annotations of
the same name keeping their order; `ClassInfoList` by name, as before. In 4.x the first three kept the
order of the collection you passed in, and `new AnnotationInfoList(otherList)` kept the order of the
other list. Some lists a scan returns are in a different order, so copying one can reorder it:
`ClassInfo#getFieldInfo()` and `#getMethodInfo()` list a class's own members before inherited ones,
`getEnumConstants()` is in declaration order, and an annotation list is sorted by name and then by how
directly each annotation is related. If your code depends on its own order, keep your own `List`
instead of wrapping it in an `InfoList`.

A mutation that would not have changed the list (`clear()` on an empty one,
`addAll(List.of())`, `retainAll()` with a collection that already holds everything) threw in some 4.x
cases and silently did nothing in others. All of them now throw.

Arrays cannot be made unmodifiable, so `AnnotationParameterValue#getValue()` now returns a new copy of
an array-valued parameter on every call, as `java.lang.annotation.Annotation` does. In 4.x a primitive
array or a `String[]` array was the array held by the scan result, so writing to it changed the
parameter value for every later caller.

The result lists are also no longer `ArrayList` subclasses. In 4.x `ClassInfoList`, `ResourceList` and
the rest extended `ArrayList`, so they inherited its storage along with `Serializable`, `Cloneable`,
`ensureCapacity()` and `trimToSize()`. They are now unmodifiable `List` implementations in their own
right, so a cast to `ArrayList` throws `ClassCastException`, serializing one throws
`NotSerializableException`, and those four inherited members are gone. `List` and `RandomAccess` are
still implemented, so anything written against the `List` interface is unaffected. Copy the list
(`new ArrayList<>(list)`) if you need an `ArrayList`.

Empty collections are now `List.of()` / `Set.of()` rather than `Collections.emptyList()`. Both are
immutable and empty, but `List.of()` rejects a null argument to `contains()`, `indexOf()` and
`lastIndexOf()` with `NullPointerException`, where `Collections.emptyList()` answered `false` / `-1`.

### Null arguments now throw `NullPointerException`

**Every public API method that does not accept null now throws `NullPointerException` if it is passed
one**, with a message naming the parameter, e.g. `packageNames[1] must not be null`.

This matters most where 4.x accepted the null and carried on. About 25 methods silently ignored a null
argument or returned a "not found" answer for it:

* `ClassGraph#acceptPackages`, `#rejectPackages`, `#acceptClasses`, `#acceptPaths`, `#acceptJars`,
  `#acceptModules` and the rest of the accept/reject family **dropped a null varargs element and
  scanned with the remaining criteria**, so a null in a list of package names quietly widened the
  scan. This is the one most likely to be hiding in a program that builds its criteria at runtime.
* `ClassGraph#addClassLoader(null)` and `#addModuleLayer(null)` were ignored; their 6.x replacements
  `#enableClassLoaders(...)` and `#enableModuleLayers(...)` throw for a null element.
* `ScanResult#getClassInfo`, `#getPackageInfo`, `#getModuleInfo`, `#getResourcesWithLeafName`,
  `ClassInfo#getFieldInfo(String)`, `#getMethodInfo(String)`, `ClassInfoList#get(String)`,
  `MethodInfoList#get(String)`, `ResourceList#get(String)`, `PackageInfo#getClassInfo(String)` and
  `ModuleInfo#getClassInfo(String)` returned null for a null name.
* `ClassInfo#hasAnnotation(String)`, `#hasDeclaredMethod(String)`, `ClassInfoList#containsName(String)`
  and the other `has*`/`contains*` queries returned false for a null name.

**Search for:** any ClassGraph call whose argument can be null at runtime, such as a value read
from configuration, a map lookup, or an optional field. Code that relied on passing null to mean "no filter"
has to stop passing it. Code that was already passing non-null arguments is unaffected.

Comparison methods are the exception: `equals(Object)` and
`TypeSignature#equalsIgnoringTypeParams(TypeSignature)` still answer null with `false`.

### Misuse now throws `IllegalStateException` or `UnsupportedOperationException`

4.x threw `IllegalArgumentException` for almost every kind of misuse, including many with no argument
involved. **Search for:** `catch (IllegalArgumentException` anywhere near a ClassGraph call.

* **`IllegalStateException`** when the failure depends on the state of the receiver: every "Please
  call `ClassGraph#enableXInfo()` before `#scan()`" guard; using a `ScanResult` after it has been
  closed; asking a class for something it is not (`getEnumConstants()` on a non-enum,
  `getAnnotationDefaultParameterValues()` on a non-annotation); a classpath element, resource or
  module whose URI or URL cannot be determined; `ClassInfo#getClasspathElementURI()`,
  `#getClasspathElementURL()`, `#getClasspathElementFile()` and `#getModuleReference()` (4.x
  `#getModuleRef()`) for a class that was not read from a classfile, such as `java.lang.Object` when
  the JDK is not scanned (4.x threw `NullPointerException` from the first two and
  `IllegalArgumentException` from the other two; test `ClassInfo#getResource() != null` first to
  avoid the exception); and `TypeVariableSignature#resolve()` when the
  declaring class was not found during the scan.

  The "Please call" guards now throw even when there is nothing to test. 4.x returned
  an empty result from these methods for a class with no methods or fields, a method with no
  parameters, a scan with no classes, or a call with no annotation names, and threw only otherwise:
  `ClassInfo#getMethodInfoWithAnnotation()`, `#getDeclaredMethodInfoWithAnnotation()`,
  `#getFieldInfoWithAnnotation()` and `#getDeclaredFieldInfoWithAnnotation()`,
  `MethodInfo#hasParameterAnnotation()`, `ScanResult#getClassDependencyMap()` and
  `#getReverseClassDependencyMap()`, and `ScanResult#getClassesWithAllAnnotations()` and
  `#getClassesWithAnyAnnotation()` called with no arguments.
* **`UnsupportedOperationException`** when the receiver does not support the operation at all: every
  mutating method of an unmodifiable `InfoList`.

`IllegalArgumentException` is now thrown only where an argument is present but invalid: a malformed
glob, or a type signature string that does not parse.

⚠️ **`PackageInfo`, `ModuleInfo` and the type annotation getters are new to the "Please call
`enableAnnotationInfo()`" guard.** In 4.x, asking a package or module for its annotations without
having enabled annotation info returned an empty list, so a forgotten call looked like a package with
no annotations. It now throws. If your code reads package or module annotations, make sure
`enableClassInfo()` and `enableAnnotationInfo()` are both called before `scan()`. The same holds for
the type annotation getters of the type signature classes: see
[type annotation getters](#type-annotation-getters-return-an-empty-list-rather-than-null-and-need-enableannotationinfo).

### `toString()` output has changed

If you compare `toString()` output against stored strings, or parse it, regenerate your expected
values. ClassGraph's `toString()` methods are meant to read as Java source declarations, and several
had drifted from the corresponding JDK method:

* **A constructor is named after the class it constructs, not `<init>`.** `MethodInfo#toString()`
  prints `public com.xyz.Widget(java.lang.String a)` rather than `public <init>(java.lang.String a)`.
  `MethodInfo#getName()` still returns `"<init>"`. Static initializers are still `<clinit>`.
* **A variadic parameter is shown as `T...`** in `MethodParameterInfo#toString()`, rather than as its
  declared array type. (`MethodParameterInfo#isVarArgs()` and `#getIndex()` are new.)
* **A `TYPE_USE` annotation is listed once** by `FieldInfo#toString()`, `MethodInfo#toString()` and
  `MethodParameterInfo#toString()`, including before a static nested class name; it used to be
  printed twice. The new `TypeSignature#toString(boolean useSimpleNames, Collection<AnnotationInfo>
  annotationsToExclude)` renders a type without the given annotations, which is how they do this.
* **A parameter whose classfile gives no type no longer throws.** `MethodParameterInfo#toString()`
  renders the parameter without a type, where 4.x threw `NullPointerException`, and
  `MethodInfo#toString()` shows it as its name, or as `_unnamed_param` if it has none.
* **Annotation parameter values are rendered in the Java source syntax for their type**, as
  `Annotation#toString()` renders them, except that NaN and the infinities are rendered as the
  constants that name them, where the JDK renders them as a division such as `0.0f/0.0f`:

  | Value | 4.x | 6.x |
  | --- | --- | --- |
  | `String[]` | `{a, b}` | `{"a", "b"}` |
  | `char[]` | `{a, b}` | `{'a', 'b'}` |
  | `byte` | `1` | `(byte)0x01` |
  | `long` | `4` | `4L` |
  | `float` | `1.5` | `1.5f` |
  | `Float.NaN` | `NaN` | `Float.NaN` |
  | `Double.POSITIVE_INFINITY` | `Infinity` | `Double.POSITIVE_INFINITY` |

  String and character escaping now covers everything the JDK escapes, rather than just the quote
  characters, `\n` and `\r`.
* **A field's constant initializer value is rendered the same way**, in `FieldInfo#toString()`,
  apart from a `byte`, which is rendered as a plain number. 4.x already put strings and characters in
  quotes, but escaped only the backslash and the quote character, and rendered every other value with
  its own `toString()`, so a `long` had no `L`, a `float` had no `f`, and NaN was rendered as `NaN`.
* **`PackageInfo#toString()` and `ModuleInfo#toString()` name what they are**: `package com.xyz` and
  `module java.base`, rather than the bare name. Call `getName()` for the name alone.
* **A supertype that the compiler adds, and that cannot be written in Java source, is left out of
  `ClassInfo#toString()`**, in the same way that `extends java.lang.Object` always was: a record no
  longer renders `extends java.lang.Record`, an enum no longer renders `extends java.lang.Enum<En>`,
  and an annotation no longer renders `implements java.lang.annotation.Annotation`. A supertype that
  carries a `TYPE_USE` annotation is still rendered, since the annotation *is* written in the source.
  `getSuperclass()`, `getDirectSuperinterfaces()` and the type signature accessors are unaffected,
  since this is only about the rendered form.
* **The supertypes of a non-generic class are rendered with their type annotations, not their
  declaration annotations.** `ClassInfo#toString()` now renders the `extends` and `implements` clauses
  of a non-generic class as it does for a generic class. 4.x showed each supertype with the
  annotations on the supertype's own declaration, so a class extending a deprecated `Base` rendered as
  `class Sub extends @java.lang.Deprecated(forRemoval=false, since="") Base`; it now renders as
  `class Sub extends Base`, or as `class UseSub extends @Use Base` when the clause carries a
  `TYPE_USE` annotation `@Use`.
* **A generic record renders as a record.** `record Range<T>(T lo, T hi)` used to render as
  `class Range<T> extends java.lang.Record`, because the branch that renders a class with a generic
  signature did not know about records; it now renders as `record Range<T>(T lo, T hi)`, matching
  what a record without type parameters always rendered as.
* **A record with no components renders with `()`**, as it is written in Java source:
  `record com.xyz.Empty()`. 4.x left the component list out, as it does when the components are not
  known. This holds whether or not `enableFieldInfo()` was called, since the names of the components
  are read from the record's `Record` attribute, not from its fields.
* **A static field of a record is not listed as a record component.** Only the instance fields are
  components. A static field used to be rendered as a trailing component, complete with its constant
  initializer: `record Config(String name, int port, int DEFAULT_PORT = 8080)`.
* **`ClassInfo#toString()` no longer throws for a record when `enableFieldInfo()` was not called.**
  The types of the record components are read from the field info, so if there is none, the component
  list of a record that has components is left out, and the record renders as `record com.xyz.Range`.
* **A class in an `extends` or `implements` clause is rendered by name only.** `ClassInfo#toString()`
  used to render each supertype with its own modifiers, class type and supertypes, producing output
  such as `public static class Child extends public abstract static Parent extends java.lang.Exception
  implements public abstract static Marker`. It now renders `public static class Child extends Parent
  implements Marker`, as Java source does.
* **`toStringWithSimpleNames()` keeps what simple names should not change.** `List<? extends Object>`
  is rendered as `List<?>`, as `toString()` renders it; a type variable whose name contains a `$`,
  such as `T$X`, keeps its whole name, where 4.x cut it to `X`; and the components of a record are
  rendered with simple names, where 4.x used fully qualified names for them.

### An annotation reachable more than one way is reported from the most direct way

`getAllAnnotationInfo(annotationName)` looks the name up in the list returned by
`getAllAnnotationInfo()`, which holds the annotations directly present on a class or member, the ones
inherited from a superclass, and the meta-annotations of both. In 4.x that list was sorted by name and
then by parameter value, so when the same annotation appeared more than once, which one you got came
down to alphabetical order of the parameter values.

The list is now sorted by name, then by how directly each annotation is related: directly present
first, then inherited, then reached as a meta-annotation. So `getAllAnnotationInfo(name)` returns the
annotation on the class or member itself whenever there is one. An annotation reached by more than
one route, such as an annotation that annotates itself, which is both directly present on itself and
its own meta-annotation, is listed once.

### An annotation is inherited by the rule of `@Inherited`

`ClassInfo#getAllAnnotations()`, `#hasAnnotation()` and `#getClassesWithAnnotation()`, and
`ScanResult#getClassesWithAnnotation()` and the queries built on it, now follow the rule that
reflection follows: a class inherits an annotation from a superclass only if the annotation directly
present on the superclass is `@Inherited`, and that annotation's meta-annotations come with it only
if they are themselves `@Inherited`. 4.x also passed on an `@Inherited` annotation that reached the
superclass only as a meta-annotation. So with `@Inherited @interface B`, `@B @interface A`,
`@A class Base` and `class Sub extends Base`, `Sub` is no longer in `getClassesWithAnnotation(B)`,
since `A` is not `@Inherited`.

### A package root is now found only where a classloader really looks for one

4.x looked for a package root at `BOOT-INF/classes/` and `WEB-INF/classes/` inside every classpath
element, and at `classes/` and `test-classes/` inside every element that came from a general-purpose
classloader, and it added the jarfiles it found in `BOOT-INF/lib/`, `WEB-INF/lib/` and
`WEB-INF/lib-provided/` to the classpath. None of that is how a classloader works: a classloader
loads classes from the classpath elements it was given, and `URLClassLoader` has no automatic package
roots or lib dirs at all. A directory called `classes` inside a classpath element is a package named
`classes`, and a jarfile inside one is a resource, unless the classloader that yielded the element has
its own code that goes looking there.

So a package root or lib dir is now declared per classloader, by the `ClassLoaderHandler` for it, and
only where the classloader's own source shows it looking in a directory of a fixed name: Tomcat's
`WebappClassLoaderBase` declares `WEB-INF/classes/` and `WEB-INF/lib/`, Uno-Jar and One-JAR's
`JarClassLoader` declares `main/` and `lib/`, and every other supported classloader declares nothing.

Under a real runtime nothing changes. A Spring Boot application's launcher hands its classloader an
explicit URL for `BOOT-INF/classes` and one for each jarfile in `BOOT-INF/lib`, so both are ordinary
classpath elements, and Tomcat's own layout is declared by its handler.

What changes is a hand-written classpath. Scanning `"app.jar!/BOOT-INF/classes"` now scans exactly
that package root:

* The `!/BOOT-INF/classes` suffix is no longer stripped back to the jarfile, so the classpath element
  is the package root, not `app.jar`.
* A resource beneath it is therefore reported relative to the package root:
  `Resource#getPath()` returns `com/xyz/Widget.class`, and `Resource#getPackageRootPrefix()` returns
  `BOOT-INF/classes/`.
* The sibling jarfiles in `BOOT-INF/lib/` are no longer pulled in. Name them too if they should be
  scanned: `enableClasspathEntries("app.jar!/BOOT-INF/classes", "app.jar!/BOOT-INF/lib/dep.jar")`.

Likewise, scanning `app.jar` itself finds only what is at its root, so an Ant project directory whose
classes live under `classes/` has to be named as `project/classes` rather than `project`.

If you scan a container of your own whose classloader really does look in a fixed directory, declare
it by overriding `getPackageRootPrefixes()` or `getLibDirPrefixes()` on a `ClassLoaderHandler` and
registering it. See
[Teach ClassGraph about a classloader it does not know](#teach-classgraph-about-a-classloader-it-does-not-know).

### A package root inside a jarfile is now named by a `jar:` URI

When a `ClassLoaderHandler` declares a package root and ClassGraph finds one inside a jarfile, the
classpath element URI that `ScanResult#getClasspathURIs()` and
`Resource#getClasspathElementURI()` report for it used to be built by appending the package root to
the URI of the jarfile, giving `file:/path/app.war!/WEB-INF/classes`. That names nothing: the `!/`
notation is only meaningful in a `jar:` URI, so the URI could not be opened, and the package root was
spliced on raw rather than percent-encoded, so a package root whose name is not pure ASCII named a
different directory again.

It is now `jar:file:/path/app.war!/WEB-INF/classes`, which is the form every other entry inside a
jarfile is named by, and the package root is encoded like any other path. If you match on these URIs
as strings, match the `jar:` form.

The URL or URI of a resource in a jarfile, including a modular jarfile on the module path, now also
spells a `!` that is followed by `/` in the jarfile's own path as `%21` (for example
`jar:file:/work/proj%21/x.jar!/A.class` for a jarfile in the directory `/work/proj!/`), so that the URL
can be opened. 4.x left the `!` as is, which made the URL name a different file.

### A package root inside a jarfile is now a classpath element of its own

When a `ClassLoaderHandler` declares a package root such as `BOOT-INF/classes/` or `WEB-INF/classes/`,
and ClassGraph finds one inside a jarfile, the package root is now scanned as a classpath element in
its own right. In 4.x the jarfile was scanned as a single classpath element and the package root
prefix was stripped from the name of each entry as the scan passed it, so the jarfile as a whole was
reported as the classpath element that a class beneath the package root came from. A package root
inside a *directory* has always been scanned as an element of its own, so the two cases now agree.

This is what the classloaders that serve such an archive do. Tomcat's `ParallelWebappClassLoader`
lists an exploded war's `WEB-INF/classes/` directory as one of the URLs of its classpath, and does not
list the root of the war at all; for a packed war it serves a class from the package root under a URL
that names the package root.

Two things change for a resource beneath an automatically detected package root:

- `Resource#getClasspathElementURI()` returns the URI of the package root, e.g.
  `jar:file:/path/app.jar!/BOOT-INF/classes`, rather than the URI of the archive.
- `ScanResult#getClasspathURIs()` and `ScanResult#getClasspathFiles()` list the archive and the
  package root as separate entries. They already listed both URIs in 4.x, but only as two names for
  one element; they are now two elements, so the classpath element count grows by one per package
  root found.

The archive that holds the package root stays on the classpath, since a jarfile can be built to be
usable both ways: run as a Spring Boot application, and put on the classpath as an ordinary library.
Nothing is scanned twice: the archive skips the subtree that the package root element covers.

### A package root, and the jarfiles it names, are scanned before the archive that holds them

A classpath element that declares a package root, entries in its manifest's `Class-Path` or
`Bundle-ClassPath` attribute, and jarfiles in a lib dir now contributes them to the classpath in that
order, and the root of the archive itself comes after all of them. 4.x scanned the archive first, then
the lib jars and the manifest entries, and the package root last.

The new order is the order the classloader searches in. An earlier classpath element masks a later
one, and a classloader that serves such an archive loads a class from the archive's own classes in
preference to a copy of it in a bundled dependency: Tomcat looks in `WEB-INF/classes/` before
`WEB-INF/lib/`, and Spring Boot's launcher looks in `BOOT-INF/classes/` before `BOOT-INF/lib/`. That
is what lets an application override a class of a library it bundles, and it is the order in which a
`ScanResult` now reports the two copies, so the first `Resource` in the list that
`ScanResult#getResourcesWithPath(String)` returns is the one the classloader would load.

The root of the archive comes last because it is the one part of the archive that the classloader
never looks in: Tomcat does not put the root of a war on its classpath at all. So a class that is
stored both at the root of the archive and beneath its package root (which happens when the same jar
is built to be run as an application and to be used as a library) is now reported from the package
root, which is where the classloader would load it from. 4.x reported it from the root of the archive.

This matters only when two classpath elements of the same archive hold a resource of the same name.
`ScanResult#getClasspathURIs()` lists the same URIs it listed before, in a different order.

### A `Resource` has two paths, not three

A resource is stored somewhere, and is addressed by a name, and 6.x reports each of those:

- `getPath()` is the logical path: the name the resource is addressed by, which corresponds to its
  package, and the one to pass to `ClassLoader#getResource(String)`. It is relative to the package
  root, with any multi-release version prefix resolved away.
- `getPathRelativeToContainer()` is the physical path: exactly the name the entry is stored under,
  within the jarfile or directory that contains the classpath element. This method is new.
- `getPackageRootPrefix()`, also new, names the directory the classpath element starts at within its
  container: `"BOOT-INF/classes/"` for a Spring Boot jar, and the empty string when the classpath
  element is not a package root.

`Resource#getPathRelativeToClasspathElement()` has been **removed**, and so has
`ResourceList#getPathsRelativeToClasspathElement()`; use `getPathRelativeToContainer()` and
`getPathsRelativeToContainer()` instead. The removed methods had no path of their own to report. A
package root is a classpath element of its own in 6.x, so where the classpath element is a package
root the path relative to it is just `getPath()`; and where it is not, the path relative to it is
just `getPathRelativeToContainer()`. In 4.x the method was also wrong for a resource beneath both a
package root and a multi-release version prefix, where it returned the whole stored path, package
root prefix included.

Both remaining paths name a real entry of the thing they are relative to.
`getPathRelativeToContainer()` is the name the entry is stored under, and `getPath()` is that name
with both prefixes taken off the front. These four rows cover every combination of the two prefixes,
for a jarfile scanned on JDK 11 or above:

| Stored under | `getPackageRootPrefix()` | `getPath()` | `getPathRelativeToContainer()` |
| --- | --- | --- | --- |
| `com/xyz/Widget.class` | `""` | `com/xyz/Widget.class` | `com/xyz/Widget.class` |
| `META-INF/versions/11/com/xyz/Widget.class` | `""` | `com/xyz/Widget.class` | `META-INF/versions/11/com/xyz/Widget.class` |
| `BOOT-INF/classes/com/xyz/Widget.class` | `BOOT-INF/classes/` | `com/xyz/Widget.class` | `BOOT-INF/classes/com/xyz/Widget.class` |
| `META-INF/versions/11/BOOT-INF/classes/com/xyz/Widget.class` | `BOOT-INF/classes/` | `com/xyz/Widget.class` | `META-INF/versions/11/BOOT-INF/classes/com/xyz/Widget.class` |

`Resource` is also no longer abstract, and is now final. In 4.x each kind of classpath element had
its own subclass that implemented `open()`, `read()`, `load()` and the other abstract methods. One of
those methods, `openClassfile()`, was package-private, so no class outside ClassGraph could implement
it, and `Resource` could not be subclassed outside ClassGraph even though its constructor was public.
In 6.x there is a single concrete class, and only a scan creates instances of it.

### Multi-release versions are honored by default, under a name that says so

The setting that controls multi-release jarfiles was named backward in 4.x. Its default already
served each entry in the newest version the running JVM can use, exactly as the JVM does, and
`ClassGraph#enableMultiReleaseVersions()` turned that *off*, so that every version was reported under
its literal `META-INF/versions/<N>/` path. That is why 4.x's `enableClassInfo()` cleared the
`enableMultiReleaseVersions()` setting internally, which read as though class info disabled
multi-release support when it does the opposite.

There is now one method, `ClassGraph#disableMultiReleaseVersions()`, and it says what it does: it
asks to see every stored version of an entry under its own `META-INF/versions/<N>/` path, instead of
the default, which is the JVM's own behavior: each entry served once, under its unversioned path, in
the highest version that does not exceed the running JVM's major version. This is what 4.x's
`enableMultiReleaseVersions()` did.

There is no `ClassGraph#enableMultiReleaseVersions()`, since a `ClassGraph` is configured once for a
scan and the default is already what it would ask for. `VfsSpec` keeps both
`enableMultiReleaseVersions()` and `disableMultiReleaseVersions()`, since a `VfsSpec` is a
reconfigurable settings object, and `VfsSpec.DEFAULT_ENABLE_MULTI_RELEASE_VERSIONS` is now `true`.

A scan that never touched the setting behaves exactly as it did. Code that called
`ClassGraph#enableMultiReleaseVersions()` must call `disableMultiReleaseVersions()` instead. The old
name no longer exists on `ClassGraph`, so the compiler will point this one out. But code that calls
`VfsSpec#enableMultiReleaseVersions()` now asks for the opposite of what it used to, and still
compiles.

Before you port such a call across, check that you want it. Disabling multi-release versions is only
right if you really do want to see every stored version of a resource, as a tool that inspects or
repackages a jarfile does. If what you want is the classes and resources an application would
actually run, leave it enabled: that is what matches the JVM's own choice of version.

Disabling it no longer turns off `enableClassInfo()` and everything that depends on it, as 4.x did.
The two settings are independent in 6.x, in either call order, and classfile scanning under
`disableMultiReleaseVersions()` reports the same classes that a JVM too old to know about
multi-release jarfiles would load. The versioned copies are stored beneath `META-INF/versions/<N>/`,
and a classfile stored beneath `META-INF/` is listed as a resource, but is not scanned as a
classfile, so no class is reported twice.

### A directory reports the module name that its manifest declares

A jarfile whose manifest carries an `Automatic-Module-Name` attribute reports that name from
`ModuleInfo#getName()`. A directory now does the same, so a jarfile exploded into a directory (as a
build tool, a container image, or an application server serving an unpacked archive produces)
declares the module name that the jarfile it was exploded from declares. In 4.x an exploded copy
reported no module name at all.

A package root within a directory is described by the manifest of the directory that contains it,
matching a package root within a jarfile, which is described by the manifest at the root of the
jarfile: a Spring Boot jar declares its `Automatic-Module-Name` in the jarfile's manifest, not in
anything under `BOOT-INF/classes/`.

No module name is derived from the *name* of a directory. The module system derives an automatic
module name from the filename of a jarfile, but a directory placed on the module path without a
`module-info.class` is not a module at all, so there is no name a directory would be given if it were
placed there.

A jarfile or directory on the classpath that declares a module name, through the
`Automatic-Module-Name` manifest attribute or a `module-info.class`, now has the classes in its
default package scanned. 4.x skipped them without a word on JDK 9 and later, although the JVM loads
them: an element on the classpath is in the unnamed module whatever it declares. Classes in the
default package of a module on the module path are still not scanned, since a named module cannot
contain them.

### A classloader is now ordered ahead of its own ancestors

`enableClasspath()` finds several classloaders in the environment (the thread context classloader,
ClassGraph's own classloader, the system classloader, and the classloader of the class in every frame
of the call stack), and then walks each one's delegation chain. 4.x kept those classloaders in the
order it happened to find them in, which put the thread context classloader, ClassGraph's own
classloader and the system classloader ahead of anything found on the call stack.

That order decides only where the *first* classloader of a delegation chain to be reached goes: once
a classloader is reached, its `ClassLoaderHandler` decides where its ancestors' classpath elements
go relative to its own, by delegating to the parent before or after adding the classloader itself.
So if one of the classloaders found first happened to be an *ancestor* of another one (the usual
case, since the thread context classloader is often the application classloader while the code doing
the scanning was loaded by a child of it), the ancestor was pinned in front of its own descendant
before the descendant's handler ever ran. For a classloader that delegates to its parent **last**,
which is the default for Tomcat's `WebappClassLoader` and for Spring Boot DevTools'
`RestartClassLoader`, that silently turned parent-last delegation into parent-first delegation and
inverted the class masking order.

6.x moves each classloader it found just ahead of the first of its own ancestors in that list, which
no longer allows this, and otherwise keeps the order it found them in, so the thread context
classloader is still tried first unless it is an ancestor of another classloader that was found. It
also reads the call stack innermost frame first, so that the immediate caller's classloader is
preferred over that of the code that called it, matching how `Class.forName(String)` resolves
against its immediate caller.

**What this changes for you:** if the same class or resource is present in more than one classpath
element, and those elements come from a parent-last classloader and its parent, the copy that is
reported first is now the one that classloader would actually load. `ScanResult#getClasspath()`, and
the order of `ClassInfo` and `Resource` results for a duplicated name, change accordingly. Under a
single classloader, or under parent-first delegation, nothing changes.

### Inside Tomcat, only what the webapp classloader loads from is scanned

Tomcat's webapp classloader loads a class or resource `x` from the webapp resource
`/WEB-INF/classes/x`, and from nowhere else in the webapp. 4.x also put the rest of the webapp on the
classpath: the webapp's root directory, its static content, `index.jsp`, `WEB-INF/web.xml`, the
resource jars, and the whole of a packed WAR file. Now the classpath holds only what the classloader
loads from:

* A resource set mounted at `/WEB-INF/classes`, as each jarfile in `WEB-INF/lib` is, is on the
  classpath as a whole.
* The webapp's directory or WAR file is on the classpath only from its `WEB-INF/classes` directory.
* A resource set mounted anywhere else, such as static content mounted at `/static`, is not on the
  classpath, and neither is a resource set that serves static content only.

The same change was made in 4.x, from 4.8.198.

**What this changes for you:** a query for a file outside `WEB-INF/classes` and the jarfiles in
`WEB-INF/lib`, such as `getResourcesWithPath("WEB-INF/web.xml")` or a search for `*.jsp` or
`*.css`, no longer finds it. Read those files with `classgraph-vfs` instead, which opens a directory
or a WAR file directly (see
[Read directories, jarfiles and modules without scanning](#read-directories-jarfiles-and-modules-without-scanning)):

```java
try (Vfs vfs = new Vfs()) {
    // The webapp's directory, e.g. servletContext.getRealPath("/"), or the path of its WAR file
    VfsRoot webapp = vfs.open(webappPath);
    VfsEntry webXml = webapp.getEntry("WEB-INF/web.xml");
    if (webXml != null) {
        String xml = webXml.loadAsString();
        // ...
    }
    for (VfsEntry entry : webapp.getEntries("static/")) {
        System.out.println(entry.getPathFromRoot());
    }
}
```

`servletContext.getRealPath("/")` returns the webapp's directory when Tomcat has unpacked the WAR
file, which it does by default. For a WAR file that Tomcat serves without unpacking it, it returns
null, so open the path of the WAR file instead.

### Other behavior changes

* **The class graph is traversed through a rejected class.** A rejected class is still left out of
  every list the API returns, but the classes above it in the hierarchy are not: for `class Accepted
  extends Rejected`, where `Rejected` is in a rejected package or was named in `rejectClasses()`,
  `ScanResult#getAllSuperclasses("Accepted")` returns `java.lang.Object` in 6.x, where 4.x returned
  the empty list. Rejecting a package or a class now means "do not report these classes", rather than
  "stop reading here", so rejecting an intermediate class no longer truncates everything above it. This
  holds in both directions: `getAllClassesImplementing()`, `getClassesWithAnnotation()`,
  `getClassesWithMethodAnnotation()`, `getClassesWithFieldAnnotation()`,
  `getClassesWithMethodParameterAnnotation()`, `getAllSuperinterfaces()`, `getAllAnnotations()` and
  `getAllAnnotationInfo()` find classes on the far side of a rejected class; `extendsSuperclass()`,
  `implementsInterface()` and `hasAnnotation()` see a supertype reached through one; and
  `getTypeDescriptor()` and `toString()` name a rejected direct interface, as the classfile does. A
  rejected class is never reported, even with `enableExternalClasses()`: it is not in any returned
  list, including `getClassDependencies()` and the dependency maps, `getSuperclass()` returns null in
  place of a rejected superclass, and a rejected class is not a member of any `PackageInfo` or
  `ModuleInfo`. `ScanResult#getClassInfo(String)` still finds a rejected class that was read.
* **`allowURLScheme()` (4.x `enableURLScheme()`) now rejects anything that is not a URL scheme.**
  4.x only checked that the argument was at least two characters, so `enableURLScheme("s3:")`
  (written with its colon, an easy
  mistake) was accepted and then never matched anything. The argument must now be a scheme name as
  defined by RFC 3986, and `IllegalArgumentException` is thrown if it is not.
* **A custom URL scheme no longer has to be allowed to be scanned.** In 4.x, a classpath element
  named by a URL was only fetched if `enableURLScheme()` had named its scheme. 6.x instead denies the
  four schemes whose handlers connect over a network (`http`, `https`, `ftp` and `mailto`), and opens anything
  else the JVM has a handler for, whether the JDK registered it or the application did. So the
  `enableURLScheme("jimfs")` calls a 4.x application needed can be dropped, and
  `enableRemoteJarScanning()` still means what it did. It is a deny list rather than an allow list
  because the JDK offers no way to enumerate the registered schemes. See
  [custom URL schemes](https://github.com/classgraph/classgraph/wiki/Vfs-API#custom-url-schemes) for
  why. `denyURLScheme(String)` is new, and denies a further scheme. A classpath element given as a
  `Path` is checked by the scheme of its URI, which 4.x never checked, so a `Path` in a filesystem
  whose provider serves one of those four schemes is now refused unless the scheme is allowed.

  One case still needs the scheme named: `enableClasspathEntries(String)` takes a classpath as a single
  `':'`-separated string, and knowing the scheme is what keeps that string from being split at the
  scheme's own colon. Keep the call, renamed to `allowURLScheme()`, if you pass a classpath string;
  drop it if you pass `URL`s, `URI`s, `Path`s or a classloader. A colon in the authority of a URL
  (`http://host:8080/x.jar`, `user:password@`, an IPv6 address) is no longer a split point, for any
  scheme; 4.x split the string there, so such a jar was silently not scanned.
* **A remote jarfile is fetched through a redirect from `http` to `https`.** 4.x left redirects to
  `HttpURLConnection`, which only follows a redirect that keeps the same scheme, so a jarfile URL
  that redirected from `http` to `https` failed with "Got response code 301". 6.x follows an `http`
  or `https` redirect itself, up to 20 times. It refuses a redirect to any other scheme, from `https`
  to `http`, or to a denied scheme, so allowing `http` alone does not let a server redirect the
  download to `https`.
* **`acceptModules()` narrows what is scanned; it does not enable the scanning of modules.**
  `acceptModules("jdk.compiler")` on its own still finds nothing. Pair it with
  `enableSystemModules()` here, or with `enableNonSystemModules()` for a module of your own.
  `enableModuleLayers(...)` only says which layers are searched, and still needs one of those two.
  This is the same rule as `acceptPackages()`, which has never enabled a classpath source either.

  This holds for the whole `accept`/`reject` family: they only narrow what the `enable` methods
  enabled. `accept` says "don't scan everything that was enabled, but do scan this", and `reject` says
  "out of what you are scanning, ignore this". Neither ever enables a source, and neither enables
  class scanning: `acceptPackages("com.xyz")` and `acceptClasses("com.xyz.Widget")` called
  `enableClassInfo()` for you in 4.x, and no longer do: a package is just another way of writing a
  directory path, and naming one narrows a resource-only scan just as `acceptPaths()` does. In 4.x this was
  easy to miss, because the classpath was always scanned whether you asked for it or not, so an
  `accept` call was the only thing you had to write; in 6.x an `accept` call on its own scans nothing.
* **No configuration method enables another one.** `disableRuntimeInvisibleAnnotations()` no longer
  enables class info, and neither do the methods that `enableSystemJarsAndModules()` has become. See
  [all configuration is explicit](#all-configuration-is-explicit).
* **`verbose(false)` switches verbose logging off.** In 4.x, `verbose(boolean)` could only switch it
  on, so `verbose().verbose(false)` left it on.
* **The JDK's application and platform classloaders are no longer given special treatment when passed
  to `enableClassLoaders()`.** Neither exposes the locations it loads from, so neither can be scanned
  as a classloader. The application classloader's own classpath entries are still found, from its
  private `jdk.internal.loader.URLClassPath ucp` field where that can be read, and from the
  `java.class.path` system property otherwise (see
  [`.enableClasspath()`](https://github.com/classgraph/classgraph/wiki/ClassGraph-Constructor-API#configuring-the-classgraph-instance)
  for what the fallback misses); the platform classloader loads only
  from the system modules, so `enableSystemModules()` is what reaches its classes. Add
  `enableNonSystemModules()` or `enableSystemModules()` alongside the classloader if you want the
  modules as well as the classpath.
* **Classloader delegation order is now respected.** In 4.x every classloader was placed in the
  classpath ahead of the classloaders it delegates to, whatever its real delegation order, so for a
  parent-first classloader the classpath came back in the reverse of the order the JVM resolves
  classes in. This affects the order of `ScanResult#getClasspath()` and friends, and which copy of a
  class defined in more than one classpath element is reported. It does not change anything for the
  JDK's own classloaders in a normal application.
* **A jar or directory reachable both as a module and as a classpath entry is now listed once**, as
  the module. This is a bug fix (the methods were always documented to return the *unique* classpath
  elements), and it does not change which classes or resources a scan returns.
* **`acceptJars()` and `rejectJars()` now match the jar's leafname ignoring case.** Two filenames that
  differ only in case name the same file on Windows and macOS, so in 4.x the same criterion meant
  something different depending on the filesystem the classpath happened to be stored on, and a
  criterion written with the wrong capitalization silently matched nothing. If you were relying on
  `rejectJars("mylib.jar")` leaving a `MyLib.jar` in the same directory alone (which is only possible
  on a case-sensitive filesystem), that jar is now rejected too.
* **`acceptClasspathElementsContainingResourcePath()` and
  `rejectClasspathElementsContainingResourcePath()` look at every file of a directory.** They always
  looked at every file of a jarfile or module, but for a directory 4.x looked only at the files
  inside the packages and paths accepted by `acceptPackages()`, `acceptPaths()` and `rejectPaths()`.
  So with `acceptPackages("com.example")`,
  `acceptClasspathElementsContainingResourcePath("META-INF/plugin.properties")` dropped a plugin that
  was a directory (such as an IDE's `target/classes`) while keeping the same plugin packaged as a
  jarfile. A directory and a jarfile with the same contents are now selected or rejected alike. For
  the same reason, these paths are now matched only against files, as for a jarfile or module: 4.x
  also matched them against the name of each subdirectory of a directory, so the glob `e/*` selected
  a directory that held an empty subdirectory `e/`, but not a jarfile with the same contents.
* **Reading from a `Resource`'s `InputStream` after closing it** now fails with
  `IOException: Stream closed` rather than `NullPointerException`.
* **A scan parallelism value must be at least one.** `scan(int)` and `scan(ExecutorService, int)`
  now reject zero or a negative value with `IllegalArgumentException` before scheduling anything.
  The value counts parallel scan tasks, not newly created worker threads; the calling thread performs
  one of those tasks.
* **An `Error` thrown during a scan is no longer wrapped in `ClassGraphException`.** In 4.x an `Error`
  such as `OutOfMemoryError` or `StackOverflowError` reached the caller of `scan()` unchanged when the
  calling thread hit it, but wrapped in `ClassGraphException` when a worker thread hit it, so whether
  `catch (ClassGraphException e)` caught it depended on which thread hit it. 6.x always rethrows the
  `Error` unchanged, from `scan()` and from the methods such as `getClasspath()` that scan to find
  the classpath. Every other exception is still wrapped.
* **`scan(ExecutorService, int)` accepts any `ExecutorService`.** In 4.x, a worker task that the
  executor rejected, for example a `ThreadPoolExecutor` with a `SynchronousQueue` or a full bounded
  queue and no free thread, or an executor that had been shut down, failed the scan with
  `ClassGraphException` caused by `RejectedExecutionException`. 6.x stops submitting worker tasks at
  the first rejection, and the calling thread and the workers that did start do the rest of the work.
* **Malformed classfiles are now reported rather than silently producing null names.** Where 4.x
  carried a null through into the scan result, producing entries whose name was null or a string
  containing `"null"`, 6.x rejects the classfile: it is logged as invalid and skipped, and the rest
  of the scan proceeds. Nothing is thrown out of the scan, so there is no new exception to catch; what
  changes is that the malformed classfile no longer contributes a broken entry to the result. Valid
  classfiles are unaffected. In the same way, a classfile that gives its superclass, an interface, or
  a nested or enclosing class an illegal name is logged and skipped. For a name ending in `;`, such
  as `p/S;`, 4.x failed the whole scan with `IllegalArgumentException("Bad class name")`, and for a
  name with an empty segment, such as `p//S`, it reported a class the JVM could never load. If an
  annotation's type name is illegal or missing, that annotation is left out, along with any
  annotation whose values hold it, and the class and its other annotations are kept, since the JVM
  does not check annotation type names; 4.x could fail the whole scan, create a class with an empty
  name, or give an `AnnotationInfo` whose name was null. If one of an annotation's numeric values
  refers to a constant pool entry of the wrong kind, the annotation attribute that holds it is logged
  and skipped, along with the other annotations in that attribute, and the class is kept; 4.x read the
  entry's bytes as the number.
* **An annotation that holds a malformed class reference no longer breaks its class.** A bytecode
  generator can write a `Class` value that is not a type descriptor, such as `java/lang/String`.
  As the JVM does, the scan keeps the class and skips the bad reference when it looks for further
  classes to scan. `AnnotationClassRef#hashCode()`, `#equals()` and `#toString()`, which threw
  `IllegalArgumentException` in 4.x, now work from the descriptor string, and `toString()` prints
  it as it is, followed by `.class`. `getName()` and `getClassInfo()` still throw
  `IllegalArgumentException` for such a value. In the same way, `FieldInfo#toString()` and
  `MethodInfo#toString()` no longer throw for a member whose type descriptor is malformed, such as
  `Ljava/lang/Object` with no closing `;`: they print the raw descriptor in place of the type, as in
  `public abstract m(Ljava/lang/Object)V`. So `ClassInfo#toString()` of a record with such a
  component no longer throws either. `getTypeDescriptor()` and `getTypeSignatureOrTypeDescriptor()`
  still throw `IllegalArgumentException` for such a member. If an element of an annotation class has
  such a descriptor, an array value of that element is left unconverted, where 4.x threw from
  `AnnotationInfo#getParameterValues()` and `#toString()`.
* **A classfile whose path is not a class name is a resource, not a class.** Classfiles in packages
  whose names the JVM accepts but that are not Java identifiers, such as `my-pkg` or `1pkg`, are
  scanned, as in 4.x. A classfile whose file name has a `.` before `.class`, such as `x.Y.class`, is
  listed as a resource but is not scanned as a class, since the JVM cannot load a class from that
  path. 4.x scanned it as the class `x.Y`, and failed the whole scan when `x/Y.class` was on the
  classpath too.
* **`ModuleInfo#getPackageInfo()` is now unmodifiable for a module with no packages too.** It used to
  return a fresh modifiable empty list in that one case, and an unmodifiable one otherwise. Adding to
  the returned list never affected the scan result, so the only change is that it now throws
  `UnsupportedOperationException`.
* **`ClassInfoList` and `AnnotationInfoList` now compare as plain lists.** In 4.x their `equals()` and
  `hashCode()` took something beyond the elements into account: the set of classes or annotations that
  were *directly* related, rather than reached transitively. That broke symmetry with every other
  `List`: `new ArrayList<>(classInfoList).equals(classInfoList)` was true while
  `classInfoList.equals(new ArrayList<>(classInfoList))` was false, and the two hashed differently, so
  a result list and a plain copy of it were not interchangeable in a `HashSet` or `HashMap`, and
  `contains()` or `indexOf()` over a collection of lists found one but not the other. Both now compare
  and hash on their elements alone, like every other result list. If you were relying on the old
  behavior to tell two lists apart, compare `directOnly()` as well.
* **Method annotations now wrap in the class graph `.dot` file.** In the node for a class, each method
  is a row of three cells (its annotations, its name, and its parameters), and only the parameter
  cell wrapped, so a class with heavily annotated methods produced a node many times wider than it
  needed to be. The annotation cell now wraps at the same width. The same annotations, methods and
  parameters are listed; only the layout changes.
* **`getResourcesWithPathIgnoringAccept()` now matches the path exactly on every operating system.**
  For a directory classpath element, 4.x looked the path up through the filesystem, and the
  filesystems of Windows and macOS ignore case, so on those two,
  `getResourcesWithPathIgnoringAccept("com/xyz/widget.xml")` found a file stored as
  `com/xyz/Widget.xml`, while the same call found nothing on Linux, and nothing on any of the three
  for the same tree packaged as a jarfile. 6.x matches the case of every character everywhere, so a
  path it finds is a path a classloader will also find. `getResourcesWithPath()` was already an
  exact-case match and is unchanged.
* **`ResourceList#get(String)` normalizes the path** in the same way as
  `ScanResult#getResourcesWithPath()`: a leading or trailing `/`, empty and `.` segments are removed,
  and each `..` removes the segment before it, so `"/a/b.txt"`, `"a//b.txt"` and `"a/./b.txt"` all
  find `a/b.txt`. 4.x compared the path as given, so these found nothing.
* **`getResourcesWithPathIgnoringAccept()` returns new `Resource` objects on each call.** For a
  jarfile, 4.x returned the `Resource` its scan had created, which for an accepted path is the same
  object `getResourcesWithPath()` returns, so opening both threw `IllegalStateException` ("Resource is
  already open"). Close the resources it returns.
* **`getResourcesWithPathIgnoringAccept()` does not find a path the scan skips.** For a directory, 4.x
  found a file in a multi-release versioned section that the scan ignores
  (`META-INF/versions/9/...`), and a file under a nested classpath root by its path relative to the
  outer directory. Neither is found now, as neither was for a jarfile; a file under a nested
  classpath root is found by its path relative to that root.
* **Scanning inside TomEE, CXF or JBoss no longer initializes the container classes it looks for.**
  To work out how one of those classloaders delegates, ClassGraph has to find out whether a given
  container class is present. In 4.x it looked the class up in ClassGraph's own classloader, which
  the container's classes are not necessarily visible to, and the lookup ran the class's static
  initializer as a side effect, so merely asking what was on the classpath could start part of the
  container. The lookup now runs in the classloader being examined, and does not initialize the class
  it finds. Any code of yours that was relying on a scan to trigger that initialization has to
  initialize the class itself.
* **Inside Ant, the classpath of an `AntClassLoader`'s parent is now found, in the order Ant searches
  it.** `AntClassLoader` does not pass its parent to the `ClassLoader` constructor, so its
  `getParent()`, which 4.x read, returns the system classloader; the parent is now read from the
  classloader itself. A parent-last `AntClassLoader` is now listed ahead of its parent, and a
  parent-first one after it (4.x before 4.8.190 listed every `AntClassLoader` ahead of its parent, and
  4.8.190 to 4.8.198 listed every one after it), and when Ant's
  `java` task runs code in Ant's own JVM, its isolated classloader's parent is no longer listed, since
  that classloader never loads classes from it.
* **Inside Quarkus, a classloader's own classpath is now listed ahead of its parent's.**
  `RunnerClassLoader` and `RuntimeClassLoader` always look in their own classpath first, and
  `QuarkusClassLoader` does unless it was built with `parentFirst` set, but 4.8.190 to 4.8.198 always
  listed the parent first. So for a class in both an application jar and the parent's classpath, a
  scan reported the parent's copy while Quarkus loaded the application's. A `QuarkusClassLoader` with
  `parentFirst` set, or whose `parentFirst` field cannot be read, is listed after its parent. (4.x
  before 4.8.190 listed every classloader ahead of its parent, as the bullet on delegation order
  above describes, so there the only change is that a `parentFirst` classloader now comes after its
  parent.) Quarkus sends
  some packages to the parent first in any case (such as JDK packages and configured parent-first
  artifacts), which one classpath order cannot represent, so for those a scan can still report a
  different copy than the one Quarkus loads.
* **Inside WebSphere Liberty, a classloader is searched in Liberty's own order**: its "beforeApp"
  libraries, then its parent (last of all, for an application configured with
  `delegation="parentLast"`), then its own classpath, in the order Liberty gives, then its "afterApp"
  libraries, then a `ThreadContextClassLoader`'s `followOnClassLoaders`. 4.x before 4.8.190 did not
  find the "beforeApp" and "afterApp" libraries or the `followOnClassLoaders` at all, listed the
  classloader ahead of its parent, and listed its own classpath in hash order rather than Liberty's
  order. 4.8.194 to 4.8.198 found the libraries, but listed the parent first, then the "beforeApp"
  libraries. Either way, for a class in more than one of these places, a scan could report a
  different copy than the one Liberty loaded.
* **Inside Tomcat, a webapp whose directory or archive path holds the path separator character**
  (`:` on Linux and macOS, `;` on Windows), such as `/srv/web:app`, is now on the classpath. 4.x split
  the path at that character, and found neither part.
* **An exception thrown by a classloader handler no longer fails the scan.** If a handler throws a
  `RuntimeException` or a `LinkageError`, the exception is logged and the handler is skipped for that
  classloader, keeping any classpath entries it added before it threw. In 4.x the scan failed with
  `ClassGraphException`.
* **Inside Equinox, a relative `reference:file:` bundle location is resolved against the install
  area**, as Equinox resolves it, rather than against the current directory, so a bundle is found
  when the JVM was not started in the install directory.
* **Inside Equinox, a directory within a bundle jarfile is now found when a bundle file wrapper hook
  is installed**, such as the class sharing hook that Equinox installs on OpenJ9. 4.x added the
  whole bundle jarfile, the wrapper's base file, as a classpath element of its own, so the classes in
  that directory were found under the wrong path, such as `bin/com/x/Foo.class`. 6.x adds only the entries of the bundle's `Bundle-ClassPath`.
* **Fields, methods and annotation parameters are now listed in name order, not classfile order.**
  4.x returned them in whatever order the compiler happened to write them into the classfile, which
  the JVM specification does not constrain, so the same source compiled by two compilers could produce
  two different orders. `ClassInfo#getDeclaredFieldInfo()`, `#getDeclaredMethodInfo()`,
  `#getDeclaredConstructorInfo()` and their filtered variants are now sorted by name, and methods that
  share a name are then sorted by type descriptor. `#getFieldInfo()`, `#getMethodInfo()` and
  `#getMethodAndConstructorInfo()` still list a class' own members before the ones it inherits,
  since override order is meaningful, but the members contributed by each class in that chain are
  name-sorted.
  `AnnotationInfo#getParameterValues()` and `#getDefaultParameterValues()` are sorted by parameter
  name for the same reason, which also changes the order of the parameters in the `toString()` of an
  annotation.

  The one order that is meaningful is preserved: `ClassInfo#getEnumConstants()` still lists an enum's
  constants in declaration order, which is their ordinal order, since nothing else in the API records
  it. The components of a `record` are a similar case: `ClassInfo#toString()` renders them in
  declaration order, which it reads from the record's `Record` attribute, and code can read them in
  that order as the parameters of the canonical constructor, from
  `ClassInfo#getDeclaredConstructorInfo()`.
* **Every map the API returns now has a defined iteration order.** In 4.x, `asMap()` on
  `ResourceList`, `MethodInfoList` and the other mappable lists returned a `HashMap`, and
  `ScanResult#getAllClassesAsMap()`, `#getAllResourcesAsMap()`, `#getClassDependencyMap()` and
  `#getReverseClassDependencyMap()` did the same, so iterating one of them gave an order that depended
  on the hash codes of the keys and, for the maps built by the scanning threads, on how the scan
  happened to be scheduled. Two runs over the same classpath could write their output in two different
  orders. All of these are now sorted by key: by resource path, by class name, or by method or field
  name, and the lists nested inside them keep the order of the list they came from. If you were sorting
  the key set after the fact, you can drop that.
* **A module is now classified as a system module by its name and by where it came from.** 4.x called
  a module a system module if its name started with `java.`, `jdk.`, `javafx.` or `oracle.`
  (`ModuleRef#isSystemModule()`). 6.x also looks the name up in
  `java.lang.module.ModuleFinder#ofSystem()` and compares the location, so an application module on
  the module path named, for example, `oracle.application` is no longer mistaken for one of the
  JDK's, and a module in a child layer cannot shadow a system module by taking its name. The name
  test is still needed, because the runtime image that jlink or jpackage builds holds the
  application's own modules as well as the JDK's, and `ofSystem()` finds all of them: the
  application's modules in such an image are non-system modules. This decides what
  `enableSystemModules()` and `enableNonSystemModules()` reach, and what
  `Classpath#getSystemModules()` and `#getNonSystemModules()` return. Review your source selection if
  your own module names use one of those four prefixes.
* **`getURL()` now works for system modules and jlink'd runtime images.** `Resource#getURL()`,
  `Resource#getClasspathElementURL()`, `ClassInfo#getClasspathElementURL()` and
  `ResourceList#getURLs()` were documented to throw `IllegalStateException` for a `jrt:` location.
  That has not been true since JDK 9, and the documented exception is gone. If you wrote a fallback
  path for it, you can delete it.
* **The default number of worker threads is now capped at 16.** 4.x scaled the default with the
  number of available processors and never stopped, so a 32-processor machine scanned with 44 worker
  threads and a 128-processor machine with 164. Reading a zipfile stops getting faster well below
  that, and past it the extra threads only contend for memory bandwidth and for the cores the JVM's
  own GC and JIT threads need (see the
  [benchmarks](https://github.com/classgraph/classgraph/blob/main/classgraph-vfs/README.md#benchmarks)).
  The default is unchanged on machines with fewer than 10 processors. `scan(int)` and the
  `ExecutorService` overloads still take whatever thread count you give them, so pass your own if you
  want the old number.
* **A type annotation can now reach its own annotation class, including on a primitive type.**
  In 4.x, a type annotation was attached
  to its type signature after the signature had been given the `ScanResult`, so the annotation was left
  without one. It still knew its own name, so nothing threw, but everything that needs the annotation
  class was quietly wrong: `AnnotationInfo#getClassInfo()` returned null,
  `AnnotationInfo#getDefaultParameterValues()` returned an empty list,
  `AnnotationInfo#getParameterValues()` omitted every parameter left at its default value and did not
  convert a boxed array to a primitive array, and `AnnotationInfo#isInherited()` returned false. This
  affected every type annotation reached through `HierarchicalTypeSignature#getTypeAnnotationInfo()`,
  `MethodTypeSignature#getReceiverTypeAnnotationInfo()` and
  `ClassRefTypeSignature#getSuffixTypeAnnotationInfo()`. All of these now report the same values
  they report for a declaration annotation, including a type annotation on a primitive type, such as
  `@NonNegative int`, and one on a nested class in a class reference, such as the `@A` in
  `Outer.@A Inner`, which `getSuffixTypeAnnotationInfo()` returns. As part of this, a `BaseTypeSignature`
  now holds a reference to the `ScanResult` like every other type signature, so that a type
  annotation on a primitive type works too; if you keep a `BaseTypeSignature` after closing the `ScanResult`, it now
  keeps that `ScanResult` reachable.
* **`Class-Path` and `Bundle-ClassPath` manifest entries are read with their specified syntax.** A
  `Class-Path` entry is a relative URL, and the JVM decodes its percent encoding, so `my%20lib.jar`
  names the jarfile `my lib.jar`. 4.x looked for a file named `my%20lib.jar`, so a jarfile with a
  space in its name could not be named at all. `Bundle-ClassPath` uses the OSGi header syntax, where a
  path may be surrounded by spaces, may be quoted, and may be followed by parameters such as
  `selection-filter`. 4.x split the entry on commas and used each part as it was, so
  `Bundle-ClassPath: ., inner.jar` looked for `" inner.jar"`, and a quoted path or a path with a
  parameter named nothing. 6.x also
  follows the JVM's rules for which `Class-Path` entries are followed: entries are separated by any
  whitespace, not only spaces; a jarfile of the filesystem follows a URL entry only if it is a `file:`
  URL; a nested jarfile or a jarfile fetched from a URL follows no URL entry; and a jarfile fetched
  from a URL follows only entries that are valid relative URLs naming a path below its own
  directory, with no `..` left in the path after that directory (so `sub/../b.jar` is followed, but
  `a..b.jar` and `x[1].jar` are not). `allowURLScheme(...)` and
  `enableRemoteJarScanning()` do not change these rules. 4.x split only on spaces and followed a URL
  entry of any scheme.
* **A URL classpath entry given as a string keeps its percent escapes.** For a scheme other than
  `file:` or `jar:file:`, such as `http:`, 4.x replaced every `%` with `%25`, so
  `"http://host/a%20b.jar"` requested `/a%2520b.jar` and scanned nothing. Now only a `%` that is not
  followed by two hex digits is escaped, so `"100%.jar"` still names a file called `100%.jar`.
* **A URL classpath entry is read as a URL even when no slash follows its scheme**, such as
  `customscheme:lib/x.jar`, given as a string or as a `URL`. 4.x read it as a file path below the
  current directory, found no such file, and skipped it. If the scheme has no URL handler, the entry
  is still read as a file path when a file of that name exists below the current directory;
  otherwise a string or `URI` is now kept in the form it was given, so that a `FileSystemProvider`
  for the scheme can open it, where 4.x turned it into a `file:` URL for a nonexistent file below
  the current directory.
* **The classpath element filters reach more elements.** In 4.x, `filterClasspathElements(...)` and
  `filterClasspathElementsByURL(...)` were applied only to the elements named directly and to a
  wildcarded directory as a whole. In 6.x they are applied to each jarfile that a wildcarded
  directory such as `lib/*` expands into, and not to the directory itself, which is not a classpath
  element; they are also applied to the elements another element declares through its `Class-Path`
  or `Bundle-ClassPath` attribute or its lib dirs. A filter that rejected a wildcarded directory by
  its exact path must now reject its jarfiles instead, for example by path prefix, and a filter that
  accepts only jarfiles, such as `p -> p.endsWith(".jar")`, now finds the jarfiles of `lib/*`. A
  rejected element is not opened, so the elements it declares are scanned only if an accepted element
  declares them too. The elements another element declares are found while the scan's worker threads
  open that element, so the filters are now called on the worker threads as well, possibly by several
  threads at once, and must be thread-safe. A URL filter is not called for an element whose path has
  no URL form, such as a `Path` in a filesystem whose URI scheme has no URL handler.
  `ClasspathFinder#filterClasspathEntries(...)` applies the same rule to `ClasspathEntry` objects.
* **A `*` in a classpath path is a wildcard only in a trailing `/*`.** Anywhere else it is part of a
  file name, as in the JRE, so `lib/proj*` names a file called `proj*`. 4.x skipped such an entry.
  Also as in the JRE, `lib/*` (or the entry `*`) names a file when a file named `*` exists there, and
  is not expanded; 4.x always expanded it. Windows does not allow `*` in a file name, so this cannot
  happen there.
* **A multi-release version number with a leading zero is not a version.** The JVM looks up a
  versioned entry by its version number written without leading zeros, so it never reads
  `META-INF/versions/09/`. 4.x read `09` as version 9, and since `09` sorts before `9`, an entry there
  could hide the entry of the same name in `META-INF/versions/9/`. Such an entry is now an ordinary
  resource, as it is to the JVM.
* **Reading a nested jarfile into memory no longer allocates its whole declared length up front.** 4.x
  allocated a buffer as large as the zip entry's declared length, up to `maxBufferedJarRAMSize` (64MB
  by default), before reading anything. The first buffer is now at most 16MB, and it grows as data
  arrives.
* **Deflated nested jarfiles may inflate to at most 100 times the length of their toplevel jarfile,
  or 256MB if that is more.** 4.x inflated a nested jarfile of any declared length, so a small crafted
  jarfile could fill the heap or the disk. Now all the deflated jarfiles nested within one toplevel
  jarfile, at any depth, may hold at most the larger of 100 times its length and 256MB inflated at one
  time, and opening one beyond that throws `IOException`, which skips that classpath element.
* **`maxBufferedJarRAMSize` is capped at the largest array the JVM can allocate, and may not be
  negative.** In 4.x, `setMaxBufferedJarRAMSize(Integer.MAX_VALUE)`, meant as "never spill to disk",
  let the buffer for a deflated nested jar or a downloaded jar grow past that size, so a jar of more
  than 1GB failed with `OutOfMemoryError` and was left out of the scan. A value above
  `Integer.MAX_VALUE - 8` now has the same effect as `Integer.MAX_VALUE - 8`, and the rest of such a
  jar is spilled to a temporary file. A negative value, which 4.x accepted, now throws
  `IllegalArgumentException`.
* **Of two jarfile entries with the same name, the last one is now the one found.** `JarFile`, and so
  every classloader, reads the last of two same-named entries in a jarfile's central directory, but
  4.x reported the first as the resource, and opened the first when that entry was a nested jarfile.
  Now the earlier entry is ignored, so ClassGraph sees the same entry the JVM loads. An entry stored under exactly the name also wins over
  one whose name only becomes the same once normalized (e.g. `./a.txt`) or taken from its Unicode path
  extra field, wherever the two are in the central directory, since `JarFile` never finds the second
  under that name. For the same reason, 6.x
  reads an entry as the manifest, or as a versioned entry of a multi-release jarfile, only if the name
  it is stored under is `META-INF/MANIFEST.MF` (in any letter case) or begins with
  `META-INF/versions/<N>/`; 4.x also accepted an entry whose name only became one of these once
  normalized or taken from its Unicode path extra field.
* **A multi-release jarfile's entries are found in the order the jarfile lists them.** 4.x sorted them
  by version, newest first, and then by name, so its resources and classes were reported in that order.
  6.x keeps the order of the jarfile's central directory, as it does for any other jarfile.
* **The classpath element file of a nested jarfile is the outermost jarfile.** In 4.x,
  `Resource#getClasspathElementFile()` and `ClassInfo#getClasspathElementFile()` returned the outer
  jarfile when the nested jarfile was stored in it, but null, or a temporary file, when it was deflated.
  They now return the outermost jarfile either way, and `ScanResult#getClasspathFiles()` and
  `ClassGraph#getClasspathFiles()` list that jarfile once, however many jarfiles are nested within it.
* **A local class is no longer reported as an anonymous inner class.** 4.x returned true from
  `ClassInfo#isAnonymousInnerClass()` for a named class declared in a method, constructor or
  initializer. Its 6.x name, `ClassInfo#isAnonymousClass()`, returns true only for an anonymous class,
  as `Class#isAnonymousClass()` does, and the new `ClassInfo#isLocalClass()` returns true for a local
  class.
* **A local record, enum or interface is reported as static.** These are implicitly static, but
  `ClassInfo#isStatic()` returned false for them, because the `ACC_STATIC` flag is only in the class's
  own `InnerClasses` entry, which 4.x ignored for a local class.
* **A type annotation on a constructor parameter of a local or anonymous class declared in a static
  method is attached to the right parameter.** 4.x assumed that the constructor of any non-static
  nested class has a leading enclosing-instance parameter, but a local or anonymous class declared in a
  static context has none, so a type annotation on its first parameter was dropped, or attached to the
  wrong parameter.
* **`ClassInfo#getFullyQualifiedDefiningMethodName()` returns null for a class declared in an
  initializer.** 4.x returned `"Outer.<clinit>"` for an anonymous or local class declared in any
  initializer, including an instance initializer block or an instance field initializer, which javac
  compiles into the constructors. The classfile does not say which initializer the class is declared
  in, so null is now returned, as `Class#getEnclosingMethod()` does.
* **A `'$'` with no name after it no longer turns a class reference into one name.** When a `'$'` in a
  class reference was not followed by a name, as in `"$$"` or a name ending in `'$'`, 4.x took the
  whole reference as one class name with no suffixes, type arguments and `'.'` separators included. So
  for `Lp/Outer<TT;>.Inner$;` (a Scala `object` in a generic class),
  `ClassRefTypeSignature#getFullyQualifiedClassName()` returned `"p.Outer<TT;>.Inner$"`. Now the `'$'`
  is part of the name before it: this reference has the base class name `"p.Outer"`, the type argument
  `T` and the suffix `"Inner$"`, and its fully-qualified class name is `"p.Outer$Inner$"`. For
  `Lp/A$$B;` the fully-qualified class name is still `"p.A$$B"`, but `getBaseClassName()` now returns
  `"p.A$"` and `getSuffixes()` returns `["B"]`. A `'.'` with no name after it is now a parse error.
* **A `'$'` after a `'.'` in a class reference is part of the nested class name.** javac writes a `'.'`
  before a nested class once an enclosing class has type arguments, and the whole simple name of the
  nested class follows it. 4.x split that name at each `'$'`, so for `Lp/Outer<TT;>.Inner$Name;`
  `ClassRefTypeSignature#getSuffixes()` returned `["Inner", "Name"]`, and a type annotation on
  `Inner$Name` was attached to a class named `Name`. Now the suffix is `"Inner$Name"`. The
  fully-qualified class name, `"p.Outer$Inner$Name"`, is unchanged.
* **`getSimpleName()` keeps a `'$'` that does not separate two names.** `ClassInfo#getSimpleName()`
  returns everything after the last `.`, or after the last `$` that separates an enclosing class name
  from a nested class name. A `$` at the end of the name and `$` characters at the start of the name
  are part of the simple name: `a.Foo$` (a Scala `object`) gives `Foo$`, and
  `a.Either$LeftProjection$` gives `LeftProjection$`, where 4.x returned the empty string for both;
  `a.$AutoValue_Foo` gives `$AutoValue_Foo`, where 4.x returned `AutoValue_Foo`.
  `toStringWithSimpleNames()` changes to match.
* **A `'$'` at the start of a class name or package segment is part of the name.** In a
  `ClassRefTypeSignature`, `Lcom/foo/$AutoValue_Foo;` now has the base class name
  `com.foo.$AutoValue_Foo` and no suffixes, where 4.x gave the base class name `com.foo.` and the
  suffix `AutoValue_Foo`, and its type arguments belong to the base class. `L$Foo;`, a class `$Foo` in
  the root package, now parses. With `enableInterClassDependencies()`, a class whose constant pool
  names an array of a class that could not be parsed, such as `[L$Foo;`, is no longer dropped from
  the scan result.
* **`TypeVariableSignature#resolve()` finds type variables declared by an enclosing class.** A type
  variable used in an inner class, such as `T` in `class Outer<T> { class Inner { T t; } }`, used to
  resolve to an unbounded `TypeParameter` named `T`, because only the class it is used in was
  searched. Now the classes that an inner class is nested in are searched too, innermost first.
* **`TypeSignature#resolveTypeVariables()` handles arrays, type annotations and raw supertypes.** An
  array type substituted for the element type of an array type adds its dimensions, so `E[]` with
  `E := String[]` resolves to `String[][]`, with two dimensions and the element type `String`; 4.x
  returned a one-dimensional array whose element type was `String[]`. If the result would have more
  than 255 dimensions, the type variable is left unchanged. Type annotations are kept: an annotation
  on a use of a type variable, such as the `@A` in `@A T`, is placed on the type that replaces it. A
  type variable is also left unchanged if a supertype anywhere between the context class and the
  class that declares it is used in raw form, since a raw type erases every binding above it; 4.x
  walked on past a raw supertype and used the bindings it found above it. A type variable that an
  inner class uses from its enclosing class is now resolved: given
  `class Outer<V> { abstract class Inner implements Base<V> {} }`, the result type of `Base#getT()`
  resolves to `String` against a subclass of `Outer<String>.Inner`, where 4.x left it as `V`. A
  reference to such an inner class with no type arguments, such as `extends Outer.Inner`, is raw.
* **A type variable declared by a method no longer equals one declared by the class.** In
  `class C<T> { <T> void m(T t) {} }`, the `T` of `m`'s parameter used to equal the `T` of a field of
  type `T`, since only the name and the class were compared. Now the two are not equal.
* **`ClassTypeSignature#equals()` and `#hashCode()` include the class name and the `throws`
  signatures.** Before, two different classes with the same type parameters, superclass and
  interfaces had equal signatures, so a `Set` or `Map` keyed on them could merge them.
* **`AnnotationParameterValue#equals` and `#hashCode` agree with `#compareTo`.** Array values are
  compared element by element, and an array held as `Object[]` equals the `int[]` (or other primitive
  or `String[]` array) holding the same values. This happens for an empty array, which stays
  `Object[]` when the annotation class was not scanned, since its element type cannot then be known.
  `compareTo` already treated the two as equal, but `equals` did not.
* **`AnnotationInfo#equals()` and `#hashCode()` count default parameter values**, as
  `Annotation#equals()` does: `@A` and `@A(x = 5)`, where 5 is the default, are equal and have equal
  hash codes. Default values are known only if the annotation class was scanned.
  `AnnotationInfoList#filter()`, `#getRepeatable()` and `getAllAnnotationInfoRepeatable()` decide
  whether an annotation is direct by identity, so two equal annotations, one direct and one
  inherited, are kept apart.
* **The container of a repeatable annotation stays in the annotation list**, so `hasAnnotation()`,
  `getClassesWithAnnotation()` and `getAllAnnotationInfo()` find it. The repeated annotations keep the
  order they were written in (4.x sorted them by parameter value), so `get(name)` and `asMap()`
  return the first one written. Repeated annotations on `package-info` and `module-info` are now
  unpacked, and every repeat of an `@Inherited` repeatable annotation is inherited.
* **An array annotation value that no longer matches its declared element type is returned as
  `Object[]`.** This happens when the annotation class was changed after the annotated class was
  compiled. 4.x threw `IllegalArgumentException` or `NullPointerException` when the value was read,
  and the whole scan failed when the annotation was a container or `@Repeatable`.
* **Annotation default values that refer to each other no longer overflow the stack.** If an
  element of `@A` has the default value `@B`, and an element of a later version of `@B` has the
  default value `@A`, the JVM still loads both classes. In 4.x, `toString()` of `@A`, which includes
  default values, then threw `StackOverflowError`, which also broke `ClassInfo#toString()` and the
  GraphViz output for every class that used `@A`. Now `toString()` prints an annotation reached a
  second time as `@p.A(...)`, without its values. `hashCode()`, `equals()` and `compareTo()`, which
  now count default values, also stop on such a cycle.
* **`AnnotationInfo#getParameterValues()` lists exactly the elements the annotation class
  declares**, when the annotation class was scanned. An element named `equals` is no longer dropped,
  and a value given where the annotation is used, for an element the annotation class no longer
  declares, is always left out; 4.x kept it when the annotation class had no default values.
* **`ArrayClassInfo` describes the erased array class.** All array types with the same class name
  share one `ArrayClassInfo`, and its `getArrayTypeSignature()` returns the erased signature, with no
  type arguments or type annotations, rather than the signature it was first obtained from. An array
  of a type variable, `T[]`, maps to the array of `T`'s erasure, such as `Number[]` for
  `T extends Number`.
* **`MethodTypeSignature#equals()` also compares the type annotations on an explicit receiver
  parameter**, so the signatures of `void m(@A C this)` and `void m()` are no longer equal.
  `toString()` now shows those annotations as a first parameter named `this`, as in
  `void (@A this, int)`, where 4.x printed `void (int)`. A method with no annotated receiver prints
  as before.
* **An array type with more than 255 dimensions is malformed**, as it is for the JVM. A type
  signature with more dimensions now fails to parse (the type signature getters throw
  `IllegalArgumentException`), and a classfile whose constant pool names a class with more than 255
  array dimensions is skipped as malformed. 4.x could fail the whole scan with
  `StackOverflowError` on such a type.
* **A deep class hierarchy no longer overflows the stack.** `hasMethod()`, `hasField()`,
  `getMethodInfo()`, `getFieldInfo()` and the queries that search inherited annotated members
  recursed once per level of the hierarchy in 4.x, so a chain of a few thousand classes or
  interfaces, each extending the next, could throw `StackOverflowError`. They now walk the hierarchy
  without recursion, and search the classes in the same order as before.
* **Two fields of one class with the same name and different types are now kept apart.** A classfile
  can declare both, though Java source cannot. `FieldInfo#equals()`, `#hashCode()` and `#compareTo()`
  now include the type descriptor, so the two are no longer equal, and `ClassInfo#getFieldInfo()`
  lists both, where 4.x kept only one. `ClassInfo#getDeclaredFieldInfo(String)` returns the one whose
  type descriptor sorts first.
* **`ClassInfoList#union()`, `#intersect()` and `#exclude()` have a defined order.** If the first
  nonempty list is sorted by name, a union is sorted by name; otherwise it holds this list's classes,
  then each other list's new classes, in list order. An intersection keeps the order of the first
  list that is not sorted by name, such as the list from `ClassInfo#getAllSuperclasses()`, and is
  sorted by name if every list is. `exclude()` keeps this list's order. In 4.x a union was sorted by
  name only if this list was, even when this list was empty, and an intersection took the order of the
  first other list not sorted by name, even when this list was not sorted by name either.
* **`ScanResult#getAllClassesAsMap()` holds the same classes as `#getAllClasses()`.** In 4.x it
  returned every class the scan had a `ClassInfo` object for, including classes outside the accepted
  packages that the scan came across, such as `java.lang.Object` and the supertypes and nested classes
  of an external superclass, even when `ClassGraph#enableExternalClasses()` was not called. Those are now
  left out, as they are from `getAllClasses()`. To look up one of them, call
  `ScanResult#getClassInfo(String)`, which still returns it.
* **A `ScanResult` keeps the settings it was scanned with.** In 4.x it read the settings of the
  `ClassGraph` that made it, so configuring that `ClassGraph` again after `scan()`, to run another
  scan, changed what the earlier `ScanResult` returned. Now `scan()` takes a copy of the settings. In
  the same way, a `Classpath` keeps the settings its `ClasspathFinder` had when `find()` was called.
* **A `!` in the name of an entry within a jarfile, or in a path passed to
  `ScanResult#getResourcesWithPath(String)`, is always an ordinary character.** 4.x sometimes read it
  as a nested jarfile separator, depending on which files existed on the host, so an entry
  `ab:c!d/./e.txt` could be reported as `ab:c!/d/e.txt`; it is now always reported as
  `ab:c!d/e.txt`.
* **Running out of memory or stack while opening a classpath element fails the scan.** If the JVM
  throws an `OutOfMemoryError` or a `StackOverflowError` while a classpath element is being opened,
  `scan()` now throws that error. 4.x caught it, skipped the classpath element, and went on with a
  scan that was missing it. The same now holds when such an error is thrown while a classloader's
  classpath is read by reflection, for example from a call to its `getURLs()` method: 4.x took the
  classloader to have no classpath and returned a scan result without those entries.
* **A symbolic link to a directory no longer hides the directory it links to.** When scanning a
  directory, 4.x skipped any directory it had already scanned by another path, so a link that sorted
  before its target hid the target's classes, which were then reported only under the link's path.
  Now the files under a linked directory are reported under the link's path as well as under their
  real path. Only a link to a directory that the link is itself inside is not followed, which is what
  stops a cycle.
* **`ClassInfo#isEnum()` matches `Class.isEnum()`.** It is now false for the anonymous class that
  holds the body of an enum constant (`Op$1` for the constant `PLUS { ... }` of an enum `Op`), which
  has the `ACC_ENUM` flag but is a subclass of the enum, not an enum type. So
  `ScanResult#getAllEnums()` and `ClassInfoList#getEnums()` no longer list those classes, and
  `getEnumConstants()` on one throws `IllegalStateException`. To test the raw `ACC_ENUM` flag, use
  `(classInfo.getModifiers() & 0x4000) != 0`.
* **`ClassInfo#getMethodInfo("<init>")` and `#getMethodInfo("<clinit>")` return only the class's own
  entries.** Constructors and static initializer blocks are not inherited, so these now return the
  same lists as `getDeclaredMethodInfo("<init>")` and `getDeclaredMethodInfo("<clinit>")`. 4.x also
  returned those of the superclasses and interfaces, wherever the class had none with the same
  descriptor. Use `getConstructorInfo()` for constructors. In the same way,
  `ClassInfo#hasDeclaredMethod(String)` and `#hasMethod(String)` now return true for `"<init>"` or
  `"<clinit>"` exactly when `getDeclaredMethodInfo` with that name is not empty; 4.x returned false
  for both names, since it looked only at the methods that are not constructors or static
  initializer blocks.
* **A scanned class's modifiers come only from its own classfile.** `ClassInfo#getModifiers()`,
  `isInterface()`, `isAnnotation()`, `isAbstract()`, `isFinal()`, `isPublic()`, `isProtected()` and
  `isPrivate()` now reflect only the class's own classfile, plus the access level and `static` from
  its own `InnerClasses` entry. 4.x also merged in what other classfiles said about the class, and
  those may have been compiled against an older version of it. A nested class that is not scanned
  takes its modifiers from the `InnerClasses` entry of its enclosing class, when that class is
  scanned. `ClassInfo#isImplementedInterface()` is now false for a class that is not an interface or
  an annotation, even if some classfile names it in an `implements` clause, and
  `ScanResult#getAllInterfaces()` no longer lists such a class. The reserved access flag bits, which
  the JVM ignores, are now dropped: only the bits `0xF631` of a class's access flags and `0x761F` of an
  `InnerClasses` entry are kept. 4.x kept the reserved bits, so for example the `java.lang.invoke`
  `Holder` classes of `java.base`, whose access flags are `0x0032`, were reported as private, where
  `Class#getModifiers()` reports them as final with package access.
* **A nested class that a classfile only refers to no longer gets a `ClassInfo`.** A compiler writes
  an `InnerClasses` entry for every nested class that a classfile names anywhere, even only in the type
  of a field or of a method parameter. 4.x created a `ClassInfo` for the class of every such entry and
  for its enclosing class, so a class with a field of type `Map.Entry` brought `java.util.Map` and
  `java.util.Map$Entry` into the class graph, although a field of type `String` did not bring in
  `String`. 6.x uses only the entries for the class itself, for the member classes nested in it, and
  for the enclosing classes of the class and of its superclass, interfaces and annotations. So unless
  the nested class was scanned itself, `getClassInfo()` now returns null for a nested class that a
  scanned class names only in a type descriptor or type signature, as it does for a top-level class:
  in `ClassRefTypeSignature#getClassInfo()`, in `AnnotationInfo#getClassInfo()` for an
  annotation-valued parameter, and in `AnnotationClassRef#getClassInfo()` for a nested class.
  `MethodInfo#getThrownExceptions()` leaves out such a class too; `getThrownExceptionNames()` still
  lists it. Call `ClassGraph#enableInterClassDependencies()` to get a `ClassInfo` for every class that
  a scanned class refers to, nested or not, linked to its enclosing classes. Relatedly,
  `java.lang.invoke.MethodHandles$Lookup`, which every class that uses `invokedynamic` refers to, is
  now nested in `MethodHandles` whenever it has a `ClassInfo`. 4.x reported it as a top-level class,
  even in a scan of `java.lang.invoke`.
* **`getClassDependencies()` reports what the class's own classfile references.**
  `ClassInfo#getClassDependencies()`, `ScanResult#getClassDependencyMap()` and
  `#getReverseClassDependencyMap()`, and the dependency graph that `GraphVizDotFile` draws from them,
  now list the classes named by the class's own classfile: its supertypes, its constant pool and type
  signature, its declared fields, methods and constructors (including constructor parameter types),
  the annotations directly on it, and the default values of an annotation's parameters. They no
  longer include the dependencies of inherited members, of inherited `@Inherited` annotations, or of
  the meta-annotations of its annotations; ask those classes for theirs. They now also include the
  classes named in the method type of a lambda or method reference (a `CONSTANT_MethodType`
  constant), and the element classes of array-typed fields that the class reads or writes.
* **`MethodInfo#getMinLineNum()` and `#getMaxLineNum()` ignore line 0.** A `LineNumberTable` entry
  for line 0 means no line. 4.x counted it unless it came first, so a method whose entries were 5, 7
  and 0 reported the lines 0 to 7. Such entries are now ignored, and a method with no other entries
  reports 0 for both, as before.
* **There is one `ModuleInfo` per classpath element that holds a module.** `ScanResult#getModuleInfo()`
  now lists a module name more than once when two classpath elements have that name, for example two
  versions of a jarfile that declare the same `Automatic-Module-Name`, each with its own location,
  classes, packages and `ModuleReference`. 4.x merged them into one `ModuleInfo`, located at whichever
  was linked first. `ScanResult#getModuleInfo(String)` returns the first of them in scan order, which
  puts the module path before the classpath. `ModuleInfo#getPackageInfo(String)` returns the
  `PackageInfo` of the whole scan, so for a package split across modules its `getClassInfo()` lists
  the classes of every module; to list one module's classes in the package, call
  `moduleInfo.getClassInfo().filter(ci -> ci.getPackageName().equals(packageName))`.
* **Closing a `ScanResult` no longer empties the collections it returned.** In 4.x,
  `ScanResult#close()` cleared the `ResourceList` returned by `getAllResources()` and the map returned
  by `getAllResourcesAsMap()`, so a caller that still held either one saw it become empty. Both are
  now left as they were: they still list every `Resource`, but opening or reading one of them throws
  `IllegalStateException`, since the `ScanResult` it came from is closed. If your code relied on the
  list being empty after `close()`, for example as a sign that the scan result had been closed, test
  `ScanResult#isClosed()` instead.
* **Classpath entry paths are resolved as the JVM resolves them.** Each of these changes which
  directory or jarfile an entry names, or whether it is found at all:
  * A `..` segment is resolved by the filesystem, not removed as text. Given the symbolic link
    `link -> real/other`, the entry `link/../classes` names `real/classes`, as it does for the JVM's
    own classloader; 4.x resolved it to `classes` beside the link.
  * An empty classpath entry names nothing. 4.x resolved it against the current directory, and so
    scanned the whole directory tree below it. The entry `/` names the root directory, and on Windows
    `C:\` names the root of drive C; 4.x resolved both against the current directory.
  * Off Windows, an entry such as `C:/a/b` is a relative path, not a URL with the scheme `C:`. A URL
    scheme has at least two characters, and may contain digits, so `s3:` and `vfs2:` are recognized as
    schemes, which 4.x did not do.
  * `file://localhost/tmp/a` names `/tmp/a`, since `localhost` means the local machine (RFC 8089);
    4.x looked for `/localhost/tmp/a`. On Windows it names the UNC path `//localhost/tmp/a`, as
    `Path.of(URI)` does there.
  * A URL with an empty authority keeps the slash that begins its path: `custom:///a/b` is no longer
    turned into `custom://a/b`, which names `a` as the host. A classpath element with a custom scheme
    is reported under that scheme, where 4.x reported `custom:/dir/x.jar` as
    `file:custom%3a/dir/x.jar`.
  * An entry whose path a URI cannot hold, such as a path with a space in it or any Windows path with a
    backslash, is no longer dropped when a package root is stripped from it.
* **A resource below a package root within a jarfile has a URI that resolves.** For the classpath
  entry `app.jar!/BOOT-INF/classes`, `Resource#getURI()` returned
  `jar:file:/.../app.jar!/BOOT-INF/classes!/hello/Hello.class`, with a second `!/` although there is
  only one jarfile. A package root is a directory within the jarfile, so the resource is now separated
  from it by `/`.
* **The same file reached by two different paths is scanned once.** A jarfile reached through a
  symbolic link and by its real path, by two names that differ only in case on a filesystem that
  ignores case (as the module path and the classpath often do on macOS and Windows), or by a URL whose
  scheme is written in a different case (`S3://` and `s3://`), is one classpath element. 4.x scanned
  it twice and reported its resources twice.
* **A Spring Boot 3.2 or later executable jar is scanned.** Since 3.2, Spring Boot's classloader names
  the entries of an executable jar with its own `nested:` URL scheme, as in
  `jar:nested:/path/to/app.jar/!BOOT-INF/lib/dependency.jar!/`. 4.x read those URLs as relative file
  paths and found no classes at all.
* **The classpath order no longer depends on the order the filesystem lists a directory in.** The
  jarfiles of an automatic lib directory (`lib/`, `BOOT-INF/lib/`, `WEB-INF/lib/` and the others), and
  the JRE's own `lib` and `ext` jarfiles, are sorted by file name, so which of two jarfiles holding the
  same class is reported first no longer varies between machines and between runs. The jarfiles of a
  `lib/*` wildcard entry keep the order the directory lists them in, as they do for the java
  launcher. In the same way,
  `ScanResult#getPackageInfo()` and `#getModuleInfo()` return lists sorted by name, where 4.x returned
  them in hash order.
* **A wildcard classpath entry such as `lib/*` adds only jarfiles**, the entries whose names end in
  `.jar` or `.JAR`, as the java launcher does. 4.x added every entry of the directory, including
  subdirectories, zipfiles and other files.
* **A jarfile named by the `Class-Path` of more than one jarfile keeps its position in each.** 4.x
  gave such a jarfile the lowest of its positions under every jarfile that named it, and a jarfile
  that was also on the top-level classpath was ordered ahead of its siblings, so which copy of a class
  was reported first could depend on which scan thread finished first
  ([#810](https://github.com/classgraph/classgraph/issues/810)).
* **A classpath element nested in another is not scanned twice.** With the elements `/a/classes`,
  `/a/classes-extra` and `/a/classes/sub`, 4.x did not see that `/a/classes/sub` is inside
  `/a/classes`, because `/a/classes-extra` sorts between them, and reported the resources of
  `/a/classes/sub` twice.
* **A jarfile whose name contains `---` is matched by its whole name.** ClassGraph names the
  temporary files it extracts `ClassGraph--<random>---<name>`, and 4.x cut every path at a `---`,
  so `x---y.jar` was matched against `acceptJars()` and `rejectJars()` as `y.jar`, and a jarfile with
  `---` in a path within it matched no criterion and was skipped. Only a name that starts with
  `ClassGraph--` is cut now.
* **`META-INF/versions/` is read as a multi-release prefix only in a multi-release jarfile**, one
  whose manifest has `Multi-Release: true`, as the JVM reads it. In any other jarfile, 4.x let an
  entry under `META-INF/versions/N/` hide the entry of the same path outside it. Conversely, a package
  root or a nested jarfile that exists only under a version prefix, such as `app.jar!/WEB-INF/classes`
  when all its classes are versioned, is now found; 4.x reported that the path did not exist.
* **`rejectClasspathElementsContainingResourcePath()` rejects the whole classpath element.** In 4.8.150
  to 4.8.189 it rejected nothing, since it compared the reject criteria with the element's own
  absolute path.
* **The application classpath is searched at the application classloader's position.** 4.x added the
  `java.class.path` entries after every classloader, so a class both on the application classpath and
  in a child classloader that delegates parent-first was reported from the child, although the JVM
  loads the application classloader's copy. `ignoreParentClassLoaders()` now also keeps the
  application classloader's own entries when the application classloader is one of the classloaders
  being scanned; 4.x dropped them.
* **A module layer named directly keeps the position its name gives it.** 4.x could list a layer more
  than once when it was reachable from more than one named layer, so naming a parent layer ahead of its
  child had no effect. Now a layer is reached through `ModuleLayer#parents()` only if it was not named.
* **Classloaders are no longer merged or repeated.** A classloader that more than one handler can
  handle is listed once, where 4.x listed it once per handler. Two different classloaders that are
  `equals()` to each other, as TomEE's `CxfContainerClassLoader` is to the `TomEEWebappClassLoader` it
  delegates to ([#515](https://github.com/classgraph/classgraph/issues/515)), are both scanned; 4.x
  kept only one, and ran the other one's handlers on it.
* **Container classloaders reveal more of their classpath**, so a scan can find classes that 4.x did
  not: Uno-Jar's extra entries in the `uno-jar.class.path` system property; the location of a JBoss
  `ResourceLoader` wrapped by another, such as a `FilteredResourceLoader`; the `Content` that a Felix
  `Content` with no file of its own delegates to; and the fragments of an Equinox bundle. The extra
  entries of Uno-Jar and One-Jar are split only at `|`, so an entry whose name contains the path
  separator is no longer lost.
* **An unrecognized classloader no longer adds a `jrt:/` element for every module of the JDK.** For a
  classloader with no parent whose classpath ClassGraph could not read, 4.x added one bogus
  `jrt:/<module>` classpath element per module of the runtime image (21 of them on JDK 26).
* **More jarfiles can be read.** Zipfiles that the JDK reads but 4.x misread, or could not open: a
  zipfile larger than 4GB (4.x misread the Zip64 extra field); an entry name in IBM Code Page 437,
  which zip tools such as Windows Explorer and Info-ZIP write for a name that is not marked as UTF-8
  (4.x decoded every name as UTF-8); a zipfile comment longer than 65514 bytes, or one containing the
  bytes `PK\x05\x06`; a manifest whose name has been lower-cased (the JDK matches
  `META-INF/MANIFEST.MF` in any case); and an Info-ZIP Unicode path field of a version other than 1,
  which is now ignored, as the JDK ignores it. Entry times are read from the 4-byte Unix timestamp
  field (4.x read 8 bytes, and fell back to the MS-DOS time), and an MS-DOS time in September to
  December is no longer read as January to April, nor in a non-Gregorian calendar of the default
  locale. The `Class-Path` of a jarfile named by a URL is resolved against that URL, where 4.x
  found none of its jarfiles.
* **A classfile named `Foo.CLASS` is scanned as the class `Foo`**, as its name differs from
  `Foo.class` only in case. 4.x failed the whole scan. `module-info.class` and `package-info.class`
  must still be spelled exactly so.
* **Fixes to the class graph.** Each of these changes a result:
  * `ClassInfo#getTypeDescriptor()` lists only the class's direct superinterfaces; 4.x listed every
    interface reachable from it.
  * A type variable declared by a class, as in `class C<T extends Number, U extends T>` or
    `class C<T> extends ArrayList<T>`, can be resolved; 4.x could not resolve one at all.
  * An annotation that annotates itself is listed once; 4.x listed it a second time as its own
    meta-annotation.
  * `java.lang.Object` no longer extends itself, so `getSubclasses()` of `Object` no longer lists
    `Object`.
  * The parameter annotations of a method with no annotations of its own are followed when scanning
    is extended to annotation classes; 4.x skipped them.
  * A class named once by a type descriptor and once by its name has one `ClassInfo`; 4.x made two.
  * `ClassInfoList#exclude()`, `AnnotationInfoList#filter()` and `#getRepeatable()` keep the record
    of which classes or annotations are direct, so `directOnly()` on their result returns only the
    direct ones.
  * A `Class`-valued annotation element stored as a `CONSTANT_Class`, as the JVM specification
    describes, is read. 4.x expected the `CONSTANT_Utf8` that javac writes, and dropped the class.
  * When one declaration carries both `RUNTIME` and `CLASS` retention type annotations, both are
    listed; 4.x listed only the `CLASS` ones.
  * `ScanResult#getArrayClassInfo()` no longer adds the array class to the scan result, so
    `getClassInfo()` and `getAllClassesAsMap()` do not return it afterward.
  * A `ConstantValue` attribute on a non-static field that does not fit the field is ignored, as the
    JVM ignores it; 4.x dropped the class or misread the rest of it.
  * Annotation parameter values are ordered by their natural order in `compareTo()`, so `9` sorts
    before `10`; 4.x compared their string forms.
  * An automatic module name is not derived from a jarfile name that the JDK would reject (with an
    empty part, a part that starts with a digit, or a part that is a Java keyword).
  * `rejectModules()` with system modules enabled leaves out only the modules it names; in 4.x,
    `enableSystemJarsAndModules().rejectModules("jdk.compiler")` scanned no system module at all.
  * `MethodInfo#isDefault()` is true only for a public, non-abstract, non-static interface method;
    4.x returned true for any interface method with a body, including private and static ones.
  * `ClassInfo#getFieldInfo()` searches a class, then its direct superinterfaces, then its
    superclass, and so on up, as the JVM resolves fields (JVMS 5.4.3.2). 4.x searched the class, then
    every interface it implements, including those its superclasses implement, then its superclass,
    so a field of an interface implemented by the superclass hid a field of the same name declared by
    the superclass itself.
  * `TypeSignature#equalsIgnoringTypeParams()` compares the suffixes of a class reference, so
    `Outer<T>.A` and `Outer<T>.B` are not equal, and ignores type annotations on type variables.
  * A repeated annotation on a private field or method, or on a parameter of a private method, no
    longer makes `getClassesWithFieldAnnotation()`, `getClassesWithMethodAnnotation()` or
    `getClassesWithMethodParameterAnnotation()` return the subclasses of its class, since a private
    member is not inherited.
  * A method type signature that does not parse is treated as absent: `MethodInfo#getParameterInfo()`
    and `#toString()` use the type descriptor, where 4.x threw `IllegalArgumentException`, which failed
    a scan with `enableInterClassDependencies()`. `getTypeSignature()` still throws.
  * With `enableInterClassDependencies()`, an illegal class name in the constant pool, such as `Q;`,
    is logged and left out of the dependencies, and the class is kept; 4.x failed the scan or dropped
    the class.
  * A type signature whose type arguments nest more than 100 deep is treated as a signature that does
    not parse, a classfile whose annotation values nest more than 255 deep is skipped, and a classfile
    longer than 64MB is skipped. 4.x could fail the scan with `StackOverflowError` or
    `OutOfMemoryError` on such a classfile.
* **Temporary files are readable only by their owner.** A nested jarfile too large to hold in memory,
  or a jarfile downloaded from a URL, is written to a temporary file. In 4.x that file had the default
  permissions, which usually let every local user read it in a shared `/tmp`; it is now mode 0600 on
  POSIX systems, and on Windows it takes the access control list of the temporary directory.
* **Interrupting a thread no longer breaks a jarfile for the other threads.** Unless memory mapping is
  enabled, all reads of a jarfile share one `FileChannel`, and the JDK closes the channel when an
  interrupted thread reads from it, so in 4.x every later read of that jarfile failed with
  `ClosedChannelException`. Now the interrupted thread gets an `InterruptedIOException`, and the other
  threads go on reading. An interrupted scan throws, where 4.x could finish the scan and return a
  `ScanResult` that was missing a classpath element.

## Step 9: Rebuild and test

1. Build the project. Fix any remaining compile errors using the tables above.
2. Run your test suite.
3. If any test compares against stored expected output (`.dot` files, `toString()` output, ordered
   classpath listings, lists of subclasses or annotations), check the failures against
   [Step 8](#step-8-review-the-changes-that-compile-but-behave-differently) before regenerating the
   expected values, so that you are accepting an intended change rather than papering over a real one.
4. Turn on `ClassGraph#verbose()` for one run and read the log. It reports the classpath elements in
   the order they will be scanned, which is the quickest way to see whether the scan is finding what
   it did before.

## Optional: adopt the new capabilities

None of these are needed to port, but they are the reason for several of the changes above.

### Find the classpath without scanning

`classgraph-classpath` is now usable on its own, without pulling in the scanner. It reports the
classpath elements in the order the classloaders would search them, the modules split into system and
non-system, and the module path switches the JVM was launched with:

```java
try (Classpath classpath = new ClasspathFinder()
        .enableNonSystemModules().enableClasspath().find()) {
    for (ClasspathEntry entry : classpath) {
        System.out.println(entry.getLocation());
    }
}
```

`ClasspathFinder` obeys the same
[nothing is searched unless it is enabled](#the-biggest-change-nothing-is-scanned-unless-it-is-enabled)
rule as `ClassGraph`, and has the same source-enabling methods (`enableClasspath`,
`enableClassLoaders`, `enableClasspathEntries`, `enableSystemModules`, `enableNonSystemModules`),
the same module layer methods (`enableModuleLayers`, `enableDetectedModuleLayers`,
`ignoreParentModuleLayers`), and the same other options (`ignoreParentClassLoaders`,
`registerClassLoaderHandler`, `allowURLScheme`, `denyURLScheme`, `disableNestedJarScanning`,
`disableMultiReleaseVersions`, `setMaxBufferedJarRAMSize`, `verbose`, `enableRealtimeLogging`),
plus `filterClasspathEntries` in place of the classpath element filters, and finds classpath elements
from the same custom container classloaders: Spring Boot, Tomcat, JBoss, WebLogic, Quarkus and the
rest.

The classpath it returns is the full, expanded classpath: the jarfiles in a classpath element's
automatic lib dirs (the ones the classloader it came from loads from without listing them, such as
`WEB-INF/lib/` for a Tomcat webapp), and the entries of its manifest's `Class-Path` and
`Bundle-ClassPath` attributes, followed recursively, each reported directly after the element that
declared it. A directory is expanded the same way a jarfile is, so an exploded jarfile declares the
same children the jarfile it was exploded from did, and a child named by a relative path is resolved
beside the element that declared it, in whatever `FileSystem` that element lives in.

Reading those manifests means opening the classpath elements, so `Classpath` is `AutoCloseable`; the
entries can still be read after it has been closed. While it is open, those elements are open too,
so `Classpath#getVfs()` hands back the
[virtual filesystem](#read-directories-jarfiles-and-modules-without-scanning) they were read through,
so `ClasspathEntry#open(Vfs)` reads a classpath element without opening it a second time.

It reports where classes and resources *would be* loaded from, so an element that is there but cannot
be opened (a file with a `.jar` name that is not a zipfile, say) is still reported, and a nested jar is
reported in the `outer.jar!/inner.jar` form. An element that is not there at all, or cannot be read, is
logged and left out. `ClassGraph#getClasspathFiles()` and friends list only the elements that were
scanned, and give the outermost jarfile for a nested jar, so they remain the ones to use when you need
real files.

### Read directories, jarfiles and modules without scanning

`classgraph-vfs` is a read-only virtual filesystem: the storage layer ClassGraph scans through, now
usable on its own. It reads a directory, a jarfile or a module through one interface, however the
thing was named, and it reads a jarfile nested inside another jarfile (as produced by Spring Boot and
other executable-jar formats) without extracting it to a temporary directory first:

```java
try (Vfs vfs = new Vfs()) {
    VfsRoot root = vfs.open("outer.jar!/lib/inner.jar");
    for (VfsEntry entry : root) {
        System.out.println(entry.getPathFromRoot() + " (" + entry.getLength() + " bytes)");
    }
}
```

`Vfs#open` accepts a path string, a `File`, a `Path` in any filesystem provider, a `URI`, a `URL`, a
`ModuleReference`, an `InputStream`, or a `byte[]`, and returns a `VfsRoot` in every case. Nested
jarfiles are named by separating each jarfile from the one that encloses it with `"!/"`, to any depth;
a trailing `"!/"` section naming a directory rather than a jarfile is used as the package root
(`"spring-boot-app.jar!/BOOT-INF/classes"`), so entry names are reported relative to it. An entry's
content is read with `VfsEntry#open()`, `#openChannel()`, `#read()`, `#load()` or `#loadAsString()`,
and `VfsRoot#asFileSystem()` presents any root as a read-only `java.nio.file.FileSystem`, so a library
that takes a `Path` can read a nested jarfile or a module without knowing that is what it has. The
library also registers a `cgvfs:` URL scheme, so `FileSystems#newFileSystem(URI, Map)` opens any of
the same things by URI, and `Vfs#openModule(String)` opens a module by name rather than by
`ModuleReference`.

The filesystem view can also be wrapped: `vfs.open(root.asFileSystem().getPath("/"))` opens a
directory backed by that view, and the resulting root can be wrapped again. The source filesystem
is borrowed and must remain open while the wrapper is used; closing the wrapper does not close
the source. Closing a borrowed `asFileSystem()` view closes the streams, channels and directory
streams opened through that view, but leaves its root open, so a fresh view can be requested.
`VfsPath#toUri()` returns the `file:`, `jar:` or `jrt:` URI of the underlying storage, and
`VfsPath#toCgvfsUri()` the `cgvfs:` URI of the path. A borrowed view is not registered for
provider lookup, so its `cgvfs:` URI alone does not reopen it: retain its `Path`, or open the
filesystem with `FileSystems#newFileSystem` when URI-to-path lookup is needed.

Directory entries, encrypted entries and entries stored with an unsupported compression method are not
reported, and for a multi-release jarfile only the newest version of each entry the running JVM can
use is reported, unless the `Vfs` was constructed with multi-release versioning disabled. Settings
are passed as a `VfsSpec`, whose setters chain, so this is
`new Vfs(new VfsSpec().disableMultiReleaseVersions())`. The `Vfs` copies the `VfsSpec` when it is
constructed, so a later change to the `VfsSpec` applies only to a `Vfs` constructed afterward;
`Vfs#getVfsSpec()` returns that copy, whose setters throw `IllegalStateException`, and
`VfsSpec#copy()` returns a copy that can be changed. The `Vfs` owns every root it opened, and
each root owns the file handles, memory mappings and temporary files behind it, so the `Vfs` must be
closed, and it must stay open for as long as its entries are being read; a single root can be closed
early, to release what it holds while the `Vfs` stays open. It is also safe to use from many threads at once, unlike
`java.util.zip.ZipFile`, which serializes every public method on the instance monitor.

`VfsRoot#getEntry(name)` returns the entry if a file with that name is present, whether or not the
process can read it; reading a file it cannot read throws `IOException`. A directory root remembers
the entries it has listed or looked up, and on Windows the listings of the directories it has looked
entries up in, so an entry it returns may name a file deleted since, and reading that throws
`IOException` too. `VfsRoot#getEntryCaseInsensitive(name)` returns the entry stored
under exactly that name if there is one, and otherwise the first entry whose name matches with case
ignored. Except on Windows (and on macOS below JDK 24, for 5.x), directory roots keep handles open on the directories they read files in,
at most 256 for the whole process, until the root is closed or the handle is needed for another
directory; see [Lifetime and closing](https://github.com/classgraph/classgraph/wiki/Vfs-API#lifetime-and-closing).

The scanner and the virtual filesystem are not separate worlds. `Resource#getVfsEntry()` returns the
`VfsEntry` that a scanned resource is read from, so everything above is available for a resource the
scanner found (reading it as a channel, addressing it as a `Path`, asking for its compressed size),
without opening anything a second time.

See the [Vfs API](https://github.com/classgraph/classgraph/wiki/Vfs-API) for the full reference.

### Teach ClassGraph about a classloader it does not know

`ClassLoaderHandler` is now public API, and you can register your own. In 4.x the set of handlers was
a fixed internal registry that a project could not add to, so a container ClassGraph had never seen
had to be worked around by naming its classpath entries by hand:

```java
try (ScanResult scanResult = new ClassGraph()
        .registerClassLoaderHandler(new MyClassLoaderHandler())
        .enableClasspath()
        .enableClassInfo()
        .scan()) {
    // ...
}
```

The same method is on `ClasspathFinder`, for finding the classpath without scanning. A handler says
which classloader classes it can handle, where each one sits in the delegation order, and which
classpath entries it contributes; two more methods say which package root and lib directory the
classloader looks for *within* each entry it contributes, and both default to none, since almost no
classloader looks for either. Each of those is a relative directory path ending in `/`, such as
`"WEB-INF/classes/"`; ClassGraph reads a backslash as a slash, removes leading slashes, resolves `.`,
`..` and empty segments, and drops a prefix that names no directory, such as `""` or `"../"`. Do
not keep the `ClasspathOrder` passed to `findClasspathOrder` after the call returns: an entry added
later is not recorded with the handler's prefixes, and may not be seen. Check first whether you
need one at all: a `URLClassLoader` subclass is read automatically, and needs a handler of its own
only if it searches its classpath in a different order. When more than one handler can handle the
same classloader, only the handlers that name the most specific classloader class are used, so a
handler that names a subclass of
`URLClassLoader` replaces the built-in `URLClassLoader` handler rather than running alongside it, and
has to add the classloader's own URLs itself. A handler you registered is never dropped this way.

See
[Teach it about a classloader it does not know](https://github.com/classgraph/classgraph/blob/main/classgraph-classpath/README.md#teach-it-about-a-classloader-it-does-not-know)
in the `classgraph-classpath` README for a worked example.

### Smaller additions

* `ScanResult#isClassInfoEnabled()`, `#isFieldInfoEnabled()`, `#isMethodInfoEnabled()`,
  `#isAnnotationInfoEnabled()`, `#isInterClassDependenciesEnabled()`, `#isExternalClassesEnabled()`,
  `#isFieldVisibilityIgnored()` and `#isMethodVisibilityIgnored()`, so you can ask a `ScanResult`
  what the scan was configured to collect, rather than having to pass that alongside it.
* `ClassMemberInfo#getClassDependencies()` (inherited by `FieldInfo` and `MethodInfo`), which returns the
  classes referred to by a single field or method.
* `ClassInfoList#getAssignableTo(Class<?>)` and `#getAssignableTo(String)`, so you no longer have to
  look the `ClassInfo` up first and handle the case where it was not found.
* `ScanResult#getAllAnnotationsOnClass(Class)` and `#getDirectAnnotationsOnClass(Class)`, matching the
  `Class<?>` / `String` overload pair the rest of the query API offers.
* `MethodParameterInfo#isVarArgs()` and `#getIndex()`.
* `PackageInfo` and `ModuleInfo` now have the full twelve-method annotation surface, including
  `getAllAnnotationInfoRepeatable(...)` and `getDirectAnnotationInfoRepeatable(...)`.
* The abstract type signature classes (`HierarchicalTypeSignature`, `TypeSignature`, `ReferenceTypeSignature`
  and `ClassRefOrTypeVariableSignature`) are sealed, so a pattern `switch` over a `TypeSignature` can list every
  subclass and needs no `default` case. `ClassMemberInfo` is sealed too, so a pattern `switch` over
  one can list `FieldInfo` and `MethodInfo` with no `default` case.

## Appendix A: internal package moves

ClassGraph's internal classes used to live under a top-level `nonapi` package. Each library's
internals now sit in a package named `internal` under that library's own package, exported only to
the ClassGraph libraries above it. The core library is the exception: nothing is layered on top of
it, so its internals need no export at all, and are package-private in `io.github.classgraph`.

These packages moved, though not every class in them survived the move:

| Was | Is now |
| --- | --- |
| `nonapi.io.github.classgraph.reflection` | `io.github.classgraph.base.internal.reflection` |
| `nonapi.io.github.classgraph.recycler` | `io.github.classgraph.vfs.internal.recycler` |
| `nonapi.io.github.classgraph.fastzipfilereader` | `io.github.classgraph.vfs.internal.zip` |
| `nonapi.io.github.classgraph.fileslice` | `io.github.classgraph.vfs.internal.slice` |
| `nonapi.io.github.classgraph.fileslice.reader` | `io.github.classgraph.vfs.reader`, now public API |
| `nonapi.io.github.classgraph.classloaderhandler` | `io.github.classgraph.classpath.internal.classloaderhandler` |
| `nonapi.io.github.classgraph.types` | `io.github.classgraph`, package-private |
| `nonapi.io.github.classgraph.json` | *(deleted; see [JSON serialization](#json-serialization))* |

`NestedJarHandler`, which opened jarfiles and nested jarfiles for a scan, is gone; the public
[virtual filesystem](#read-directories-jarfiles-and-modules-without-scanning) does that job, so open
a jarfile, nested jarfile or module with `Vfs#open` instead. `ZipFileSlice`, `FileSlice`,
`RecycleOnClose` and `Resettable` are gone too. In the public API, a `VfsRoot` and its `VfsEntry`
objects take the place of the zipfile and file slices.

`Parser` and `ParseException` were renamed `TypeSignatureParser` and `TypeSignatureParseException`
when they moved, since parsing type signatures is all they do.

The readers are the one exception to "internals moved to an `internal` package": they are useful on
their own, so `io.github.classgraph.vfs.reader` is exported, and `RandomAccessReader`,
`SequentialReader` and the four classes that implement them are public API. Three things changed in
the contract of the two bulk `read` methods, `read(long srcOffset, byte[] dstArr, int dstArrStart,
int numBytes)` and its `ByteBuffer` twin:

* **A destination with no room left now returns 0, where 4.x returned -1, and a read that runs past
  the end of the content now stops there instead of throwing.** In 4.x, -1 usually meant "there is
  nowhere to put it" (the Javadoc said only "-1 if no more bytes could be read"), and a read whose
  `srcOffset + numBytes` went past the end of the content threw an `IOException` without reading
  anything, so a caller copying in blocks had to know the length of the
  content in advance. Now a read copies whatever is left, up to `numBytes`, and returns that count,
  and only a read that starts at or past the end of the content returns -1.

  **A caller has to handle that 0**, as it does for `InputStream.read(byte[], int, int)`, which also
  returns 0 for a read with no room: -1 means the end of the content was reached, 0 means the end of
  the destination was reached, so a read-copy loop must break on 0. Continuing until -1 loops
  forever, reading 0 bytes each time.
* **A start offset outside the destination now throws an `IOException`, from every reader.** In 4.x
  a start past the end of the destination returned -1, and a negative one threw, but what it threw
  depended on which reader you had: an `IOException` from the array-backed reader, an unchecked
  `IllegalArgumentException` from the two buffer-backed ones. Returning 0 for these instead would be
  worse than either, since there is no amount of room the caller could make that would let the call
  succeed, so the loop above would spin forever; the caller has a bug, and is told so.
* **A read that would copy nothing still checks its arguments.** A negative source offset or
  number of bytes, or a read-only `ByteBuffer` destination, now throws an `IOException` even when the
  number of bytes is zero or the destination is full. 4.x returned 0 for a read of zero bytes without
  looking at the other arguments, so an overflow in the caller's length arithmetic went unnoticed.

Two more things changed in the `ByteBuffer` overload alone:

* **It no longer moves the destination's position or limit.** In 4.x it positioned the destination
  and narrowed its limit to the end of what it wrote, and left them there, so the buffer came back
  with a position and a limit the caller never set, and the next read had to open the limit back up
  before it could position past it. It is now an absolute transfer, like
  `ByteBuffer.put(int, byte[], int, int)`: it writes at the index it is given and touches neither the
  position nor the limit. A caller that wants the position advanced over what was read, the way a
  `SeekableByteChannel` advances it, has to do that itself:

  ```java
  int dstStart = dstBuf.position();
  int numBytesRead = Math.max(reader.read(srcOffset, dstBuf, dstStart, dstBuf.remaining()), 0);
  dstBuf.position(dstStart + numBytesRead);
  ```

* **The destination's room is now measured by its limit, not its capacity.** An absolute transfer is
  bounded by the limit, and a caller that lowered the limit did so to say that the bytes past it are
  not to be written. So a read fills only up to the limit, a read starting exactly at the limit
  returns 0 (the destination is full), and a start index between the limit and the capacity is
  outside the destination and throws an `IOException`, as any other out-of-bounds start does. 4.x
  measured against the capacity and would write past the limit.

The four-argument `RandomAccessByteBufferReader(ByteBuffer, long, long, AtomicBoolean)` constructor
is now `RandomAccessByteBufferReader(ByteBuffer, long, long, ByteOrder, BooleanSupplier)`; pass
`ByteOrder.LITTLE_ENDIAN` to keep the 4.x byte order, and `isReleased::get` for the flag. Each
random-access reader also has a constructor that takes a `ByteOrder`. The constructors without one
keep the 4.x byte order: little-endian for the three random-access readers, big-endian for
`RandomAccessOrSequentialReader`.

`ClassfileReader` moved here too, renamed `RandomAccessOrSequentialReader`: it reads content that
may or may not be seekable, buffering as much of a stream as has been read, and reading classfiles
is only its most common use. It is the one reader with a 2GB limit, since it buffers into a
`byte[]`; the others read straight from their backing array, buffer or file, and are limited only by
what that holds. The constructor `RandomAccessOrSequentialReader(VfsEntry, ByteOrder, int maxLength)`
sets a lower limit, for content whose format bounds its size; a read or skip past it throws
`IOException`. A scan reads classfiles with a limit of 64MB, so a crafted classfile that declares a
huge attribute is logged and skipped, rather than making each scanning thread buffer up to 2GB.
Its `currPos()` method is now `position()`, and is declared by `SequentialReader`, so code that
holds only a `SequentialReader` can find out where it is. `RandomAccessOrSequentialReader` also adds
`position(int)`, which moves the read position back to any point already read, or forward.
Its constructors changed with it: `ClassfileReader(InputStream, Resource)` is now
`RandomAccessOrSequentialReader(InputStream)`, and `ClassfileReader(Slice, Resource)` is now
`RandomAccessOrSequentialReader(VfsEntry)`, so for a scanned resource pass `resource.getVfsEntry()`.
Neither constructor takes the `Resource` to close, and `close()` no longer closes a stream you pass
in: close the stream and the `Resource` yourself, after the reader. It implements `AutoCloseable`
rather than `Closeable`. `buf()` and `bufferTo(int)` are gone: the
reader buffers as much as each read needs, and `position(int)` reads ahead to any position.

The string reads changed as well. In 4.x, `readString(offset, numBytes)` decoded the modified UTF-8
that classfiles use, and `readString(offset, numBytes, replaceSlashWithDot, stripLSemicolon)` could
also turn `/` into `.` and strip a leading `L` and trailing `;`. Now `readString(offset, numBytes,
Charset)` decodes in any charset, `readStringModifiedUtf8(offset, numBytes)` decodes modified UTF-8,
and `readString(offset, numBytes)` decodes **standard** UTF-8. The two encodings differ only for the
NUL character, for characters outside the Basic Multilingual Plane, and for unpaired surrogates, so
code that reads classfile
strings with `readString(offset, numBytes)` still compiles and gives the same strings until it meets
one of those, and then gets U+FFFD replacement characters. Switch it to `readStringModifiedUtf8`.
The sequential reads changed the same way: `readString(numBytes)`, `readString(numBytes, Charset)`
and `readStringModifiedUtf8(numBytes)`. The two `boolean` flags have no replacement; apply them to
the returned string:

```java
// 4.x
String className = reader.readString(offset, numBytes, true, false);
```

```java
// 6.x
String className = reader.readStringModifiedUtf8(offset, numBytes).replace('/', '.');
```

If you implemented `RandomAccessReader` or `SequentialReader` yourself, the interfaces have new
abstract methods your class must add: `byteOrder()`, `readString(..., Charset)` and
`readStringModifiedUtf8(...)` on both, `length()` on `RandomAccessReader`, and `position()` on
`SequentialReader`. The `readString` overloads without a `Charset` are now `default` methods that
decode UTF-8, so remove your implementation of the 4.x `readString(offset, numBytes)` and
`readString(numBytes)`, which would otherwise override that default with a modified UTF-8 decoder,
and of the 4.x forms that take the two `boolean` flags, which no longer override anything.

The other four packages were split up, because each had collected classes belonging to different
libraries:

* **`nonapi.io.github.classgraph.utils`** was a grab bag. `Assert`, `CollectionUtils`,
  `ProxyingInputStream`, `StringUtils` and `VersionFinder` are in
  `io.github.classgraph.base.internal.utils`; the path and URL code (`FastPathResolver`,
  `FileUtils`, and `URLPathEncoder`, now `URLPaths`) is in
  `io.github.classgraph.base.internal.path`; and `LogNode` is now public API, in
  `io.github.classgraph.base`. Its static `logInRealtime(boolean)` is gone: a tree that writes out
  each entry as it is added is created with `new LogNode(true)`. `JarUtils` was three unrelated
  things under one name, so it is gone: splitting and joining path strings is `PathList` and
  reading their syntax is `PathSyntax`, both in `io.github.classgraph.base.internal.path`, converting between a classfile
  path and a class name is the package-private `ClassNames` in `io.github.classgraph`, and deriving
  a jar's automatic module name from its filename is the package-private `AutomaticModuleName` in
  `io.github.classgraph`. `LinkedIdentitySet` is package-private in
  `io.github.classgraph.classpath.internal`, since only the classpath finder uses it.
* **`nonapi.io.github.classgraph.concurrency`** held both shared machinery and the scanner's thread
  pool. `InterruptionChecker` and `SingletonMap` are used by every library, so they are in
  `io.github.classgraph.base.internal.concurrency`; `WorkQueue` and `AutoCloseableExecutorService`
  only ever run a scan, so they are package-private in `io.github.classgraph`. `SimpleThreadFactory`
  is gone: the worker threads are made with the JDK's `Thread.ofPlatform()` builder.
* **`nonapi.io.github.classgraph.scanspec`** held the settings of a scan, which are now split across
  the libraries that read them: `ScanSpec` is package-private in `io.github.classgraph`, the
  classpath and classloader settings are `ClasspathSpec` in
  `io.github.classgraph.classpath.internal`, the jarfile-reading settings are `VfsSpec` in
  `io.github.classgraph.vfs`, where they are public API, and `AcceptReject` (which is glob matching
  rather than a setting) is package-private in `io.github.classgraph`.
* **`nonapi.io.github.classgraph.classpath`** is now mostly public API: `ClasspathFinder`,
  `ClasspathOrder` and `ClassLoaderOrder` are in `io.github.classgraph.classpath`, along with the
  rest of [the new classpath API](#find-the-classpath-without-scanning). `ClasspathOrder` and
  `ClassLoaderOrder` are now interfaces, and their implementations, `ClasspathOrderBuilder` and
  `ClassLoaderOrderBuilder`, stayed internal, in `io.github.classgraph.classpath.internal`, along
  with `ClassLoaderFinder`, `ModuleFinder`, `CallStackInfo` and
  `ClassLoaderProbe`, which holds the classpath-order building that the 4.x `ClasspathFinder` did.
  `SystemJarFinder` is gone: it
  looked for the `rt.jar` and `lib/ext` jars of a pre-JDK-9 runtime, which 6.x does not run on.

  If you constructed the 4.x `ClasspathFinder` yourself to read the classpath without scanning, use
  the new public one, which needs no `ScanSpec`, `ReflectionUtils` or `LogNode`:

  ```java
  // 4.x
  import nonapi.io.github.classgraph.classpath.ClasspathFinder;
  import nonapi.io.github.classgraph.classpath.ClasspathOrder;
  import nonapi.io.github.classgraph.reflection.ReflectionUtils;
  import nonapi.io.github.classgraph.scanspec.ScanSpec;

  ClasspathFinder classpathFinder = new ClasspathFinder(new ScanSpec(), new ReflectionUtils(), null);
  for (ClasspathOrder.ClasspathEntry entry : classpathFinder.getClasspathOrder().getOrder()) {
      System.out.println(entry.classpathEntryObj);
  }
  ```

  ```java
  // 6.x
  import io.github.classgraph.classpath.Classpath;
  import io.github.classgraph.classpath.ClasspathEntry;
  import io.github.classgraph.classpath.ClasspathFinder;

  try (Classpath classpath = new ClasspathFinder().enableClasspath().find()) {
      for (ClasspathEntry entry : classpath) {
          System.out.println(entry.getLocation());
      }
  }
  ```

  `ClasspathOrder.ClasspathEntry` is replaced by `ClasspathEntry`. Its `getLocation()` gives the
  location of what the 4.x `classpathEntryObj` field held, as a string (a canonical absolute path for
  a local file), so the two samples above do not print the same text; the subclasses `ClasspathEntry.OfFile`, `OfPath`, `OfURL` and
  `OfURI` give back the `File`, `Path`, `URL` or `URI` the entry was found as. `getClassLoaderName()`
  and `getPackageRootPrefixes()` replace the `classLoader` and `packageRootPrefixes` fields; an entry
  names its classloader rather than holding it. `getModuleFinder()` is replaced by
  `Classpath#getModules()`, `#getSystemModules()` and `#getNonSystemModules()`.
  `getClassLoaderOrderRespectingParentDelegation()` and `getDelegateClassGraphClassLoader()` have no
  replacement.

  `ClasspathOrder` and `ClassLoaderOrder` are now only passed to a `ClassLoaderHandler`: their methods
  take a `ClassGraphLog` and no `ScanSpec`, and `ClassLoaderOrder#delegateTo(ClassLoader, boolean
  isParent, LogNode)` is split into `delegateToParent(ClassLoader, ClassGraphLog)` and
  `delegateToPeer(ClassLoader, ClassGraphLog)`. `addClasspathEntries(...)` is gone; call
  `addClasspathEntry(...)` for each element. A handler can no longer read back the order it is
  building: `getOrder()`, `getClasspathEntryUniqueResolvedPaths()`, `getClassLoaderOrder()` and
  `getAllParentClassLoaders()` are gone, as are the public `reflectionUtils` fields and the
  `ClassLoaderOrder(ReflectionUtils)` constructor. `setPackageRootPrefixes(String[])` is replaced by
  overriding `ClassLoaderHandler#getPackageRootPrefixes()`, and `tryAddEquinoxSystemBundles()` by
  `ClasspathOrder#claimOncePerScan(String)`, which lets a handler do a piece of work only once per
  scan, however many of its classloaders it is given.

Nothing in the documented public API refers to the internal packages. Three `Vfs` members do, a
constructor that takes an `InterruptionChecker`, `interruptionChecker()` and `inflaterRecycler()`, but
they are left out of the Javadoc and are there only for ClassGraph's own libraries. So the moves only
affect code that reached into ClassGraph's internals, and OSGi or JPMS configuration that names them. If you were
depending on an internal class, say so in an
[issue](https://github.com/classgraph/classgraph/issues), since it usually means something is missing
from the public API.

Note also that `Classpath` is spelled with a lowercase `p` throughout the new classpath API
(`Classpath`, `ClasspathEntry`, `ClasspathFinder`), matching `ClassGraph#getClasspath()`,
`#enableClasspath()` and the other long-standing method names.

## Appendix B: the ClassGraph 4.x documentation

The wiki documents the 6.x API. To read the 4.x documentation:

```bash
git clone https://github.com/classgraph/classgraph.wiki.git
cd classgraph.wiki
git checkout v4
```

The 4.x source remains on the [`v4` branch](https://github.com/classgraph/classgraph/tree/v4) of the
main repository, and every 4.x release is listed on the
[releases page](https://github.com/classgraph/classgraph/releases). The Javadoc of each 4.x version
remains on [javadoc.io](https://javadoc.io/doc/io.github.classgraph/classgraph/).

The `v4` branch stays open for bug fixes, so 4.x code that cannot be ported yet
is not stranded.
