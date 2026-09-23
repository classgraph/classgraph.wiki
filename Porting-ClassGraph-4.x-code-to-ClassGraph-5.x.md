ClassGraph 5.x does not maintain source or binary compatibility with ClassGraph 4.x. This page is a
complete, step-by-step guide to porting a project from the 4.x API to the 5.x API.

Most of the work is mechanical renaming, and the compiler finds nearly all of it for you. The part
that needs attention is [Step 8](#step-8-review-the-changes-that-compile-but-behave-differently):
a small number of changes leave your code compiling, but make it behave differently.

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

> Port this repository from the ClassGraph 4.x API to the ClassGraph 5.x API, by following
> https://github.com/classgraph/classgraph/wiki/Porting-ClassGraph-4.x-code-to-ClassGraph-5.x
> exactly. Start with "The biggest change: nothing is scanned unless it is enabled", then work
> through the steps in order. Do not skip Step 8: those are the changes that still
> compile but behave differently, so the compiler will not find them for you. When you are done,
> build the project and run its tests, and tell me every place where you had to make a judgment call.

Commit your work first, so that you can read the diff afterwards and revert if you need to.

Two things to tell it if they apply to your project: that you are porting a **library** whose own API
exposes ClassGraph types (so the renames propagate to your users), and any place where you rely on
ClassGraph's behavior in a way the guide should not silently change.

## The biggest change: nothing is scanned unless it is enabled

In 4.x, `new ClassGraph().scan()` scanned the classpath and the visible module layers, and the
`override*` methods took that away again. **In 5.x nothing is scanned at all until you say what to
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
named, which is what 4.x's `add*` methods did. There is never a second overload of the same method
name that changes the meaning of the call, which is the reason for the rename: in 4.x the difference
between "instead of" and "as well as" was carried by the method name, and was easy to get wrong.

`enableSystemModules()` and `enableNonSystemModules()` say which *kinds* of module to scan, not where
to look for them. They search the module layers visible to the caller if you name no layers of your
own; name a layer with `enableModuleLayers(...)`, and only the layers you named are searched, unless
you call `enableDetectedModuleLayers()` too. There is no `enableModules()` in 5.x -- it existed only
to call the other two, which [all configuration is explicit](#all-configuration-is-explicit) no longer
allows -- so write `.enableSystemModules().enableNonSystemModules()` if you want both kinds.

Because the layer methods say only *where* to look, `enableModuleLayers(...)`,
`enableDetectedModuleLayers()` and `ignoreParentModuleLayers()` do nothing unless a kind of module is
enabled as well, and a scan that calls one of them without `enableSystemModules()` or
`enableNonSystemModules()` is refused.

The 4.x methods map across as follows:

| ClassGraph 4.x | ClassGraph 5.x |
| --- | --- |
| `new ClassGraph()` with no `override*` call | `.enableClasspath().enableNonSystemModules()` |
| `overrideClasspath(cp)` | `.enableClasspathEntries(cp)` -- and do not call `.enableClasspath()` |
| `overrideClassLoaders(cl...)` | `.enableClassLoaders(cl...)` -- and do not call `.enableClasspath()` |
| `addClassLoader(cl)` | `.enableClassLoaders(cl).enableClasspath()` |
| `overrideModuleLayers(layer...)` | `.enableModuleLayers(layer...)` |
| `addModuleLayer(layer)` | `.enableModuleLayers(layer).enableDetectedModuleLayers()` |
| `disableModuleScanning()` | enable no module source and no kind of module: leave out `.enableNonSystemModules()` / `.enableSystemModules()` / `.enableModuleLayers(...)` / `.enableDetectedModuleLayers()` |
| `enableSystemJarsAndModules()` | `.enableSystemJars()` for the JRE's own `lib`/`ext` jars, `.enableSystemModules()` for system modules -- see [`acceptLibOrExtJars()` and `rejectLibOrExtJars()`](#acceptliborextjars-and-rejectliborextjars) |
| `ignoreParentClassLoaders()`, `ignoreParentModuleLayers()` | unchanged -- they narrow what is reached from an enabled source |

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
> read. Note that accepting a module by name with `.acceptModules()` does **not** enable
> a module source: `acceptModules()` narrows what is scanned, it does not add anything to scan.

See [Saying what to scan](https://github.com/classgraph/classgraph/wiki/ClassGraph-Constructor-API#saying-what-to-scan)
for the full rule. The same rule and the same method names apply to `ClasspathFinder` in the
`classgraph-classpath` library -- see [Saying what to search](https://github.com/classgraph/classgraph/wiki/Classpath-API#saying-what-to-search).

## Step 1: Update the dependency

ClassGraph 4.x shipped as one jar. ClassGraph 5.x is split into several, so that a project depends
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
    <version>5.0.0</version>
</dependency>
```

**If you also generate GraphViz .dot files**, add `classgraph-viz` as well, since the generators are no
longer in the core artifact (see [Step 6](#graphviz-dot-file-generation)).

**If you use only the classpath finder or only the virtual filesystem**, you can now depend on
`classgraph-classpath` or `classgraph-vfs` alone. See
[the new capabilities](#optional-adopt-the-new-capabilities).

ClassGraph 5.x requires **JDK 17 or newer**, to build and to run. If your project still targets JDK 8
through 16, stay on the last 4.x release; it is not going away.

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

If you use `maven-shade-plugin`, the packages to relocate have changed: there is no longer a `nonapi`
top-level package, so relocating `io.github.classgraph` now covers all of ClassGraph. See
[Shading ClassGraph](https://github.com/classgraph/classgraph/wiki/Shading-ClassGraph).

## Step 3: Rename the deprecated methods

Everything that was deprecated in 4.x is gone under its 4.x name. Most of them are pure renames, with
a direct replacement that behaves the same way:

| ClassGraph 4.x | ClassGraph 5.x |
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
| `MethodInfo` / `FieldInfo` `#getAnnotationInfo(...)` | `#getAllAnnotationInfo(...)` | `#getDirectAnnotationInfo(...)` |
| `MethodInfo` / `FieldInfo` `#getAnnotationInfoRepeatable(...)` | `#getAllAnnotationInfoRepeatable(...)` | `#getDirectAnnotationInfoRepeatable(...)` |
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
`ClassInfo`, `FieldInfo`, `MethodInfo`, `MethodParameterInfo`, `PackageInfo` and `ModuleInfo`. Every
method keeps its name and signature, so nothing needs to change, but it lets you write a method that
accepts any annotated element:

```java
static boolean isDeprecated(HasAnnotations element) {
    return element.hasAnnotation(Deprecated.class);
}
```

## Step 5: Rename everything else

### `Str` is now spelled `String`

| ClassGraph 4.x | ClassGraph 5.x |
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

| ClassGraph 4.x | ClassGraph 5.x |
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
non-static nested class an inner class. The 5.x name, `isNestedClass()`, returns the same value; to
test for an inner class, use `isNestedClass() && !isStatic()`. The kind of nested class is told apart
by `isMemberClass()`, `isLocalClass()` and `isAnonymousClass()`, which match the `Class` methods of
the same names; `isMemberClass()` and `isLocalClass()` are new. A local record, enum or interface is
implicitly static, so it is a local class but not an inner class.

Both time values were already in milliseconds since the epoch, and are unchanged; the names now say
so. `Resource#getLastModifiedMillis()` still returns `0L` when the time is unknown.

`setWorkerTimeout` sets how long the scan waits for a worker thread to finish before throwing
`ClassGraphException` rather than blocking forever; the default is one minute on both versions, and
a timeout of zero or less waits indefinitely. Only the argument changed: 4.x has to spell the
timeout as a `long` and a `TimeUnit`, because the public API of 4.x is compiled for Java 7 and
`java.time` is Java 8. 5.x requires Java 17, so it takes a `Duration` directly:
`setWorkerTimeout(5, TimeUnit.MINUTES)` becomes `setWorkerTimeout(Duration.ofMinutes(5))`.

### `enableURLScheme()` is now `allowURLScheme()`

| ClassGraph 4.x | ClassGraph 5.x |
| --- | --- |
| `ClassGraph#enableURLScheme(String)` | `ClassGraph#allowURLScheme(String)` |

5.x keeps a list of denied URL schemes (see
[Other behavior changes](#other-behavior-changes)), and the new `denyURLScheme(String)` adds a
scheme to it. `allowURLScheme` takes a scheme back off it, so the pair is named allow and deny, to
match `VfsSpec#getDeniedURLSchemes()`. `enableRemoteJarScanning()` keeps its name.

### `Resource#getContentAsString()` is now `Resource#loadAsString()`

| ClassGraph 4.x | ClassGraph 5.x |
| --- | --- |
| `Resource#getContentAsString()` | `Resource#loadAsString()` |

The two methods that copy a resource's whole content out now share one name stem: `load()` for the
bytes and `loadAsString()` for the text, the same pair that
[`VfsEntry`](Vfs-API#vfsentry) uses. Both still close the `Resource` for you, and `loadAsString()`
still decodes as UTF-8. The new `loadAsString(Charset)` overload decodes in any other charset.

### `AnnotationInfo#getParameterValues(boolean)` is now two methods

| ClassGraph 4.x | ClassGraph 5.x |
| --- | --- |
| `getParameterValues()` | `getParameterValues()` |
| `getParameterValues(true)` | `getParameterValues()` |
| `getParameterValues(false)` | `getDeclaredParameterValues()` |

`getDefaultParameterValues()`, which returns the defaults declared by the annotation type, is
unchanged.

### Modules are now `java.lang.module.ModuleReference`

`ModuleRef` was a wrapper written when ClassGraph had to run on JDK 7 and 8, where
`java.lang.module` did not exist. It is gone, and the JDK's own type is used:

| ClassGraph 4.x | ClassGraph 5.x |
| --- | --- |
| `ClassInfo#getModuleRef()` | `ClassInfo#getModuleReference()` |
| `ModuleInfo#getModuleRef()` | `ModuleInfo#getModuleReference()` |
| `Resource#getModuleRef()` | `Resource#getModuleReference()` |
| `ScanResult#getModules()` | `ScanResult#getModuleReferences()` |
| `ClassGraph#getModules()` | `ClassGraph#getModuleReferences()` |

Then rewrite the accessor calls on the returned object:

| `ModuleRef` (4.x) | `ModuleReference` (5.x) |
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

Four `ModuleRef` members have no equivalent:

* `getLayer()`: you supplied the layer to `enableModuleLayers()`, or it is `ModuleLayer.boot()`.
  ClassGraph no longer holds it, because holding it kept that layer's classloaders alive.
* `getClassLoader()`: loading classes is now your job; see [Step 6](#classloading).
* `isSystemModule()`: this was a scanning-time classification, not a property of a module, and is
  now internal to ClassGraph.
* `getLocationFile()`: use `location()`, which gives you the `URI`.

### Module arguments are now strongly typed

| ClassGraph 4.x | ClassGraph 5.x |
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
}

// ClassGraph 5.x
try (ModuleReader moduleReader = moduleReference.open()) {
    List<String> paths = moduleReader.list().toList();
    ByteBuffer content = moduleReader.read(path).orElseThrow();
}
```

Three differences to handle: `list()` returns a `Stream<String>`, not a `List<String>`; `open(String)`,
`read(String)` and `find(String)` return `Optional` values and throw `IOException` rather than wrapping
it in an unchecked exception; and `close()` throws `IOException`, where `ModuleReaderProxy#close()`
swallowed it.

### `ModulePathInfo` has moved and its fields are now getters

`ModulePathInfo` has moved from `io.github.classgraph` to `io.github.classgraph.classpath`, so update
the import. It is still reachable from `ScanResult#getModulePathInfo()`, and now also from
`Classpath#getModulePathInfo()`.

Its six `public final Set<String>` fields are now private, behind getters that return an unmodifiable
`Set<String>`:

| ClassGraph 4.x | ClassGraph 5.x |
| --- | --- |
| `modulePathInfo.modulePath` | `modulePathInfo.getModulePath()` |
| `modulePathInfo.addModules` | `modulePathInfo.getAddModules()` |
| `modulePathInfo.patchModules` | `modulePathInfo.getPatchModules()` |
| `modulePathInfo.addExports` | `modulePathInfo.getAddExports()` |
| `modulePathInfo.addOpens` | `modulePathInfo.getAddOpens()` |
| `modulePathInfo.addReads` | `modulePathInfo.getAddReads()` |

There is one behavior change behind those accessors. In 4.x,
`ScanResult#getModulePathInfo()` appended every `Add-Exports` and `Add-Opens` manifest attribute it
encountered while scanning jars. In 5.x, both `ClassGraph#getModulePathInfo()` and
`ScanResult#getModulePathInfo()` report only the JVM's module-related command-line arguments. The
result is an immutable snapshot and does not change as a scan opens manifests. If your application
was deliberately using `ModulePathInfo` to collect those manifest attributes as metadata, read the
manifest attributes directly instead.

The class is also now `final`, as are the other classes of the new API that are not designed for
extension, so a subclass of `ModulePathInfo` no longer compiles.

A `ModulePathInfo` now describes the switches the JVM was launched with, and nothing else. In 4.x,
`getAddExports()` and `getAddOpens()` also listed the `Add-Exports` and `Add-Opens` entries found in
the manifests of the jarfiles that were scanned, in the form `<source-module>/<package>=ALL-UNNAMED`,
so the object handed back by `ScanResult` differed from the one handed back before a scan. Those two
manifest attributes are read by the launcher when a jar is run with `java -jar`, and have no effect on
a jar that is merely on the classpath of some other program, so listing them alongside the commandline
switches said the JVM had been given access it had not been given. If you need them, read them
yourself from the `META-INF/MANIFEST.MF` resource, with `Resource#loadAsString()`.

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

| Removed in 5.x |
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

// ClassGraph 5.x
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

More generally: **no object a 5.x scan produces holds a classloader.** Not `ScanResult`, not
`ClassInfo`, not `Resource`. The classloaders and module layers you pass to `enableClassLoaders()`
and `enableModuleLayers()` are held by the `ClassGraph`
instance itself, so the same instance can still be scanned with more than once, but they are not
reachable from the `ScanResult`. If your code was relying on a `ScanResult` keeping a classloader
alive, hold your own reference to it.

### JSON serialization

`ScanResult` can no longer be serialized to JSON, or read back from it:

| Removed in 5.x |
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

### GraphViz .dot file generation

.dot file generation has moved out of the core artifact, and is no longer reached through
`ClassInfoList`. Add the `io.github.classgraph:classgraph-viz` dependency, and call the static methods
of `io.github.classgraph.viz.GraphVizDotFile`, which take the `ScanResult` the classes came from,
followed by the classes to graph:

```java
// ClassGraph 4.x
String dot = scanResult.getAllClasses().generateGraphVizDotFile();

// ClassGraph 5.x
String dot = GraphVizDotFile.generate(scanResult, scanResult.getAllClasses());
```

The eight overloads, the widest of which took two floats and six booleans, are replaced by
`GraphVizDotFileOptions`, whose no-argument constructor holds the defaults and whose methods each
switch one option away from its default:

```java
GraphVizDotFile.generate(scanResult, scanResult.getAllClasses(),
        new GraphVizDotFileOptions().setLayoutSize(12, 8).hideFields().hideMethods());
```

| ClassGraph 4.x (on `ClassInfoList`) | ClassGraph 5.x (on `GraphVizDotFile`) |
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
`useFullyQualifiedNames()` (simple names by default); and `includeExternalClasses()` /
`excludeExternalClasses()` (by default the inter-class dependency graph follows the scan's own
`enableExternalClasses()` setting).

Four things to check when porting a call:

* **`showAnnotations = false` maps to `hideAnnotationDependencyEdges()`, not `hideAnnotations()`.** In
  4.x that flag hid only the annotation *edges*, and there was no way to leave annotations out of the
  class boxes. `hideAnnotations()` is the new option that does the latter.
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
  lists now wrap instead of making the node very wide. If you compare generated .dot files against
  stored expected output, regenerate that output.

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
that implements one), and the method name inside it: the filters' `accept(...)` becomes
`Predicate#test(...)`.

In exchange you get the JDK's combinators: `filter(p.negate())`, `filter(p1.and(p2))`,
`filter(p1.or(p2))`.

`ClassGraph.ScanResultProcessor` and `ClassGraph.FailureHandler` are removed along with the
`scanAsync(...)` methods that took them; see [`scanAsync()`](#scanasync) below.

`ResourceList`'s `ByteArrayConsumer`, `InputStreamConsumer` and `ByteBufferConsumer` are **kept**,
because their methods throw `IOException` and no JDK functional interface does.

### `scanAsync()`

Both `scanAsync(...)` methods are removed, together with `ScanResultProcessor` and `FailureHandler`.
`scan(ExecutorService, int)` does the same work, and running it in a task of your own gives you the
background scan. That way the calling thread only blocks when you choose to.

**Search for:** `scanAsync`, `ScanResultProcessor`, `FailureHandler`.

**If you called `get()` on the future straight away**, the scan was never really in the background.
Call `scan` directly:

```java
// 4.x
try (ScanResult scanResult = classGraph.scanAsync(executorService, numParallelTasks).get()) { ... }
// 5.x
try (ScanResult scanResult = classGraph.scan(executorService, numParallelTasks)) { ... }
```

This form is also safer: `scan` runs the whole scan on the calling thread if that thread holds a class
loading lock, which is what makes a scan from a static initializer deadlock
([#933](https://github.com/classgraph/classgraph/issues/933)).

**If you passed a `ScanResultProcessor` and a `FailureHandler`**, run the scan in a task and handle
the result and any failure there:

```java
executorService.execute(() -> {
    try (ScanResult scanResult = classGraph.scan(executorService, numParallelTasks)) {
        processScanResult(scanResult);
    } catch (Throwable t) {
        handleFailure(t);
    }
});
```

As in 4.x, the `ScanResult` is closed as soon as the processing code returns, here by the end of the
`try` block. **`processScanResult` must not store a reference to `scanResult`** anywhere (in a field,
a collection, or another task), because it is closed once the `try` block exits. Copy out what you
need instead, for example the names of the classes you found. A failure of the scan itself now reaches
`handleFailure` as a `ClassGraphException`, with the original exception as its cause.

**If you kept the `Future` and called `get()` later**, submit the scan as a task:

```java
Future<ScanResult> future = executorService.submit(
        () -> classGraph.scan(executorService, numParallelTasks));
// ... do something else ...
try (ScanResult scanResult = future.get()) { ... }
```

You own the result and must close it, as before. If you cancel the future while the scan is running,
nothing closes the `ScanResult` that the scan goes on to produce, so don't cancel it.

The task can use the same `ExecutorService` that it runs on, even a pool of one thread: the thread
that calls `scan` does any part of the work that no free pool thread picks up.

One difference to check: `scanAsync` read the call stack on the thread that called it, but `scan`
reads it on the thread that calls `scan`, which is now the pool thread. The call stack of that thread
still includes your own class, so its classloader is still found. The context classloader is the pool
thread's, which it inherited from the thread that created it, so it is usually the same as yours. If
the pool's threads were created with a different one, as a pool supplied by a container may be, and
you rely on `enableClasspath()` to find your context classloader, capture it before you submit the
task, and name it:

```java
ClassLoader contextClassLoader = Thread.currentThread().getContextClassLoader();
executorService.execute(() -> {
    try (ScanResult scanResult = new ClassGraph().enableClassLoaders(contextClassLoader)
            .enableClasspath() /* ... */ .scan(executorService, numParallelTasks)) {
        // ...
    }
});
```

### Narcissus is now automatic

In 4.x you added Narcissus to your project *and* selected it in code. In 5.x, adding the dependency is
the whole of it: ClassGraph looks for Narcissus when it starts up and uses it if it is present:

| Removed in 5.x | Use instead |
| --- | --- |
| `ClassGraph.CircumventEncapsulationMethod` (enum) | Nothing; just add the Narcissus dependency |
| `ClassGraph.CIRCUMVENT_ENCAPSULATION` (public static field) | Nothing |

**Search for:** `CIRCUMVENT_ENCAPSULATION`, and delete the assignment to it.

One thing to be ready for: on JDK 24+, loading Narcissus's native library draws a warning unless the
JVM was launched with `--enable-native-access=ALL-UNNAMED` ([JEP 472](https://openjdk.org/jeps/472)).
Add that flag to your launch command. The warning will not stay harmless: the JEP states that
restricted methods will be refused outright in a later release.

Adding Narcissus can change what a scan finds, which is the reason to add it: without it, ClassGraph
cannot read the JDK classloaders' private `ucp` field on JDK 16+, and falls back to the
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
* Two things that sound like reasons were tested and are not: mapping does not make a scanned jar any
  harder to delete than reading it does (on Windows neither can be deleted while the `ScanResult` is
  open, and on Linux and macOS both can), and `FileChannel` monitor contention is not what mapping is
  avoiding on Linux, since the gap is the same 4% at 1 thread and at 32.

The JDK version does not change whether a file is mapped, only how the mapping is released once the
`ScanResult` that owns it is closed. Either way it is released before the close returns: Windows
refuses to delete, rename or overwrite a file while it is mapped, so a close that left its mappings
in place would leave the scanned jars locked. On JDK 22 and later the file is mapped in a shared
`Arena`, and closing that arena unmaps it at the instant of the close; a thread still reading gets
an `IllegalStateException`, which ClassGraph reports as the `IOException` that any other read
interrupted by a close throws. Below JDK 22 the only way to unmap on demand is
`sun.misc.Unsafe#invokeCleaner`, which frees the address range whatever any other thread is doing
with it, so a thread that reads one byte afterwards takes a `SIGSEGV` and the JVM dies. ClassGraph
therefore uses it only once nothing it handed out is still a view of the mapping: a
`CloseableByteBuffer` from `Resource#read()` or `VfsEntry#read()`, or a channel opened over an entry,
that you have not closed is closed by the close itself, before the unmap. The details, and the measurements behind them, are under
[releasing a mapping](https://github.com/classgraph/classgraph/wiki/Memory-Mapping-Benchmark#releasing-a-mapping).

Mapping everywhere would regress the cold, resource-heavy Linux case; mapping nowhere would give up
the Windows win; and leaving it as an opt-in asks a question no one can answer without repeating the
whole exercise on their own workload. The numbers, the method and the tools are on the
[Memory mapping benchmark](https://github.com/classgraph/classgraph/wiki/Memory-Mapping-Benchmark)
page.

### `acceptLibOrExtJars()` and `rejectLibOrExtJars()`

Removed; delete the calls. The JRE/JDK extension mechanism they searched was removed from the JDK in
JDK 9 (JEP 220), so on every JDK that ClassGraph 5.x supports there are no such jars to match.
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
read resources or load classes from any nested jarfile that had been extracted (#916). In 5.x a
temporary file belongs to the jarfile that was extracted to it, and is deleted when that jarfile is
closed, which closing the `ScanResult` does, so nothing stays on disk for longer than the
`ScanResult` is open. Close the `ScanResult` when you are finished with it, as every example in this
guide does with a try-with-resources block. Nothing you were handed outlasts that close: a
`CloseableByteBuffer` from `resource.read()` that you have not closed is closed by the `ScanResult`,
so it cannot keep an extracted jarfile mapped and stop it being deleted.

### `ResourceList#forEach*ThrowingIOException`

Each of the three `forEach*` families had grown three method names and two consumer interfaces. Each
is now two methods, one that propagates `IOException` and one that ignores it:

| ClassGraph 4.x | ClassGraph 5.x |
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

| ClassGraph 4.x | ClassGraph 5.x |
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

// ClassGraph 5.x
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
it still hands the consumer a plain `ByteBuffer`, and still closes it afterwards.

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
  subclasses
* `TypeArgument#findReferencedClassNames(Set)`
* the `protected` fields of `ClassInfo` (`name`, `typeSignatureStr`, `isExternalClass`,
  `isScannedClass`, `classfileResource`), `ClassMemberInfo` (`declaringClassName`, `name`,
  `modifiers`, `typeDescriptorStr`, `typeSignatureStr`, `annotationInfo`), `Resource`
  (`inputStream`, `byteBuffer`, `length`) and `HierarchicalTypeSignature` (`typeAnnotationInfo`).
  Every one of these already had a public getter, so use that
* the `protected` constructors of `ClassInfo`, `ClassMemberInfo`, `HierarchicalTypeSignature`,
  `TypeSignature`, `ReferenceTypeSignature`, `ClassRefOrTypeVariableSignature` and `TypeParameter`,
  and `MethodParameterInfo#setScanResult`. These classes only ever come from a scan, so subclassing
  them outside ClassGraph never worked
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

**No configuration method in 5.x calls another configuration method.** In 4.x many of them did, so a
scan often got information it had not asked for, and the cost of collecting it was invisible. In 5.x
every option changes exactly the one thing it names, which means every option you rely on has to be
called for by name.

Two 4.x methods existed only to call other methods, and are gone:

| ClassGraph 4.x | ClassGraph 5.x |
| --- | --- |
| `enableAllInfo()` | `.enableClassInfo().enableFieldInfo().enableMethodInfo().enableAnnotationInfo().enableStaticFinalFieldConstantInitializerValues().ignoreClassVisibility().ignoreFieldVisibility().ignoreMethodVisibility()` -- or, far better, just the ones your queries actually use |
| `enableModules()` (on `ClassGraph` and on `ClasspathFinder`) | `.enableSystemModules().enableNonSystemModules()` -- or just the kind you want |

Everything else that used to be called for you now has to be written out. Each row of the following
table lists what a 4.x call quietly turned on, and what to add alongside it in 5.x:

| Method | What it also called in 4.x |
| --- | --- |
| `enableFieldInfo()`, `enableMethodInfo()`, `enableAnnotationInfo()`, `enableExternalClasses()`, `ignoreClassVisibility()` | `enableClassInfo()` |
| `ignoreFieldVisibility()`, `enableStaticFinalFieldConstantInitializerValues()` | `enableClassInfo()`, `enableFieldInfo()` |
| `ignoreMethodVisibility()` | `enableClassInfo()`, `enableMethodInfo()` |
| `enableInterClassDependencies()` | `enableClassInfo()`, `enableFieldInfo()`, `enableMethodInfo()`, `enableAnnotationInfo()`, `ignoreClassVisibility()`, `ignoreFieldVisibility()`, `ignoreMethodVisibility()` |
| `disableRuntimeInvisibleAnnotations()` | `enableClassInfo()` -- and it needs `enableAnnotationInfo()`, since it only narrows *which* annotations are read |
| `enableSystemJarsAndModules()` | `enableClassInfo()`, alongside the `enableSystemJars()` / `enableSystemModules()` it has become |
| `acceptPackages(...)`, `acceptPackagesNonRecursive(...)`, `rejectPackages(...)`, `acceptClasses(...)`, `rejectClasses(...)` | `enableClassInfo()` |
| `enableModuleLayers(...)`, `enableDetectedModuleLayers()` | the scanning of non-system modules |
| `enableSystemModules()`, `enableNonSystemModules()` | the module layers visible to the caller were always searched, even when `overrideModuleLayers(...)` had named layers -- add `enableDetectedModuleLayers()` if you name layers and want the visible ones searched too |
| `enableRealtimeLogging()` | `verbose()` |

`enableInterClassDependencies()` is the row most likely to change what a scan returns. In 4.x it
turned on the reading of fields, methods and annotations, so the dependency graph included the types
those members name. In 5.x it reads the constant pool of each class and nothing else unless you ask:
add `enableFieldInfo()`, `enableMethodInfo()` and `enableAnnotationInfo()` to get the 4.x graph back.

An option that is only ever read by another option is refused rather than silently ignored: calling it
without the option that reads it makes `scan()` throw `IllegalArgumentException`, naming both methods.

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
`enableNonSystemModules()`). `ClasspathFinder#find()` enforces the module layer rule the same way.

The `accept`/`reject` methods are deliberately not covered by that check: they only narrow a scan, so
a filter for something that was never enabled is not an error -- it simply matches nothing, exactly as
`acceptPaths()` always has.

The 4.x deprecated aliases are gone rather than changed: `whitelist*`/`blacklist*` called
`accept*`/`reject*`, and `enableRealtimeLogging()` called `verbose()` -- see
[Step 3](#step-3-rename-the-deprecated-methods).

### `getSuperclass()` now returns `Object` rather than null

4.x hid `java.lang.Object` from the class graph. 5.x does not, which changes four things:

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

// ClassGraph 5.x, if you do not want to visit Object
for (ClassInfo ci = classInfo; ci != null && !ci.getName().equals("java.lang.Object");
        ci = ci.getSuperclass()) { ... }
```

Neither the .dot file nor `getClassDependencies()` includes `Object`. `ClassInfo#toString()` and the
type signature classes still leave out an `extends java.lang.Object` clause, and now leave out the
other supertypes that the compiler adds and that cannot be written in Java source. See
[`toString()` output has changed](#tostring-output-has-changed) below.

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

**Package and path globs do not change.** `acceptPackages`, `rejectPackages`, `acceptPaths` and
`rejectPaths` have used exactly these rules since ClassGraph 4.8.187, so if you are coming from
4.8.187 or later, their arguments port unchanged. (If you are coming from 4.8.185 or earlier, `*` used
to cross `.` and `/` there too, so read the table below for those as well.)

**What does change** is every other glob. **Search for:** each string literal passed to
`acceptClasses`, `rejectClasses`, `acceptModules`, `rejectModules`, `acceptJars`, `rejectJars`,
`acceptClasspathElementsContainingResourcePath`,
`rejectClasspathElementsContainingResourcePath` and `getResourcesMatchingWildcard`. A glob with no
wildcard in it, or with a `*` that was only ever meant to match within one segment, needs no change.
Otherwise:

| What you wrote in 4.x | What to write in 5.x | Why |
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
  matched nothing. This one is also fixed in 4.x, as of 4.8.190.
* `getResourcesMatchingWildcard("**/*.txt")` required at least one directory level, because `**` did
  not absorb the separator after it. It now also matches a `.txt` resource at the classpath root.
  This one is fixed only in 5.x.

### `forEach*` now throws `IOException`

**Search for:** `forEachByteArray`, `forEachInputStream`, `forEachByteBuffer`.

4.x code that calls `forEachByteArray(consumer)` **from a method that already declares
`throws IOException` still compiles**, but where it used to see an `IllegalArgumentException` wrapping
the cause, it now sees the `IOException` itself. Code that catches `IllegalArgumentException` around a
`forEach*` call must catch `IOException` instead. Everywhere else, the compiler will point at the
call, because `IOException` is checked.

### No query returns an external class unless external classes are enabled

An *external class* is one that was reached during a scan without being accepted itself, typically
the superclass or an interface of an accepted class. 4.x decided whether to report external classes
based on whether the class the query started from was itself external, so the same query could include
or exclude them depending on where in the hierarchy it was asked. The rule in 5.x is the same rule
that governs everything else in 5.x: **nothing is reported unless you asked for it.** An external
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
`getClassesImplementing(I)`. (4.x could drop these, because it filtered partway through the traversal
rather than at the end.)

Relatedly, **external classes are no longer listed as members of their package or module.**
`PackageInfo#getClassInfo()`, `PackageInfo#getClassInfoRecursive()` and `ModuleInfo#getClassInfo()`
now list only the classes that `getAllClasses()` returns; a package or module containing nothing but
external classes no longer appears in `ScanResult#getPackageInfo()` or `#getModuleInfo()`; and
`ClassInfo#getPackageInfo()` and `#getModuleInfo()` return null for an external class. Again,
`enableExternalClasses()` restores the 4.x listing.

### Inherited members from JDK supertypes are now reported

In 4.x, the class hierarchy above an accepted class stopped as soon as it reached a JDK class, because
system modules are not scanned unless asked for. A class extending `java.util.TimerTask` did not
report `Runnable` among its interfaces, and its superclass chain ended at `TimerTask`. In 5.x the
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
`rejectModules()` is never read from, but a module that simply was not accepted can still have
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
`UnsupportedOperationException`, as do the iterators, list iterators and sublists obtained from them.
This includes derived lists (`filter()`, `union()`, `intersect()`, `exclude()`, `directOnly()`), the
plain `List` returns such as `InfoList#getNames()` and `ResourceList#getPaths()`, the lists nested
inside returned maps such as `MethodInfoList#asMap()` and `ResourceList#asMap()`, and the entries
returned by `ResourceList#findDuplicatePaths()`, whose `setValue()` also throws.

**Search for:** any call to a mutating method on a value that came from ClassGraph, and any
`Collections.sort(...)` over one. Copy first: `new ArrayList<>(list)`, `new HashMap<>(map)`.

The public no-argument and size-hint constructors of the result lists are gone. Each list's public
`Collection` constructor is the only one left, and it copies the supplied collection into an
unmodifiable snapshot, so neither the list nor the collection can be used to change the other
afterwards. Assemble elements in an `ArrayList` and pass the completed collection to the result-list
constructor if you need one of these concrete types.

Note that a mutation which would not have changed the list (`clear()` on an empty one,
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
* `ClassGraph#addClassLoader(null)` and `#addModuleLayer(null)` were ignored; their 5.x replacements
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
  module whose URI or URL cannot be determined; and `TypeVariableSignature#resolve()` when the
  declaring class was not found during the scan.
* **`UnsupportedOperationException`** when the receiver does not support the operation at all: every
  mutating method of an unmodifiable `InfoList`; `getClassName()` and `getClassInfo()` on the objects
  that do not stand for a class (`AnnotationClassRef`, `AnnotationParameterValue`, `TypeArgument`,
  `TypeParameter`, `ClassTypeSignature`, `MethodTypeSignature`).

`IllegalArgumentException` is now thrown only where an argument is present but invalid: a malformed
glob, or a type signature string that does not parse.

⚠️ **`PackageInfo` and `ModuleInfo` are new to the "Please call `enableAnnotationInfo()`" guard.** In
4.x, asking a package or module for its annotations without having enabled annotation info returned an
empty list, so a forgotten call looked like a package with no annotations. It now throws. If your code
reads package or module annotations, make sure `enableClassInfo()` and `enableAnnotationInfo()` are
both called before `scan()`.

### `toString()` output has changed

If you compare `toString()` output against stored strings, or parse it, regenerate your expected
values. ClassGraph's `toString()` methods are meant to read as Java source declarations, and several
had drifted from the corresponding JDK method:

* **A constructor is named after the class it constructs, not `<init>`.** `MethodInfo#toString()`
  prints `public com.xyz.Widget(java.lang.String a)` rather than `public <init>(java.lang.String a)`.
  `MethodInfo#getName()` still returns `"<init>"`. Static initializers are still `<clinit>`.
* **A variadic parameter is shown as `T...`** in `MethodParameterInfo#toString()`, rather than as its
  declared array type. (`MethodParameterInfo#isVarArgs()` and `#getIndex()` are new.)
* **A `TYPE_USE` annotation on a parameter is listed once** by `MethodParameterInfo#toString()`; it
  used to be printed twice.
* **Annotation parameter values are rendered in the Java source syntax for their type**, as
  `Annotation#toString()` renders them, except that NaN and the infinities are rendered as the
  constants that name them, where the JDK renders them as a division such as `0.0f/0.0f`:

  | Value | 4.x | 5.x |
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
  apart from a `byte`, which is rendered as a plain number.
* **`PackageInfo#toString()` and `ModuleInfo#toString()` name what they are**: `package com.xyz` and
  `module java.base`, rather than the bare name. Call `getName()` for the name alone.
* **A supertype that the compiler adds, and that cannot be written in Java source, is left out of
  `ClassInfo#toString()`**, in the same way that `extends java.lang.Object` always was: a record no
  longer renders `extends java.lang.Record`, an enum no longer renders `extends java.lang.Enum<En>`,
  and an annotation no longer renders `implements java.lang.annotation.Annotation`. A supertype that
  carries a `TYPE_USE` annotation is still rendered, since the annotation *is* written in the source.
  `getSuperclass()`, `getDirectSuperinterfaces()` and the type signature accessors are unaffected,
  since this is only about the rendered form.
* **A generic record renders as a record.** `record Range<T>(T lo, T hi)` used to render as
  `class Range<T> extends java.lang.Record`, because the branch that renders a class with a generic
  signature did not know about records; it now renders as `record Range<T>(T lo, T hi)`, matching
  what a record without type parameters always rendered as.
* **A static field of a record is not listed as a record component.** Only the instance fields are
  components. A static field used to be rendered as a trailing component, complete with its constant
  initializer: `record Config(String name, int port, int DEFAULT_PORT = 8080)`.
* **`ClassInfo#toString()` no longer throws for a record when `enableFieldInfo()` was not called.**
  The record components are read from the field info, so if there is none, the component list is left
  out and the record renders as `record com.xyz.Range`.

  Those last two are fixed in 4.x as well, from the release after 4.8.194, so they are only a
  difference if you are coming from an older 4.x. The generic-record change above is 5.x only.

### An annotation reachable more than one way is reported from the most direct way

`getAllAnnotationInfo(annotationName)` looks the name up in the list returned by
`getAllAnnotationInfo()`, which holds the annotations directly present on a class or member, the ones
inherited from a superclass, and the meta-annotations of both. In 4.x that list was sorted by name and
then by parameter value, so when the same annotation appeared more than once, which one you got came
down to alphabetical order of the parameter values.

The list is now sorted by name, then by how directly each annotation is related: directly present
first, then inherited, then reached as a meta-annotation. So `getAllAnnotationInfo(name)` returns the
annotation on the class or member itself whenever there is one. An annotation reached twice by the
same route is now listed once rather than twice.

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

A resource is stored somewhere, and is addressed by a name, and 5.x reports each of those:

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
package root is a classpath element of its own in 5.x, so where the classpath element is a package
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
In 5.x there is a single concrete class, and only a scan creates instances of it.

### Multi-release versions are honored by default, under a name that says so

The setting that controls multi-release jarfiles was named backwards in 4.x. Its default already
served each entry in the newest version the running JVM can use, exactly as the JVM does, and
`ClassGraph#enableMultiReleaseVersions()` turned that *off*, so that every version was reported under
its literal `META-INF/versions/<N>/` path. That is why `enableClassInfo()` used to call
`disableMultiReleaseVersions()` internally, which read as though class info disabled multi-release
support when it does the opposite.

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
The two settings are independent in 5.x, in either call order, and classfile scanning under
`disableMultiReleaseVersions()` reports the same classes that a JVM too old to know about
multi-release jarfiles would load. The versioned copies are stored beneath `META-INF/versions/<N>/`,
and neither `META-INF` nor `<N>` can be a package name, so a versioned classfile is not at a path any
class could be loaded from: it is listed as a resource, but is not scanned as a classfile, and no
class is reported twice.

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

5.x moves each classloader it found just ahead of the first of its own ancestors in that list, which
no longer allows this, and otherwise keeps the order it found them in, so the thread context
classloader is still tried first unless it is an ancestor of another classloader that was found. It
also reads the call stack innermost frame first, so that the immediate caller's classloader is
preferred over that of the code that called it, matching how `Class.forName(String)` resolves
against its immediate caller.

This is fixed in 4.x as well, as of 4.8.194, so it is only a difference if you are coming from an
older 4.x. (4.8.194 and 4.8.195 could still move an unrelated classloader ahead of the thread context
classloader; that is fixed from the release after 4.8.195.)

**What this changes for you:** if the same class or resource is present in more than one classpath
element, and those elements come from a parent-last classloader and its parent, the copy that is
reported first is now the one that classloader would actually load. `ScanResult#getClasspath()`, and
the order of `ClassInfo` and `Resource` results for a duplicated name, change accordingly. Under a
single classloader, or under parent-first delegation, nothing changes.

### `AnnotationParameterValue#getValue()` returns the stored array

For an array of a reference type (`String[]`, `Class[]`, arrays of enum constants or nested
annotations), 4.x rebuilt a fresh array on every call; arrays of primitive types were returned by
reference. Both are now returned by reference. **Writing to the returned array now changes what later
calls return**, so copy it first if you need to modify it.

### Other behavior changes

* **The class graph is traversed through a rejected class.** A rejected class is still left out of
  every list the API returns, but the classes above it in the hierarchy are not: for `class Accepted
  extends Rejected`, where `Rejected` is in a rejected package,
  `ScanResult#getAllSuperclasses("Accepted")` returns `java.lang.Object` in 5.x, where 4.x returned
  the empty list. Rejecting a package now means "do not report these classes", rather than "stop
  reading here", so rejecting an intermediate class no longer truncates everything above it.
* **`allowURLScheme()` (4.x `enableURLScheme()`) now rejects anything that is not a URL scheme.**
  4.x only checked that the argument was at least two characters, so `enableURLScheme("s3:")`
  (written with its colon, an easy
  mistake) was accepted and then never matched anything. The argument must now be a scheme name as
  defined by RFC 3986, and `IllegalArgumentException` is thrown if it is not.
* **A custom URL scheme no longer has to be allowed to be scanned.** In 4.x, a classpath element
  named by a URL was only fetched if `enableURLScheme()` had named its scheme. 5.x instead denies the
  four schemes that fetch over a network (`http`, `https`, `ftp` and `mailto`), and opens anything
  else the JVM has a handler for, whether the JDK registered it or the application did. So the
  `enableURLScheme("jimfs")` calls a 4.x application needed can be dropped, and
  `enableRemoteJarScanning()` still means what it did. It is a deny list rather than an allow list
  because the JDK offers no way to enumerate the registered schemes. See
  [custom URL schemes](https://github.com/classgraph/classgraph/wiki/Vfs-API#custom-url-schemes) for
  why. `denyURLScheme(String)` is new, and denies a further scheme.

  One case still needs the scheme named: `enableClasspathEntries(String)` takes a classpath as a single
  `':'`-separated string, and knowing the scheme is what keeps that string from being split at the
  scheme's own colon. Keep the call, renamed to `allowURLScheme()`, if you pass a classpath string;
  drop it if you pass `URL`s, `URI`s, `Path`s or a classloader.
* **A remote jarfile is fetched through a redirect from `http` to `https`.** 4.x left redirects to
  `HttpURLConnection`, which only follows a redirect that keeps the same scheme, so a jarfile URL
  that redirected from `http` to `https` failed with "Got response code 301". 5.x follows an `http`
  or `https` redirect itself, up to 20 times. It refuses a redirect to any other scheme, from `https`
  to `http`, or to a denied scheme, so allowing `http` alone does not let a server redirect the
  download to `https`. Fixed in 4.x as well, from the release after 4.8.195, where the redirect's
  scheme has to have been enabled with `enableURLScheme`.
* **`acceptModules()` narrows what is scanned; it does not enable the scanning of modules.**
  `acceptModules("jdk.compiler")` on its own still finds nothing. Pair it with `enableSystemModules()`
  here, or with whichever of `enableNonSystemModules()` or `enableModuleLayers(...)` names the source
  the module comes from. This is the same rule as
  `acceptPackages()`, which has never enabled a classpath source either.

  This holds for the whole `accept`/`reject` family: they only narrow what the `enable` methods
  enabled. `accept` says "don't scan everything that was enabled, but do scan this", and `reject` says
  "out of what you are scanning, ignore this". Neither ever enables a source, and neither enables
  class scanning: `acceptPackages("com.xyz")` and `acceptClasses("com.xyz.Widget")` called
  `enableClassInfo()` for you in 4.x, and no longer do: a package is just another way of writing a
  directory path, and naming one narrows a resource-only scan just as `acceptPaths()` does. In 4.x this was
  easy to miss, because the classpath was always scanned whether you asked for it or not, so an
  `accept` call was the only thing you had to write; in 5.x an `accept` call on its own scans nothing.
* **No configuration method enables another one.** `disableRuntimeInvisibleAnnotations()` no longer
  enables class info, and neither do the methods that `enableSystemJarsAndModules()` has become. See
  [all configuration is explicit](#all-configuration-is-explicit).
* **A jar on the traditional classpath is no longer turned into an automatic module merely from its
  filename.** JPMS derives a name from a filename only when the jar is resolved on a module path. In
  4.x, `ClassGraph` also derived one for an ordinary classpath jar, which made
  `ClassInfo#getModuleInfo()` and `ScanResult#getModuleInfo()` describe a module that the JVM had
  never created. In 5.x, a classpath jar has a `ModuleInfo` only if it contains `module-info.class` or
  declares `Automatic-Module-Name` in its manifest; otherwise its classes are in the unnamed module
  and `ClassInfo#getModuleInfo()` returns null. A jar that the JVM actually resolved as an automatic
  module is still reported with the name in its `ModuleReference`.
* **System modules are identified by the running JVM, not by their names.** 4.x classified every
  module whose name began with `java.`, `jdk.`, `javafx.` or `oracle.` as a system module. 5.x
  compares the module reference with the modules returned by `ModuleFinder.ofSystem()`. An
  application module named, for example, `oracle.application` is therefore enabled by
  `enableNonSystemModules()`, not `enableSystemModules()`. Review source selection if your own module
  names use one of the old prefixes.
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
* **Reading from a `Resource`'s `InputStream` after closing it** now fails with
  `IOException: Stream closed` rather than `NullPointerException`.
* **A scan parallelism value must be at least one.** `scan(int)` and `scan(ExecutorService, int)`
  now reject zero or a negative value with `IllegalArgumentException` before scheduling anything.
  The value counts parallel scan tasks, not newly created worker threads; the calling thread performs
  one of those tasks.
* **Malformed classfiles are now reported rather than silently producing null names.** Where 4.x
  carried a null through into the scan result, producing entries whose name was null or a string
  containing `"null"`, 5.x rejects the classfile: it is logged as invalid and skipped, and the rest
  of the scan proceeds. Nothing is thrown out of the scan, so there is no new exception to catch; what
  changes is that the malformed classfile no longer contributes a broken entry to the result. Valid
  classfiles are unaffected.
* **`ClassGraph` no longer runs its reflective calls inside `AccessController#doPrivileged`.** This
  only affects you if you run on JDK 17–23, explicitly opt in with `-Djava.security.manager=allow`,
  and grant ClassGraph's jar more permissions than the calling code. In that case, grant the calling
  code the same permissions instead. The Security Manager is permanently disabled in JDK 24 (JEP 486).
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
  for the same tree packaged as a jarfile. 5.x matches the case of every character everywhere, so a
  path it finds is a path a classloader will also find. `getResourcesWithPath()` was already an exact
  match and is unchanged.
* **Scanning inside TomEE, CXF or JBoss no longer initializes the container classes it looks for.**
  To work out how one of those classloaders delegates, ClassGraph has to find out whether a given
  container class is present. In 4.x it looked the class up in ClassGraph's own classloader, which
  the container's classes are not necessarily visible to, and the lookup ran the class's static
  initializer as a side effect, so merely asking what was on the classpath could start part of the
  container. The lookup now runs in the classloader being examined, and does not initialize the class
  it finds. Any code of yours that was relying on a scan to trigger that initialization has to
  initialize the class itself.
* **Fields, methods and annotation parameters are now listed in name order, not classfile order.**
  4.x returned them in whatever order the compiler happened to write them into the classfile, which
  the JVM specification does not constrain, so the same source compiled by two compilers could produce
  two different orders. `ClassInfo#getDeclaredFieldInfo()`, `#getDeclaredMethodInfo()`,
  `#getDeclaredConstructorInfo()` and their filtered variants are now sorted by name, and methods that
  share a name are then sorted by type descriptor. `#getFieldInfo()`, `#getMethodInfo()` and
  `#getConstructorInfo()` still list a class' own members before the ones it inherits, since override
  order is meaningful, but the members contributed by each class in that chain are name-sorted.
  `AnnotationInfo#getParameterValues()` and `#getDefaultParameterValues()` are sorted by parameter
  name for the same reason, which also changes the order of the parameters in the `toString()` of an
  annotation.

  The one order that is meaningful is preserved: `ClassInfo#getEnumConstants()` still lists an enum's
  constants in declaration order, which is their ordinal order, since nothing else in the API records
  it. The components of a `record` are a similar case, but they are recoverable without relying on
  field order: read the parameters of the canonical constructor, from
  `ClassInfo#getDeclaredConstructorInfo()`, which are in component order.
* **Every map the API returns now has a defined iteration order.** In 4.x, `asMap()` on
  `ResourceList`, `MethodInfoList` and the other mappable lists returned a `HashMap`, and
  `ScanResult#getAllClassesAsMap()`, `#getAllResourcesAsMap()`, `#getClassDependencyMap()` and
  `#getReverseClassDependencyMap()` did the same, so iterating one of them gave an order that depended
  on the hash codes of the keys and, for the maps built by the scanning threads, on how the scan
  happened to be scheduled. Two runs over the same classpath could write their output in two different
  orders. All of these are now sorted by key: by resource path, by class name, or by method or field
  name, and the lists nested inside them keep the order of the list they came from. If you were sorting
  the key set after the fact, you can drop that.
* **A module is now classified as a system module by where it came from, not by its name.** 4.x called
  a module a system module if its name started with `java.`, `jdk.`, `javafx.` or `oracle.`
  (`ModuleRef#isSystemModule()`). 5.x looks the name up in `java.lang.module.ModuleFinder#ofSystem()`
  and compares the location as well, so an application module named `java.something` is no longer
  mistaken for one of the JDK's, a module in a child layer cannot shadow a system module by taking its
  name, and a JDK module that does not use one of those four prefixes is no longer mistaken for one of
  yours. This decides what `enableSystemModules()` and `enableNonSystemModules()` reach, and what
  `Classpath#getSystemModules()` and `#getNonSystemModules()` return.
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
* **A type annotation can now reach its own annotation class.** In 4.x a type annotation was attached
  to its type signature after the signature had been given the `ScanResult`, so the annotation was left
  without one. It still knew its own name, so nothing threw, but everything that needs the annotation
  class was quietly wrong: `AnnotationInfo#getClassInfo()` returned null,
  `AnnotationInfo#getDefaultParameterValues()` returned an empty list,
  `AnnotationInfo#getParameterValues()` omitted every parameter left at its default value and did not
  convert a boxed array to a primitive array, and `AnnotationInfo#isInherited()` returned false. This
  affected every type annotation reached through `HierarchicalTypeSignature#getTypeAnnotationInfo()`
  and `MethodTypeSignature#getReceiverTypeAnnotationInfo()`. All of these now report the same values
  they report for a declaration annotation. As part of this, a `BaseTypeSignature` now holds a
  reference to the `ScanResult` like every other type signature, so that a type annotation on a
  primitive type works too; if you keep a `BaseTypeSignature` after closing the `ScanResult`, it now
  keeps that `ScanResult` reachable.
* **`Class-Path` and `Bundle-ClassPath` manifest entries are read with their specified syntax.** A
  `Class-Path` entry is a relative URL, and the JVM decodes its percent encoding, so `my%20lib.jar`
  names the jarfile `my lib.jar`. 4.x looked for a file named `my%20lib.jar`, so a jarfile with a
  space in its name could not be named at all. `Bundle-ClassPath` uses the OSGi header syntax, where a
  path may be surrounded by spaces, may be quoted, and may be followed by parameters such as
  `selection-filter`. 4.x split the entry on commas and used each part as it was, so
  `Bundle-ClassPath: ., inner.jar` looked for `" inner.jar"`, and a quoted path or a path with a
  parameter named nothing. Both are fixed in 4.x as well, from the release after 4.8.195.
* **A multi-release version number with a leading zero is not a version.** The JVM looks up a
  versioned entry by its version number written without leading zeros, so it never reads
  `META-INF/versions/09/`. 4.x read `09` as version 9, and since `09` sorts before `9`, an entry there
  could hide the entry of the same name in `META-INF/versions/9/`. Such an entry is now an ordinary
  resource, as it is to the JVM. Fixed in 4.x as well, from the release after 4.8.195.
* **A file whose attributes a `SecurityManager` will not let ClassGraph read is skipped.** In 4.x the
  `SecurityException` escaped from the directory walk, so the rest of that directory's classpath
  element was not scanned. The file is now skipped and the walk goes on, as it already did for a
  subdirectory that could not be read. Fixed in 4.x as well, from the release after 4.8.195.
* **Reading a nested jarfile into memory no longer allocates its whole declared length up front.** 4.x
  allocated a buffer as large as the zip entry's declared length, up to `maxBufferedJarRAMSize` (64MB
  by default), before reading anything. The first buffer is now at most 16MB, and it grows as data
  arrives. Fixed in 4.x as well, from the release after 4.8.195.
* **A `SecurityManager` that denies access to the buffer cleaner method no longer stops ClassGraph.**
  Below JDK 22, ClassGraph unmaps a memory-mapped file through a JDK-internal cleaner method, which
  needs `ReflectPermission("suppressAccessChecks")`. When that was denied, 4.x threw "Cannot get buffer
  cleaner method" from `new ClassGraph()`. Now the file is read without memory mapping instead, since
  a mapping that cannot be released keeps the file mapped (and on Windows, locked) until the buffer is
  garbage collected. Fixed in 4.x as well, from the release after 4.8.195.
* **Of two jarfile entries with the same name, the last one is now the one found.** `JarFile`, and so
  every classloader, reads the last of two same-named entries in a jarfile's central directory, but
  4.x reported the first as the resource, and opened the first when that entry was a nested jarfile.
  Now the earlier entry is ignored, so ClassGraph sees the same entry the JVM loads. Fixed in 4.x as
  well, from the release after 4.8.195.
* **A multi-release jarfile's entries are found in the order the jarfile lists them.** 4.x sorted them
  by version, newest first, and then by name, so its resources and classes were reported in that order.
  5.x keeps the order of the jarfile's central directory, as it does for any other jarfile.
* **The classpath element file of a nested jarfile is the outermost jarfile.** In 4.x,
  `Resource#getClasspathElementFile()` and `ClassInfo#getClasspathElementFile()` returned the outer
  jarfile when the nested jarfile was stored in it, but null, or a temporary file, when it was deflated.
  They now return the outermost jarfile either way, and `ScanResult#getClasspathFiles()` and
  `ClassGraph#getClasspathFiles()` list that jarfile once, however many jarfiles are nested within it.
  Fixed in 4.x as well, from the release after 4.8.195.
* **A local class is no longer reported as an anonymous inner class.** 4.x returned true from
  `ClassInfo#isAnonymousInnerClass()` for a named class declared in a method, constructor or
  initializer. Its 5.x name, `ClassInfo#isAnonymousClass()`, returns true only for an anonymous class,
  as `Class#isAnonymousClass()` does, and the new `ClassInfo#isLocalClass()` returns true for a local
  class. Fixed in 4.x as well, from the release after 4.8.195 (4.x has no `isLocalClass()`).
* **A local record, enum or interface is reported as static.** These are implicitly static, but
  `ClassInfo#isStatic()` returned false for them, because the `ACC_STATIC` flag is only in the class's
  own `InnerClasses` entry, which 4.x ignored for a local class. Fixed in 4.x as well, from the release
  after 4.8.195.
* **A type annotation on a constructor parameter of a local or anonymous class declared in a static
  method is attached to the right parameter.** 4.x assumed that the constructor of any non-static
  nested class has a leading enclosing-instance parameter, but a local or anonymous class declared in a
  static context has none, so a type annotation on its first parameter was dropped, or attached to the
  wrong parameter. Fixed in 4.x as well, from the release after 4.8.195.
* **`ClassInfo#getFullyQualifiedDefiningMethodName()` returns null for a class declared in an
  initializer.** 4.x returned `"Outer.<clinit>"` for an anonymous or local class declared in any
  initializer, including an instance initializer block or an instance field initializer, which javac
  compiles into the constructors. The classfile does not say which initializer the class is declared
  in, so null is now returned, as `Class#getEnclosingMethod()` does. Fixed in 4.x as well, from the
  release after 4.8.195.
* **A `'$'` with no name after it no longer turns a class reference into one name.** When a `'$'` in a
  class reference was not followed by a name, as in `"$$"` or a name ending in `'$'`, 4.x took the
  whole reference as one class name with no suffixes, type arguments and `'.'` separators included. So
  for `Lp/Outer<TT;>.Inner$;` (a Scala `object` in a generic class),
  `ClassRefTypeSignature#getFullyQualifiedClassName()` returned `"p.Outer<TT;>.Inner$"`. Now the `'$'`
  is part of the name before it: this reference has the base class name `"p.Outer"`, the type argument
  `T` and the suffix `"Inner$"`, and its fully-qualified class name is `"p.Outer$Inner$"`. For
  `Lp/A$$B;` the fully-qualified class name is still `"p.A$$B"`, but `getBaseClassName()` now returns
  `"p.A$"` and `getSuffixes()` returns `["B"]`. A `'.'` with no name after it is now a parse error.
  Fixed in 4.x as well, from the release after 4.8.195.
* **A `'$'` after a `'.'` in a class reference is part of the nested class name.** javac writes a `'.'`
  before a nested class once an enclosing class has type arguments, and the whole simple name of the
  nested class follows it. 4.x split that name at each `'$'`, so for `Lp/Outer<TT;>.Inner$Name;`
  `ClassRefTypeSignature#getSuffixes()` returned `["Inner", "Name"]`, and a type annotation on
  `Inner$Name` was attached to a class named `Name`. Now the suffix is `"Inner$Name"`. The
  fully-qualified class name, `"p.Outer$Inner$Name"`, is unchanged. Fixed in 4.x as well, from the
  release after 4.8.195.
* **`TypeVariableSignature#resolve()` finds type variables declared by an enclosing class.** A type
  variable used in an inner class, such as `T` in `class Outer<T> { class Inner { T t; } }`, used to
  resolve to an unbounded `TypeParameter` named `T`, because only the class it is used in was
  searched. Now the classes that an inner class is nested in are searched too, innermost first. Fixed
  in 4.x as well, from the release after 4.8.195.
* **A type variable declared by a method no longer equals one declared by the class.** In
  `class C<T> { <T> void m(T t) {} }`, the `T` of `m`'s parameter used to equal the `T` of a field of
  type `T`, since only the name and the class were compared. Now the two are not equal. Fixed in 4.x
  as well, from the release after 4.8.195.
* **`AnnotationParameterValue#equals` and `#hashCode` agree with `#compareTo`.** Array values are
  compared element by element, and an array held as `Object[]` equals the `int[]` (or other primitive
  or `String[]` array) holding the same values. This happens for an empty array, which stays
  `Object[]` when the annotation class was not scanned, since its element type cannot then be known.
  `compareTo` already treated the two as equal, but `equals` did not. Fixed in 4.x as well, from the
  release after 4.8.195.
* **`ScanResult#getAllClassesAsMap()` holds the same classes as `#getAllClasses()`.** In 4.x it
  returned every class the scan had a `ClassInfo` object for, including classes outside the accepted
  packages that the scan came across, such as `java.lang.Object` and the supertypes and nested classes
  of an external superclass, even when `ClassGraph#enableExternalClasses()` was not called. Those are now
  left out, as they are from `getAllClasses()`. To look up one of them, call
  `ScanResult#getClassInfo(String)`, which still returns it.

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
`enableClassLoaders`, `enableClasspathEntries`, `ignoreParentClassLoaders`,
`enableSystemModules`, `enableNonSystemModules`, `enableModuleLayers`, `enableDetectedModuleLayers`,
`registerClassLoaderHandler`,
`allowURLScheme`, `denyURLScheme`, `verbose`), and finds classpath elements from the same custom
container classloaders: Spring Boot,
Tomcat, JBoss, WebLogic, Quarkus and the rest.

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

Note that it reports where classes and resources *would be* loaded from, so an element that is named
but is not there is still reported, and a nested jar is reported in the `outer.jar!/inner.jar` form
rather than being extracted. `ClassGraph#getClasspathFiles()` and friends still drop the elements that
are not there and strip package roots, so they remain the ones to use when you need real files.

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

Directory entries, encrypted entries and entries stored with an unsupported compression method are not
reported, and for a multi-release jarfile only the newest version of each entry the running JVM can
use is reported, unless the `Vfs` was constructed with multi-release versioning disabled. Settings
are passed as a `VfsSpec`, whose setters chain, so this is
`new Vfs(new VfsSpec().disableMultiReleaseVersions())`. The `Vfs` owns every root it opened, and
each root owns the file handles, memory mappings and temporary files behind it, so the `Vfs` must be
closed, and it must stay open for as long as its entries are being read; a single root can be closed
early, to release what it holds while the `Vfs` stays open. It is also safe to use from many threads at once, unlike
`java.util.zip.ZipFile`, which serializes every public method on the instance monitor.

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
classloader looks for either. Check first whether you need one at all: a `URLClassLoader`
subclass is read automatically, and needs a handler of its own only if it searches its classpath in a
different order. When more than one handler can handle the same classloader, only the handlers that
name the most specific classloader class are used, so a handler that names a subclass of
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
  and `ClassRefOrTypeVariableSignature`) are sealed, so a pattern `switch` over a `TypeSignature` (Java 21 or
  later) can list every subclass and needs no `default` case.

## Appendix A: internal package moves

ClassGraph's internal classes used to live under a top-level `nonapi` package. Each library's
internals now sit in a package named `internal` under that library's own package, exported only to
the ClassGraph libraries above it. The core library is the exception: nothing is layered on top of
it, so its internals need no export at all, and are package-private in `io.github.classgraph`.

These packages moved as a whole:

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

`Parser` and `ParseException` were renamed `TypeSignatureParser` and `TypeSignatureParseException`
when they moved, since parsing type signatures is all they do.

The readers are the one exception to "internals moved to an `internal` package": they are useful on
their own, so `io.github.classgraph.vfs.reader` is exported, and `RandomAccessReader`,
`SequentialReader` and the four classes that implement them are public API. Two things changed in
the contract of the two bulk `read` methods, `read(long srcOffset, byte[] dstArr, int dstArrStart,
int numBytes)` and its `ByteBuffer` twin:

* **A destination with no room left now returns 0, where 4.x returned -1.** In 4.x, -1 meant both
  "the content ended" and "there is nowhere to put it", so a caller copying in blocks could be told
  the content had ended when it had not, and silently truncate. Only the end of the content is now
  reported as the end of the content.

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

`ClassfileReader` moved here too, renamed `RandomAccessOrSequentialReader`: it reads content that
may or may not be seekable, buffering as much of a stream as has been read, and reading classfiles
is only its most common use. It is the one reader with a 2GB limit, since it buffers into a
`byte[]`; the others read straight from their backing array, buffer or file, and are limited only by
what that holds.
Its `currPos()` method is now `position()`, and is declared by `SequentialReader`, so code that
holds only a `SequentialReader` can find out where it is.

The other four packages were split up, because each had collected classes belonging to different
libraries:

* **`nonapi.io.github.classgraph.utils`** was a grab bag. `Assert`, `CollectionUtils`,
  `ProxyingInputStream`, `StringUtils` and `VersionFinder` are in
  `io.github.classgraph.base.internal.utils`; the path and URL code (`FastPathResolver`,
  `FileUtils`, and `URLPathEncoder`, now `URLPaths`) is in
  `io.github.classgraph.base.internal.path`; and `LogNode` is now public API, in
  `io.github.classgraph.base`. `JarUtils` was three unrelated things under one name, so
  it is gone: splitting and joining path strings is `PathList` and reading their syntax is
  `PathSyntax`, both in `io.github.classgraph.base.internal.path`, converting between a classfile
  path and a class name is the package-private `ClassNames` in `io.github.classgraph`. The automatic
  module-name helper was deleted: a filename-derived name is a property of a jar that the JVM has
  resolved on a module path, and is obtained from its `ModuleReference`; an ordinary classpath jar
  must not be assigned one.
* **`nonapi.io.github.classgraph.concurrency`** held both shared machinery and the scanner's thread
  pool. `InterruptionChecker` and `SingletonMap` are used by every library, so they are in
  `io.github.classgraph.base.internal.concurrency`; `WorkQueue`, `SimpleThreadFactory` and
  `AutoCloseableExecutorService` only ever run a scan, so they are package-private in
  `io.github.classgraph`.
* **`nonapi.io.github.classgraph.scanspec`** held the settings of a scan, which are now split across
  the libraries that read them: `ScanSpec` is package-private in `io.github.classgraph`, the
  classpath and classloader settings are `ClasspathSpec` in
  `io.github.classgraph.classpath.internal`, the jarfile-reading settings are `VfsSpec` in
  `io.github.classgraph.vfs`, where they are public API, and `AcceptReject` (which is glob matching
  rather than a setting) is in `io.github.classgraph.base.internal.filter`.
* **`nonapi.io.github.classgraph.classpath`** is now mostly public API: `ClasspathFinder`,
  `ClasspathOrder` and `ClassLoaderOrder` are in `io.github.classgraph.classpath`, along with the
  rest of [the new classpath API](#find-the-classpath-without-scanning). `ClasspathOrder` and
  `ClassLoaderOrder` are now interfaces, and their implementations, `ClasspathOrderBuilder` and
  `ClassLoaderOrderBuilder`, stayed internal, in `io.github.classgraph.classpath.internal`, along
  with `ClassLoaderFinder`, `ModuleFinder`, `CallStackReader` (now `CallStack`) and
  `ClassLoaderProbe`, which holds the classpath-order building that the 4.x `ClasspathFinder` did.
  `SystemJarFinder` is gone: it
  looked for the `rt.jar` and `lib/ext` jars of a pre-JDK-9 runtime, which 5.x does not run on.

Nothing in the public API refers to the internal packages, so their moves only affect code that
reached into ClassGraph's internals, and OSGi or JPMS configuration that names them. If you were
depending on an internal class, say so in an
[issue](https://github.com/classgraph/classgraph/issues), since it usually means something is missing
from the public API.

Note also that `Classpath` is spelled with a lowercase `p` throughout the new classpath API
(`Classpath`, `ClasspathEntry`, `ClasspathFinder`), matching `ClassGraph#getClasspath()`,
`#enableClasspath()` and the other long-standing method names.

## Appendix B: the ClassGraph 4.x documentation

The wiki documents the 5.x API. To read the 4.x documentation:

```bash
git clone https://github.com/classgraph/classgraph.wiki.git
cd classgraph.wiki
git checkout v4
```

The 4.x source remains on the [`v4` branch](https://github.com/classgraph/classgraph/tree/v4) of the
main repository, and every 4.x release is listed on the
[releases page](https://github.com/classgraph/classgraph/releases). The Javadoc of each 4.x version
remains on [javadoc.io](https://javadoc.io/doc/io.github.classgraph/classgraph/).

The `v4` branch stays open for backwards-compatibility fixes, so 4.x code that cannot be ported yet
is not stranded.
