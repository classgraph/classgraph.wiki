ClassGraph 5.x does not maintain source or binary compatibility with ClassGraph 4.x. This page is a
complete, step-by-step guide to porting a project from the 4.x API to the 5.x API.

Most of the work is mechanical renaming, and the compiler finds nearly all of it for you. The part
that needs attention is [Step 8](#step-8-review-the-changes-that-compile-but-behave-differently):
a small number of changes leave your code compiling, but make it behave differently.

## Contents

* [Porting with Claude Code](#porting-with-claude-code)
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
* [Appendix C: bugs fixed in 5.x](#appendix-c-bugs-fixed-in-5x)

## Porting with Claude Code

This guide is written to be followed literally, by a person or by a coding agent. If you use
[Claude Code](https://claude.com/claude-code), open a terminal in your project's git repository and
give it this prompt:

> Port this repository from the ClassGraph 4.x API to the ClassGraph 5.x API, by following
> https://github.com/classgraph/classgraph/wiki/Porting-ClassGraph-4.x-code-to-ClassGraph-5.x
> exactly. Work through the steps in order. Do not skip Step 8 — those are the changes that still
> compile but behave differently, so the compiler will not find them for you. When you are done,
> build the project and run its tests, and tell me every place where you had to make a judgment call.

Commit your work first, so that you can read the diff afterwards and revert if you need to.

Two things to tell it if they apply to your project: that you are porting a **library** whose own API
exposes ClassGraph types (so the renames propagate to your users), and any place where you rely on
ClassGraph's behavior in a way the guide should not silently change.

## Step 1: Update the dependency

ClassGraph 4.x shipped as one jar. ClassGraph 5.x is split into several, so that a project depends
only on the part of ClassGraph it uses. Each artifact depends on the one above it:

| Artifact | Java module | Contents |
| --- | --- | --- |
| `io.github.classgraph:classgraph-base` | `io.github.classgraph.base` | Shared internals; no API of its own |
| `io.github.classgraph:classgraph-vfs` | `io.github.classgraph.vfs` | Reading jarfiles, including nested jarfiles |
| `io.github.classgraph:classgraph-classpath` | `io.github.classgraph.classpath` | Finding the classpath and the module path |
| `io.github.classgraph:classgraph` | `io.github.classgraph` | Scanning, and the class graph API |
| `io.github.classgraph:classgraph-viz` | `io.github.classgraph.viz` | GraphViz .dot file generation |

**If you use the scanning API** (`new ClassGraph()`, `ScanResult`, `ClassInfo` and the rest), keep
depending on `classgraph` — the artifact id and group id are unchanged, and the other artifacts come
in transitively:

```xml
<dependency>
    <groupId>io.github.classgraph</groupId>
    <artifactId>classgraph</artifactId>
    <version>5.0.0</version>
</dependency>
```

**If you also generate GraphViz .dot files**, add `classgraph-viz` as well — the generators are no
longer in the core artifact (see [Step 6](#graphviz-dot-file-generation)).

**If you use only the classpath finder or only the jarfile reader**, you can now depend on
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
requires io.github.classgraph.vfs;      // Only if you use ArchiveReader directly
```

If you use `maven-shade-plugin`, the packages to relocate have changed: there is no longer a `nonapi`
top-level package, so relocating `io.github.classgraph` now covers all of ClassGraph. See
[Shading ClassGraph](https://github.com/classgraph/classgraph/wiki/Shading-ClassGraph).

## Step 3: Rename the deprecated methods

Everything that was deprecated in 4.x has been removed. Each has a direct replacement with the same
behavior, so these are pure renames:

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

## Step 4: Rename the hierarchy and annotation queries

In 4.x, `getSubclasses()`, `getInterfaces()`, `getAnnotationInfo()` and the rest returned the
**transitive** answer, and you narrowed it to the directly-related classes by calling `.directOnly()`.
Nothing in the name said which one you were getting. Each query is now spelled out as either
`getAll...` (transitive — what 4.x returned) or `getDirect...` (what `.directOnly()` gave you).

**Read this table carefully.** The 4.x name is gone, so your code will not compile until you choose
one of the two columns, and the safe default — the one that preserves 4.x behavior — is the middle
column, not the right one.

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

Three notes:

* **`PackageInfo` and `ModuleInfo` are the exception.** Their 4.x `getAnnotationInfo(...)` returned
  only the annotations written on `package-info.class` / `module-info.class`, without expanding
  meta-annotations. So for these two classes, the 4.x behavior is `getDirectAnnotationInfo(...)`,
  **not** `getAllAnnotationInfo(...)`. Both classes now carry the same twelve-method annotation
  surface as `ClassInfo`, so `getAllAnnotationInfo()` on a package or module now expands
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
* The no-argument `ScanResult#getAllInterfaces()` — "every interface in the scan result" — is
  **unchanged**. Only the two per-class overloads are renamed.

All twelve annotation methods now come from a new public interface, `HasAnnotations`, implemented by
`ClassInfo`, `FieldInfo`, `MethodInfo`, `MethodParameterInfo`, `PackageInfo` and `ModuleInfo`. This is
additive — every method keeps its name and signature — but it lets you write a method that accepts any
annotated element:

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

Both time values were already in milliseconds since the epoch, and are unchanged; the names now say
so. `Resource#getLastModifiedMillis()` still returns `0L` when the time is unknown.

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
| `getLocationString()` | `location().map(URI::toString).orElse(null)` |
| `open()` | `open()` |

`ModuleRef#getPackages()` returned the package names **sorted**; `descriptor().packages()` returns
them in no particular order. Sort them yourself if the order matters.

Four `ModuleRef` members have no equivalent:

* `getLayer()` — you supplied the layer to `addModuleLayer()`, or it is `ModuleLayer.boot()`.
  ClassGraph no longer holds it, because holding it kept that layer's classloaders alive.
* `getClassLoader()` — loading classes is now your job; see [Step 6](#classloading).
* `isSystemModule()` — this was a scanning-time classification, not a property of a module, and is
  now internal to ClassGraph.
* `getLocationFile()` — use `location()`, which gives you the `URI`.

### Module arguments are now strongly typed

| ClassGraph 4.x | ClassGraph 5.x |
| --- | --- |
| `ClassGraph#addModuleLayer(Object)` | `ClassGraph#addModuleLayer(ModuleLayer)` |
| `ClassGraph#overrideModuleLayers(Object...)` | `ClassGraph#overrideModuleLayers(ModuleLayer...)` |

If you already passed a `ModuleLayer`, no source change is needed — but the call must be recompiled.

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

`ModulePathInfo` has moved from `io.github.classgraph` to `io.github.classgraph.classpath` — update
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
        ScanResult scanResult = new ClassGraph().overrideClassLoaders(classLoader)
                .enableAllInfo().scan()) {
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
of the classloader the classfile was found under — an identifier for logging and for working out where
a class came from, not a classloader you can load with. It is null if the class was not itself scanned,
or was found in a module loaded by the bootstrap classloader.

More generally: **no object a 5.x scan produces holds a classloader.** Not `ScanResult`, not
`ClassInfo`, not `Resource`. The classloaders and module layers you pass to `addClassLoader()`,
`overrideClassLoaders()`, `addModuleLayer()` and `overrideModuleLayers()` are held by the `ClassGraph`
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
read the values you need out of the `ScanResult` and generate your own JSON from them — which also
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

The eight overloads — the widest of which took two floats and six booleans — are replaced by
`GraphVizDotFileOptions`, whose no-argument constructor holds the defaults and whose methods each
switch one option away from its default:

```java
GraphVizDotFile.generate(scanResult, scanResult.getAllClasses(),
        new GraphVizDotFileOptions().layoutSize(12, 8).hideFields().hideMethods());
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

The options, with their defaults: `layoutSize(10.5f, 8.0f)`; `hideFields()`,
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
  annotations within a class box are now sorted rather than in classfile order; and long annotation
  lists now wrap instead of making the node very wide. If you compare generated .dot files against
  stored expected output, regenerate that output.

`writeFromInterClassDependencies(scanResult, classes, path)` is new — in 4.x the dependency graph
could only be generated as a string.

### The callback interfaces

ClassGraph's ten single-method interfaces are gone, replaced by the JDK functional interfaces they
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
| `ClassGraph.ScanResultProcessor` | `Consumer<ScanResult>` |
| `ClassGraph.FailureHandler` | `Consumer<Throwable>` |

**A lambda or method reference compiles unchanged** — the shape of the argument is the same. What has
to change is code that *names* one of the types (an anonymous class, a field holding a filter, a class
that implements one), and the method name inside it:

* the filters' `accept(...)` becomes `Predicate#test(...)`
* `ScanResultProcessor#processScanResult(...)` becomes `Consumer#accept(...)`
* `FailureHandler#onFailure(...)` becomes `Consumer#accept(...)`

In exchange you get the JDK's combinators: `filter(p.negate())`, `filter(p1.and(p2))`,
`filter(p1.or(p2))`.

`ResourceList`'s `ByteArrayConsumer`, `InputStreamConsumer` and `ByteBufferConsumer` are **kept**,
because their methods throw `IOException` and no JDK functional interface does.

### Narcissus is now automatic

In 4.x you added Narcissus to your project *and* selected it in code. In 5.x, adding the dependency is
the whole of it — ClassGraph looks for Narcissus when it starts up and uses it if it is present:

| Removed in 5.x | Use instead |
| --- | --- |
| `ClassGraph.CircumventEncapsulationMethod` (enum) | Nothing — just add the Narcissus dependency |
| `ClassGraph#getCircumventEncapsulationMethod()` | Nothing |
| `ClassGraph#setCircumventEncapsulationMethod(...)` | Nothing |

Delete those calls. If your project sets the 4.x field `ClassGraph.CIRCUMVENT_ENCAPSULATION`, delete
that too.

One thing to be ready for: on JDK 24+, loading Narcissus's native library draws a warning unless the
JVM was launched with `--enable-native-access=ALL-UNNAMED` ([JEP 472](https://openjdk.org/jeps/472)).
Add that flag to your launch command. This is not cosmetic for long — the JEP states that restricted
methods will be refused outright in a later release.

Adding Narcissus can change what a scan finds, which is the reason to add it: without it, ClassGraph
cannot read the JDK classloaders' private `ucp` field on JDK 16+, and falls back to the
`java.class.path` system property, which does not cover classpath entries added by a Java agent, boot
classpath appends, the parents of a classloader passed to `overrideClassLoaders()`, or entries a
search path holds only in internal bookkeeping.

### `enableMemoryMapping()`

Removed; delete the call. ClassGraph now decides by platform: it memory-maps on Windows, and reads
through the file channel on Linux and macOS. There is nothing to configure.

The decision came out of a benchmark across all three platforms, two JDKs, three workloads and both
warm and cold page caches. Its conclusions:

* **Windows: mapping is 16% to 38% faster**, on both JDKs and all three workloads, with the ranges not
  even overlapping. This is the largest single effect measured.
* **Linux: 0% to 10% faster warm, a wash cold** — and up to **37% slower** on a cold page cache when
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
  avoiding on Linux — the gap is the same 4% at 1 thread and at 32.

Mapping everywhere would regress the cold, resource-heavy Linux case; mapping nowhere would give up
the Windows win; and leaving it as an opt-in asks a question no one can answer without repeating the
whole exercise on their own workload. The numbers, the method and the tools are on the
[Memory mapping benchmark](https://github.com/classgraph/classgraph/wiki/Memory-Mapping-Benchmark)
page.

### `acceptLibOrExtJars()` and `rejectLibOrExtJars()`

Removed; delete the calls. The JRE/JDK extension mechanism they searched was removed from the JDK in
JDK 9 (JEP 220), so on every JDK that ClassGraph 5.x supports there are no such jars to match.
Relatedly, `ClassGraph#enableSystemJarsAndModules()` now only affects system modules and packages; it
no longer adds any jars to the classpath.

### `ResourceList#forEach*ThrowingIOException`

Each of the three `forEach*` families had grown three method names and two consumer interfaces. Each
is now two methods — one that propagates `IOException`, one that ignores it:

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

⚠️ **`forEachByteArray(consumer)` is a silent behavior change** — see
[Step 8](#forEach-now-throws-ioexception).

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

### `CloseableByteBuffer#close()` no longer declares `IOException`

Nothing in it can throw one. Drop the `catch (IOException)` around a `CloseableByteBuffer` used in a
try-with-resources: if there is nothing else in the block that can throw `IOException`, the `catch`
has to go, since catching a checked exception that cannot be thrown does not compile.

### `ClassGraphException` no longer extends `IllegalArgumentException`

It extends `RuntimeException` directly — a failed scan is not a bad argument, and catching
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
  (`inputStream`, `byteBuffer`, `length`) and `HierarchicalTypeSignature` (`typeAnnotationInfo`) —
  every one of these already had a public getter, so use that
* the `protected` constructors of `ClassInfo`, `ClassMemberInfo`, `HierarchicalTypeSignature`,
  `TypeSignature`, `ReferenceTypeSignature`, `ClassRefOrTypeVariableSignature` and `TypeParameter`,
  and `MethodParameterInfo#setScanResult` — these classes only ever come from a scan, so subclassing
  them outside ClassGraph never worked

### Nullability is now declared

The API is annotated [`@NullMarked`](https://jspecify.dev/): **every type in a signature is non-null
unless it is explicitly annotated `@Nullable`.** Nothing changes at runtime — this documents behavior
that was already the case — but if you use a null-analysis tool that understands JSpecify (IntelliJ
IDEA, Eclipse JDT, NullAway, Kotlin), it will now flag calls that dereference a nullable ClassGraph
result without checking it, and calls that pass null where ClassGraph does not accept null. **Those
are pre-existing latent bugs in your code, not new restrictions** — fix them rather than suppressing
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

### `getSuperclass()` now returns `Object` rather than null

4.x hid `java.lang.Object` from the class graph. 5.x does not, which changes four things:

* `ClassInfo#getSuperclass()` now returns `Object` for a standard class that extends no other class,
  instead of null. As with `Class#getSuperclass()`, null is now returned only for `Object` itself and
  for interfaces.
* `ClassInfo#getAllSuperclasses()` and `ScanResult#getAllSuperclasses(...)` now end with `Object`, if
  the whole superclass chain was scanned. In 4.x `Object` was always excluded.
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

// ClassGraph 5.x — if you do not want to visit Object
for (ClassInfo ci = classInfo; ci != null && !ci.getName().equals("java.lang.Object");
        ci = ci.getSuperclass()) { ... }
```

Rendered output is unchanged: `ClassInfo#toString()` and the type signature classes still leave out an
`extends java.lang.Object` clause, and neither the .dot file nor `getClassDependencies()` includes
`Object`.

### There is now one glob syntax, used everywhere

4.x had three different glob dialects, and which one you got depended on which method you called.
There is now one, shared by every accept/reject criterion and by
`ScanResult#getResourcesMatchingWildcard()`:

| Wildcard | Matches |
| --- | --- |
| `*` | zero or more characters **within one** package or path segment |
| `**` | zero or more whole segments — must form a complete segment on its own |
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
| `acceptModules("java.*")` | `acceptModules("java.**")` | same — `"java.*"` now matches `java.base` but not `java.xml.crypto` |
| `acceptClasspathElementsContainingResourcePath("META-INF/*")` | `...("META-INF/**")` | same, for `/` |
| `getResourcesMatchingWildcard("**.txt")` | `getResourcesMatchingWildcard("**/*.txt")` | `**` must be a whole segment; the old form now throws `IllegalArgumentException` |
| `getResourcesMatchingWildcard("[abc].txt")` | `getResourcesMatchingPattern(Pattern)` | regex syntax is no longer passed through to the regex engine |
| a jar or resource glob containing `?` | `getResourcesMatchingPattern(Pattern)`, or escape it | `?` was matched literally by the class/jar/module globs, and now matches one character |

Two 4.x behaviors change in the direction of matching *more*, so a glob that used to match nothing may
now start matching. Both are bug fixes, and both are also fixed in the final 4.x release:

* A class, jar or module glob containing a regex metacharacter other than `.` had that character
  copied into the pattern unescaped, so it was interpreted as regex syntax — the `$` in the binary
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

### Downward queries no longer return external classes

An *external class* is one that was reached during a scan without being accepted itself — typically
the superclass or an interface of an accepted class. 4.x decided whether to report external classes
based on whether the class the query started from was itself external, so the same query could include
or exclude them depending on where in the hierarchy it was asked. The rule in 5.x:

* A query that looks **upwards** — for superclasses, interfaces, annotations, meta-annotations or
  outer classes — **includes** external classes, as in 4.x. It is reporting what an accepted classfile
  itself declares.
* A query that looks **downwards** — `getAllSubclasses()`, `getDirectSubclasses()`,
  `getAllClassesImplementing()`, `getDirectClassesImplementing()`, `getAllSubinterfaces()`,
  `getDirectSubinterfaces()`, `getClassesWithAnnotation()`, `getClassesWithMethodAnnotation()`,
  `getClassesWithFieldAnnotation()` and the rest of that family — returns **only accepted classes**.

Only the downward queries change. If you were relying on external classes coming back from one, call
`ClassGraph#enableExternalClasses()`, which returns them along with all the other external classes the
scan reached.

Classes only reachable *through* an external class are still found: if an accepted class extends an
external class that implements `I`, the accepted class is still returned by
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
`enableAnnotationInfo()`, the queries that include inherited members — `getMethodInfo()`,
`getFieldInfo()`, `getAnnotationInfo()` and their variants — now report the members a class inherits
from JDK supertypes. An annotation type, for example, now reports `annotationType()`, `equals()`,
`hashCode()` and `toString()`, inherited from `java.lang.annotation.Annotation`. **The
`getDeclared...` queries are unaffected**, so if you want only what the class itself declares, use
those.

No JDK class, package or module is added to the scan result by this: the classes read this way are
external classes, so they do not appear in `getAllClasses()` unless `enableExternalClasses()` is
called. `java.lang.Object` is still never read, so its methods and fields are never reported.

Only **reject** criteria stop a classfile being read this way: a module excluded with
`rejectModules()` is never read from, but a module that simply was not accepted can still have
individual classfiles read out of it. This is the rule that already applied to classes. And nothing
changes at all where ClassGraph does not enumerate modules — after `disableModuleScanning()`, or
after `overrideClasspath()` or `overrideClassLoaders()` without the application classloader — unless
a module is asked for by name, or `enableSystemJarsAndModules()` is called.

### Collections returned by the API are now unmodifiable

**Every `List` and `Map` handed back by the public API is unmodifiable.** In 4.x some were and some
were not, with no way to tell from the signature — and several of the modifiable ones were
ClassGraph's own internal lists, so writing to a returned list silently corrupted the scan result.

`add`, `remove`, `set`, `clear`, `sort`, `removeIf`, `replaceAll`, `put` and the rest now throw
`UnsupportedOperationException`, as do the iterators, list iterators and sublists obtained from them.
This includes derived lists (`filter()`, `union()`, `intersect()`, `exclude()`, `directOnly()`), the
plain `List` returns such as `InfoList#getNames()` and `ResourceList#getPaths()`, and the lists nested
inside returned maps such as `MethodInfoList#asMap()` and `ResourceList#asMap()`.

**Search for:** any call to a mutating method on a value that came from ClassGraph, and any
`Collections.sort(...)` over one. Copy first: `new ArrayList<>(list)`, `new HashMap<>(map)`. Lists you
construct yourself, through a public constructor such as `new ClassInfoList(collection)`, are still
modifiable.

Note that a mutation which would not have changed the list — `clear()` on an empty one,
`addAll(List.of())`, `retainAll()` with a collection that already holds everything — threw in some 4.x
cases and silently did nothing in others. All of them now throw.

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
  scanned with the remaining criteria** — so a null in a list of package names quietly widened the
  scan. This is the one most likely to be hiding in a program that builds its criteria at runtime.
* `ClassGraph#addClassLoader(null)` and `#addModuleLayer(null)` were ignored.
* `ScanResult#getClassInfo`, `#getPackageInfo`, `#getModuleInfo`, `#getResourcesWithLeafName`,
  `ClassInfo#getFieldInfo(String)`, `#getMethodInfo(String)`, `ClassInfoList#get(String)`,
  `MethodInfoList#get(String)`, `ResourceList#get(String)`, `PackageInfo#getClassInfo(String)` and
  `ModuleInfo#getClassInfo(String)` returned null for a null name.
* `ClassInfo#hasAnnotation(String)`, `#hasDeclaredMethod(String)`, `ClassInfoList#containsName(String)`
  and the other `has*`/`contains*` queries returned false for a null name.

**Search for:** any ClassGraph call whose argument can be null at runtime — a value read from
configuration, a map lookup, an optional field. Code that relied on passing null to mean "no filter"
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

`IllegalArgumentException` is now thrown only where an argument is present but invalid — a malformed
glob, or a type signature string that does not parse.

⚠️ **`PackageInfo` and `ModuleInfo` are new to the "Please call `enableAnnotationInfo()`" guard.** In
4.x, asking a package or module for its annotations without having enabled annotation info returned an
empty list, so a forgotten call looked like a package with no annotations. It now throws. If your code
reads package or module annotations, make sure `enableAnnotationInfo()` (or `enableAllInfo()`) is
called before `scan()`.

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
  `Annotation#toString()` renders them:

  | Value | 4.x | 5.x |
  | --- | --- | --- |
  | `String[]` | `{a, b}` | `{"a", "b"}` |
  | `char[]` | `{a, b}` | `{'a', 'b'}` |
  | `byte` | `1` | `(byte)0x01` |
  | `long` | `4` | `4L` |
  | `float` | `1.5` | `1.5f` |
  | `Float.NaN` | `NaN` | `0.0f/0.0f` |
  | `Double.POSITIVE_INFINITY` | `Infinity` | `1.0/0.0` |

  String and character escaping now covers everything the JDK escapes, rather than just the quote
  characters, `\n` and `\r`.
* **A field's constant initializer value is escaped the same way**, in `FieldInfo#toString()`.
* **`PackageInfo#toString()` and `ModuleInfo#toString()` name what they are** — `package com.xyz` and
  `module java.base`, rather than the bare name. Call `getName()` for the name alone.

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

### `AnnotationParameterValue#getValue()` returns the stored array

For an array of a reference type (`String[]`, `Class[]`, arrays of enum constants or nested
annotations), 4.x rebuilt a fresh array on every call; arrays of primitive types were returned by
reference. Both are now returned by reference. **Writing to the returned array now changes what later
calls return** — copy it first if you need to modify it.

### Other behavior changes worth a look

* **`enableURLScheme()` now rejects anything that is not a URL scheme.** 4.x only checked that the
  argument was at least two characters, so `enableURLScheme("s3:")` — written with its colon, an easy
  mistake — was accepted and then never matched anything. The argument must now be a scheme name as
  defined by RFC 3986, and `IllegalArgumentException` is thrown if it is not.
* **A system module accepted by name is now scanned without `enableSystemJarsAndModules()`.** In 4.x,
  `acceptModules("jdk.compiler")` found nothing unless `enableSystemJarsAndModules()` was also called.
  If your code calls both, you can drop the second one — it now means "scan *all* system modules",
  which is more than you asked for.
* **The JDK's application and platform classloaders are now mapped to the scanning mechanism that can
  reach their classes**, for `addClassLoader()` as well as `overrideClassLoaders()`. Passing the
  application classloader now also scans the application's own modules (in 4.x it found nothing at all
  in an application launched on the module path); passing the platform classloader now scans the
  system modules rather than the application classpath.
* **Classloader delegation order is now respected.** In 4.x every classloader was placed in the
  classpath ahead of the classloaders it delegates to, whatever its real delegation order, so for a
  parent-first classloader the classpath came back in the reverse of the order the JVM resolves
  classes in. This affects the order of `ScanResult#getClasspath()` and friends, and which copy of a
  class defined in more than one classpath element is reported. It does not change anything for the
  JDK's own classloaders in a normal application.
* **A jar or directory reachable both as a module and as a classpath entry is now listed once**, as
  the module. This is a bug fix — the methods were always documented to return the *unique* classpath
  elements — and it does not change which classes or resources a scan returns.
* **Reading from a `Resource`'s `InputStream` after closing it** now fails with
  `IOException: Stream closed` rather than `NullPointerException`.
* **Malformed classfiles are now reported rather than silently producing null names.** Where 4.x
  carried a null through into the scan result — producing entries whose name was null or a string
  containing `"null"` — 5.x throws `ClassfileFormatException`, which the scanner catches per
  classfile: the classfile is logged as invalid and skipped, and the rest of the scan proceeds. Valid
  classfiles are unaffected.
* **`ClassGraph` no longer runs its reflective calls inside `AccessController#doPrivileged`.** This
  only affects you if you run on JDK 17–23, explicitly opt in with `-Djava.security.manager=allow`,
  and grant ClassGraph's jar more permissions than the calling code — in which case, grant the calling
  code the same permissions instead. The Security Manager is permanently disabled in JDK 24 (JEP 486).
* **`ModuleInfo#getPackageInfo()` is now unmodifiable for a module with no packages too.** It used to
  return a fresh modifiable empty list in that one case, and an unmodifiable one otherwise. Adding to
  the returned list never affected the scan result, so the only change is that it now throws
  `UnsupportedOperationException`.
* **Method annotations now wrap in the class graph `.dot` file.** In the node for a class, each method
  is a row of three cells — its annotations, its name, and its parameters — and only the parameter
  cell wrapped, so a class with heavily annotated methods produced a node many times wider than it
  needed to be. The annotation cell now wraps at the same width. The same annotations, methods and
  parameters are listed; only the layout changes.
* **`getURL()` now works for system modules and jlink'd runtime images.** `Resource#getURL()`,
  `Resource#getClasspathElementURL()`, `ClassInfo#getClasspathElementURL()` and
  `ResourceList#getURLs()` were documented to throw `IllegalStateException` for a `jrt:` location.
  That has not been true since JDK 9, and the documented exception is gone. If you wrote a fallback
  path for it, you can delete it.

## Step 9: Rebuild and test

1. Build the project. Fix any remaining compile errors using the tables above.
2. Run your test suite.
3. If any test compares against stored expected output — `.dot` files, `toString()` output, ordered
   classpath listings, lists of subclasses or annotations — check the failures against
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
try (Classpath classpath = new ClasspathFinder().find()) {
    for (ClasspathEntry entry : classpath.getEntries()) {
        System.out.println(entry.location());
    }
}
```

`ClasspathFinder` has the same classloader, module layer and classpath override methods as
`ClassGraph` (`overrideClasspath`, `overrideClassLoaders`, `addClassLoader`,
`ignoreParentClassLoaders`, `overrideModuleLayers`, `addModuleLayer`, `ignoreModules`, `verbose`), and
finds classpath elements from the same custom container classloaders — Spring Boot, Tomcat, JBoss,
WebLogic, Quarkus and the rest.

The classpath it returns is the full, expanded classpath: the jarfiles in a jar's automatic lib dirs
(`lib/`, `BOOT-INF/lib/`, `WEB-INF/lib/`), and the entries of its manifest's `Class-Path` and
`Bundle-ClassPath` attributes, followed recursively, each reported directly after the element that
declared it. Reading those manifests means opening the jarfiles, so `Classpath` is `AutoCloseable`;
the entries can still be read after it has been closed.

Note that it reports where classes and resources *would be* loaded from, so an element that is named
but is not there is still reported, and a nested jar is reported in the `outer.jar!/inner.jar` form
rather than being extracted. `ClassGraph#getClasspathFiles()` and friends still drop the elements that
are not there and strip package roots, so they remain the ones to use when you need real files.

### Read jarfiles, including nested jarfiles, without scanning

`classgraph-vfs` is ClassGraph's zipfile reader, which is faster than `java.util.zip.ZipFile` and can
read a jarfile nested inside another jarfile — as produced by Spring Boot and other executable-jar
formats — without extracting it to a temporary directory first:

```java
try (ArchiveReader reader = new ArchiveReader()) {
    for (ArchiveEntry entry : reader.open("outer.jar!/lib/inner.jar").getEntries()) {
        System.out.println(entry.getName() + " (" + entry.getUncompressedSize() + " bytes)");
    }
}
```

Nested jarfiles are named by separating each jarfile from the one that encloses it with `"!/"`, to any
depth; a trailing `"!/"` section naming a directory rather than a jarfile is used as the package root
(`"spring-boot-app.jar!/BOOT-INF/classes"`), so entry names are reported relative to it. An entry's
content is read with `ArchiveEntry#open()` or `#readAllBytes()`.

Directory entries, encrypted entries and entries stored with an unsupported compression method are not
reported, and for a multi-release jarfile only the newest version of each entry the running JVM can
use is reported, unless `ArchiveReader#enableMultiReleaseVersions()` is called. The reader owns the
file handles, memory mappings and temporary files behind everything it opened, so it must be closed,
and it must stay open for as long as its entries are being read.

### Smaller additions

* `ScanResult#isClassInfoEnabled()`, `#isFieldInfoEnabled()`, `#isMethodInfoEnabled()`,
  `#isAnnotationInfoEnabled()`, `#isInterClassDependenciesEnabled()`, `#isExternalClassesEnabled()`,
  `#isFieldVisibilityIgnored()` and `#isMethodVisibilityIgnored()` — so you can ask a `ScanResult`
  what the scan was configured to collect, rather than having to pass that alongside it.
* `ClassMemberInfo#getClassDependencies()` (inherited by `FieldInfo` and `MethodInfo`) — the classes
  referred to by a single field or method.
* `ClassInfoList#getAssignableTo(Class<?>)` and `#getAssignableTo(String)`, so you no longer have to
  look the `ClassInfo` up first and handle the case where it was not found.
* `ScanResult#getAllAnnotationsOnClass(Class)` and `#getDirectAnnotationsOnClass(Class)`, matching the
  `Class<?>` / `String` overload pair the rest of the query API offers.
* `MethodParameterInfo#isVarArgs()` and `#getIndex()`.
* `PackageInfo` and `ModuleInfo` now have the full twelve-method annotation surface, including
  `getAllAnnotationInfoRepeatable(...)` and `getDirectAnnotationInfoRepeatable(...)`.

## Appendix A: internal package moves

ClassGraph's internal classes used to live under a top-level `nonapi` package. Each module's internals
now sit under that module's own package, in a package named `internal`, and are exported only to the
ClassGraph modules above them:

| Was | Is now |
| --- | --- |
| `nonapi.io.github.classgraph.utils` | `io.github.classgraph.base.internal.utils` |
| `nonapi.io.github.classgraph.reflection` | `io.github.classgraph.base.internal.reflection` |
| `nonapi.io.github.classgraph.concurrency` | `io.github.classgraph.base.internal.concurrency` |
| `nonapi.io.github.classgraph.recycler` | `io.github.classgraph.base.internal.recycler` |
| `nonapi.io.github.classgraph.fastzipfilereader` | `io.github.classgraph.vfs.internal.zip` |
| `nonapi.io.github.classgraph.fileslice` | `io.github.classgraph.vfs.internal.slice` |
| `nonapi.io.github.classgraph.fileslice.reader` | `io.github.classgraph.vfs.internal.slice.reader` |
| `nonapi.io.github.classgraph.vfsspec` | `io.github.classgraph.vfs.internal.spec` |
| `nonapi.io.github.classgraph.classpath` | `io.github.classgraph.classpath.internal` |
| `nonapi.io.github.classgraph.classloaderhandler` | `io.github.classgraph.classpath.internal.classloaderhandler` |
| `nonapi.io.github.classgraph.classpathspec` | `io.github.classgraph.classpath.internal.spec` |
| `nonapi.io.github.classgraph.scanspec` | `io.github.classgraph.internal.scanspec` |
| `nonapi.io.github.classgraph.types` | `io.github.classgraph.internal.types` |
| `nonapi.io.github.classgraph.json` | *(deleted — see [JSON serialization](#json-serialization))* |

Nothing in the public API refers to these packages, so this only affects code that reached into
ClassGraph's internals, and OSGi or JPMS configuration that names them. If you were depending on an
internal class, say so in an [issue](https://github.com/classgraph/classgraph/issues) — it usually
means something is missing from the public API.

Note also that `Classpath` is spelled with a lowercase `p` throughout the new classpath API —
`Classpath`, `ClasspathEntry`, `ClasspathFinder` — matching `ClassGraph#getClasspath()`,
`#overrideClasspath()` and the other long-standing method names.

## Appendix B: the ClassGraph 4.x documentation

The wiki documents the 5.x API. To read the 4.x documentation:

```bash
git clone https://github.com/classgraph/classgraph.wiki.git
cd classgraph.wiki
git checkout v4
```

The 4.x source remains on the [`v4` branch](https://github.com/classgraph/classgraph/tree/v4) of the
main repository. The last 4.x release is
[4.8.190](https://github.com/classgraph/classgraph/releases/tag/classgraph-4.8.190), and its Javadoc,
along with that of every earlier version, remains on
[javadoc.io](https://javadoc.io/doc/io.github.classgraph/classgraph/4.8.190).

The `v4` branch stays open for backwards-compatibility fixes, so 4.x code that cannot be ported yet
is not stranded.

## Appendix C: bugs fixed in 5.x

Every bug listed here was found while porting ClassGraph to 5.x, and every one of them is a
pre-existing bug in 4.x rather than something 5.x introduced. They are all fixed on the
[`v4` branch](https://github.com/classgraph/classgraph/tree/v4) as well, so none of them is a reason
on its own to port — but if you have written a workaround for one of them, this is where to find out
that you can now delete it, and if your code depends on the old behavior of one of them, this is
where to find out that it will change.

* The same jar or directory was listed twice as a classpath element if it was reachable both as a
  module and as a classpath entry — if it is on both the module path and the classpath, or is
  spliced into a module with `--patch-module` while also being on the classpath (which is what Maven
  Surefire and IDEs do), or is reached through a symlink in one of the two.
  `ScanResult#getClasspathURIs()`, `getClasspathURLs()`, `getClasspathFiles()` and `getClasspath()`
  are all documented to return the *unique* classpath elements, and the duplicate element was also
  opened and scanned a second time. The module now takes precedence, since that is where the JVM
  loads the classes from, and the duplicate classpath element is dropped. Duplicate *resources* were
  already removed in this case, so this does not change which classes or resources a scan returns.

* `ModuleInfo#getLocation()` is documented to return null for a module whose location is unknown,
  and `ModuleReference#location()` can return an empty `Optional`, but the method threw rather than
  returning null in exactly that case: with no location of its own it fell back to asking its
  classpath element for a URI, and a module classpath element with no location throws. It now
  returns null, as documented.

* The month of an MS-DOS zip entry timestamp was read from three bits rather than four, so a zip
  entry that carries only an MS-DOS timestamp (i.e. no extended timestamp extra field) reported the
  wrong last modified time if it was modified in August or later: September to December were read as
  January to April, and August was read as December of the previous year. This affects
  `Resource#getLastModifiedMillis()`.

* The two zip extra fields that carry a Unix last modified time — the extended timestamp extra field
  (tag 0x5455), which most zip tools write, and the deprecated Info-ZIP Unix extra field (tag
  0x5855) — were read as 8-byte times, but both formats store 4-byte signed Unix times, in seconds.
  The size checks that guarded the reads could therefore never be satisfied by a conforming central
  directory entry, so neither field was ever read, and the last modified time always fell back to
  the entry's MS-DOS timestamp. An MS-DOS timestamp records local time with no timezone and has a
  resolution of two seconds, so `Resource#getLastModifiedMillis()` was wrong by the timezone offset
  of whoever built the jar, and by up to a second on top of that, for every entry of every jar that
  carries an extended timestamp.

* A jarfile too large to buffer in RAM is spilled to a temporary file, and the loop that copied it
  stopped as soon as a read returned zero rather than at the end of the stream. A stream that
  returns zero from a read of a non-empty buffer is not conforming, but the JDK's own
  `InputStream#transferTo` tolerates one, and the consequence here was a silently truncated jar
  rather than an error.

* `ClassInfo#getTypeDescriptor()` synthesizes a type descriptor for a class that has no generic type
  signature, standing in for the classfile's own `super_class` and `interfaces[]` entries so that
  type annotations on the `extends` and `implements` clauses have somewhere to attach. It was
  building that descriptor from the class' *transitive* interfaces, so the descriptor claimed the
  class directly implemented every interface reachable from it, including the superinterfaces of its
  own interfaces and the interfaces of its superclasses. It now uses the directly implemented
  interfaces, in classfile order. This affects `ClassInfo#getTypeDescriptor()` and
  `ClassInfo#getTypeSignatureOrTypeDescriptor()` for non-generic classes.

* Rejecting a single system module switched off system module scanning entirely, so
  `enableSystemJarsAndModules().rejectModules("jdk.compiler")` scanned no system modules at all, not
  even `java.base`. System modules were only scanned if the module accept and reject criteria were
  both empty, or if a module was specifically accepted; a reject on its own matched neither case.
  System modules now follow the same accept/reject rule as every other module once system module
  scanning is enabled: with no accept criteria, all but the rejected modules are scanned.

* `overrideClassLoaders()` did not scan what the classloader it was given loads from, when that
  classloader was one of the two JDK system classloaders: the platform classloader caused the
  `java.class.path` classpath to be scanned, which it cannot load from, and the application
  classloader did not cause the non-system modules to be scanned, which it does load from. See the
  behavior change above; only the part that applies to `addClassLoader()` is new in 5.x.

* `ScanResult#close()`, `ClassGraph#removeTemporaryFilesAfterScan()` and the scan spec all
  documented that temporary files are removed by a `ScanResult` finalizer if `close()` is not
  called. There is no finalizer, and there has not been one for a long time: temporary files are
  registered with `File#deleteOnExit()` when they are created, so they survive until the JVM exits.
  The documentation now says so. Nothing about when the files are actually deleted has changed —
  only the description of it, which mattered because it told readers that an uncollected
  `ScanResult` would eventually be cleaned up by the garbage collector, and it will not be.

* `ClassInfo#getClasspathElementURI()` and `ClassInfo#getClasspathElementURL()` threw a bare
  `NullPointerException`, with no message, when called on a `ClassInfo` for a class that was
  referenced by a scanned class but was never itself scanned (`java.lang.Object`, for example, when
  only your own packages are accepted). The two sibling accessors, `getClasspathElementFile()` and
  `getModuleReference()`, already threw `IllegalStateException` with an explanatory message in that
  situation. All four now do. This is still the behavior on the 4.x branch, where the exception type
  is part of the released API.

* `AnnotationInfo#isInherited()` and `AnnotationInfo#getDefaultParameterValues()` threw a bare
  `NullPointerException`, with no message, for an annotation whose own class was not scanned. Both
  read their answer from the annotation class' `ClassInfo`, and asserted that it was non-null. A
  declaration annotation always has at least a placeholder `ClassInfo`, because the annotation is
  recorded in the class graph, but a type annotation does not, so any type annotation declared
  outside the accepted packages hit this — including JSpecify's `@Nullable`, which made the two
  methods unusable on most real scans. `isInherited()` now returns false, since an unscanned
  annotation class is not known to be meta-annotated with `@Inherited`, and
  `getDefaultParameterValues()` now returns the empty list, as its documentation already said it
  would when there are no default values.

* The GraphViz class graph wrote an `ANNOTATIONS` heading into a class box whenever the class
  carried any annotation at all, but meta-annotations (`java.lang.annotation.*`) are deliberately
  left out of the listing under that heading, so every annotation class in the graph got a heading
  with nothing under it. The heading is now written only if at least one annotation will be listed.

* A type variable that a class' own type signature refers to — in the bound of another of its type
  parameters (`class C<T extends Number, U extends T>`), or in a type argument of its superclass or
  one of its superinterfaces (`class C<T> extends ArrayList<T>`) — was parsed without recording
  which class declares it, on the grounds that a class' signature cannot refer to its own type
  variables. It can, in exactly those two places. `TypeVariableSignature#resolve()` therefore could
  not find the declaration, and returned an unbounded type parameter with only the variable's name,
  and `TypeVariableSignature#toStringWithTypeBound()` printed the name with no bound. Both now
  resolve against the declaring class.

* `TypeSignature#equalsIgnoringTypeParams(TypeSignature)` gave the wrong answer for a type variable
  compared with a class reference, in three ways. A type variable with no bound of its own is
  written into the classfile with `java.lang.Object` as its bound, which was compared against the
  class reference like any other bound, so an unbounded type variable could not be reconciled with
  any class — although the comparison the other way round, against a `java.lang.Object` class
  reference, always succeeded. A type variable bounded by another type variable (`U extends T`)
  compared itself against its own bound instead of against the class reference, which was false
  unless the two variables were spelled the same. And the bound was compared with `equals()` rather
  than `equalsIgnoringTypeParams()`, so a bound of `List<String>` was not reconcilable with
  `List<Integer>`, even though the method's whole purpose is to ignore type arguments.

* `ClassGraph#filterClasspathElementsByURL(Predicate<URL>)` never saw a classpath element with a
  `file:` or `jar:file:` URL, which is almost every classpath element there is: the filter only ran
  for elements whose URL had some other scheme. Classpath element paths are resolved before they are
  filtered, and resolving a path strips the `file:` or `jar:file:` prefix off it, so by the time the
  filter was applied there was no URL left to pass to it, and the element was accepted
  unconditionally. Every classpath element is now offered to the filter: one whose URL was stripped
  is passed the `file:` or `jar:file:` URL rebuilt from its resolved path.

* `ClassGraph#scanAsync(ExecutorService, int, Consumer<ScanResult>, Consumer<Throwable>)` did not
  call the failure handler if the scan failed before it started — which is when a user-supplied
  classpath element filter runs, so a filter that threw was enough to trigger it. Only
  `InterruptedException`, `CancellationException` and `ExecutionException` were caught; anything
  else was thrown on the `ExecutorService`'s thread, where nothing was waiting for it, and the
  caller waited forever for a callback that never came. The failure handler is now called for
  anything thrown during the scan.

* The root path, `/`, was not recognized as an absolute path, because the check for a leading
  separator required a separator plus at least one more character. A classpath entry of `/` was
  therefore resolved against the current directory rather than being taken as it was written, and
  when there was no base path to resolve against, it came out as the empty string, which names no
  directory at all. The root path now resolves to itself. The same check gave a bare Windows drive
  designation (`C:`, or `/C:` as spelled in a URL) the same treatment; that is now absolute too,
  matching `C:\`, which already was.

* A `file:` URL with an empty authority — `file:///C:/a/b`, which is the spelling that
  `Path#toUri()` produces — resolved to `///C:/a/b` on Windows, which names neither a drive nor a
  network share, so the classpath element was unusable. The two slashes of the empty authority were
  read as the start of a UNC path. They are now dropped, and `file:///C:/a/b` resolves to `C:/a/b`.
  A real UNC path, whether spelled `file://server/share` with the server as the authority or
  `file:////server/share` with an empty one, still resolves to `//server/share`.

* A `file:` URL naming the local machine by its `localhost` authority — `file://localhost/tmp/a`,
  which RFC 8089 says means the same as `file:///tmp/a` — resolved to `/localhost/tmp/a` on Linux
  and macOS, naming a directory that does not exist, so the classpath element was silently dropped.
  The authority is now dropped, and the URL resolves to `/tmp/a`. On Windows it still resolves to
  the UNC path `//localhost/tmp/a`, which is what `Path#of(URI)` produces there.

* Every `!` in a resource or classpath element URL was treated as a nested jar separator: a `/` was
  inserted after it and the URL was given a `jar:` prefix. A jar inside a directory whose name
  contains a `!` therefore got a URL naming a different, nonexistent path — a resource in
  `/tmp/with!bang/x.jar` came back as `jar:file:///tmp/with!/bang/x.jar!/pkg/X.class`, and opening
  it threw `NoSuchFileException`. A `!` is now only treated as a separator when the path before it
  names an existing file, which is the same rule the scanner uses.

* A URL scheme containing a digit, such as `s3:` or `vfs2:`, was not recognized as a scheme, because
  the pattern that matches custom schemes allowed only letters, `+`, `-` and `.`. RFC 3986 allows
  digits after the first character. Such a URL silently lost one of the slashes after its scheme
  (`s3://bucket/key` became `s3:/bucket/key`), and the part after the scheme was treated as a
  relative path.

* Whitespace after a classpath separator hid the URL scheme of the element that followed it. A
  classpath entry is trimmed before it is used, so `/a/x.jar: http://domain/y.jar` is meant to name
  the same two entries as `/a/x.jar:http://domain/y.jar`, but the scheme was only recognized when it
  started immediately after the separator. The space made `http:` look like an ordinary colon, so
  the second entry was split in two, giving the two nonexistent classpath elements `http` and
  `//domain/y.jar`. Whitespace between a separator and a URL scheme is now skipped. This affects
  `java.class.path`, the `Class-Path:` manifest entry, and the `--module-path` and `--patch-module`
  commandline arguments, all of which are split the same way.

* `enableURLScheme()` matched the scheme of a classpath element case-sensitively against the schemes
  that had been enabled, even though URL schemes are case-insensitive and are stored lowercased. An
  element written `S3://bucket/x.jar` was therefore rejected with "Scanning of URL scheme "S3" has
  not been enabled", although `enableURLScheme("s3")` had been called. Through `ClassGraph` this was
  masked, because a classpath element goes through `java.net.URL`, which lowercases the scheme; it
  is directly reachable through `ArchiveReader#open(String)` in `classgraph-vfs`, which takes the
  path as given.

* `overrideClasspath()` given a single `Path` split it into its name elements, and treated each one
  as a separate classpath entry. A `Path` is an `Iterable` of its own name elements, so a lone
  `Path` argument binds to the `Iterable<?>` overload rather than to the `Object...` overload:
  `overrideClasspath(Path.of("/opt/lib/app.jar"))` looked for classpath entries named `opt`, `lib`
  and `app.jar`, each relative to the current directory, found none of them, and scanned nothing. A
  `Path` is now added as one classpath entry.

* Every classloader was placed in the classpath ahead of the classloaders it delegates to, whatever
  its real delegation order, so the classpath was reported in the reverse of the order that a
  parent-first classloader resolves classes in. Each of the classloader handlers already stated its
  container's delegation order, by placing itself either before or after it delegates to its parent
  — the Tomcat handler even reads Tomcat's own `delegate` flag and branches on it — but none of that
  had any effect, because a classloader was added to the order before its handler ran, and adding it
  a second time is a no-op. A classloader is now placed where its handler places it. For a plain
  `URLClassLoader` with a parent, for instance, the parent's classpath elements now come first,
  which is where the JVM resolves classes from. This affects the order of
  `ScanResult#getClasspath()` and friends, and which copy of a class defined in more than one
  classpath element is reported, in any setup where classloaders are nested. It does not change the
  order for the JDK's own classloaders in a normal application, since the classloaders that the
  application classloader delegates to contribute only system jars and modules, which are not
  scanned unless `enableSystemJarsAndModules()` is called.

* On Windows, the same jarfile reached through two different paths was opened twice, and reported
  under two different paths. ClassGraph canonicalizes every path it is given, so that a file has one
  identity no matter how it is reached, but it was doing so with two different APIs:
  `Path#toRealPath()` where a classpath element is normalized and where a resource's file identity
  is computed, and `File#getCanonicalFile()` where a jarfile is opened. The two agree on Linux and
  macOS, but on Windows `File#getCanonicalFile()` resolves neither directory symlinks and junctions
  nor 8.3 short names (e.g. `C:\Users\RUNNER~1` for `C:\Users\runneradmin`), so a path that one call
  site had already resolved was left unresolved by the other. This was reachable through a nested
  jar entry (`outer.jar!/inner.jar`), whose outer jar is a string rather than a `Path` and so never
  passes through the scanner's normalization at all. All three call sites now share one routine,
  which resolves the path fully; for a path that does not yet exist, it resolves the closest
  ancestor directory that does exist and appends the rest of the path to it, so a missing file gets
  the same path it would have had if it had been created.

* A classpath entry that reached a directory through a symlink followed by `".."` was scanned as the
  wrong directory, or was not scanned at all, on Linux and macOS. A `".."` in a classpath entry was
  resolved textually, by deleting the segment before it. That is what the Windows path APIs do, but
  not what the Linux and macOS filesystems do: there, after a symlinked directory, `".."` names the
  parent of the directory the symlink points at, not the parent of the symlink. Given `link ->
  real/other`, the classpath entry `link/../classes` names `real/classes` to the JVM's own
  classloader on Linux and macOS, but ClassGraph resolved it to `classes` beside the symlink, and
  scanned that directory if it happened to exist, or nothing at all if it did not. A `".."` in a
  classpath entry that names a file on disk is now left for the platform to resolve, so ClassGraph
  reaches the same directory as the classloader it is running beside, on each platform. (The two
  behaviours were confirmed by running `java -cp "link/../classes"` on all three.) Everything after
  a nested jar separator (`outer.jar!/...`) is still collapsed textually, since an archive has no
  symlinks and no filesystem to ask, and collapsing there is what stops an entry name from escaping
  the archive it is in. The `".."` clamping applied to a `Class-Path:` manifest entry is also
  unchanged.

* On Windows, a resource in a directory on a UNC network share could not be opened through the URL
  that `Resource#getURL()` returned. The URL for a directory classpath element came from
  `Path#toUri()`, which renders the UNC path `\\server\share\x` as `file://server/share/x`, putting
  the server in the URI authority; `java.net.URL` reads that back as the local path `\share\x`, so
  opening it either failed or, if a path of that name happened to exist locally, silently read the
  wrong file. The URL is now spelled `file:////server/share/x`, with an empty authority and the
  server in the path, which reads back as the UNC path it came from. Both spellings are permitted by
  RFC 8089 appendix E.3.2, but only the second round-trips. A jar on a UNC share was not affected,
  and no path that is not a UNC path changes. Separately, the URL normalization that jar classpath
  elements go through collapsed every run of leading slashes after `file:` down to one, so a UNC jar
  path handed to it in the four-slash spelling came back naming a local path instead of the share;
  it now drops the two slashes that introduce the URI authority and leaves the rest of the path
  alone.

* A jarfile below a directory whose name contains a `'!'` was never matched by `acceptJars()` or
  `rejectJars()`, so with any accept criterion in place it was silently skipped — even
  `acceptJars("*.jar")` matched nothing. Those criteria match the leafname of the jar, and the
  leafname ended at the first `'!'` in the path, which is only a nested jar separator if the path
  before it names a file. Where the classpath entry was in URL form (as it is for a classpath
  element found through a classloader), the search for the separator also ran before the `file:`
  prefix was stripped, and so took the rule used for remote URLs, where the filesystem cannot be
  consulted and the first `'!'` is assumed to be the separator. Both now find the separator the same
  way as the rest of the library: by testing whether the path before a `'!'` names a file on disk.

* Reading a deflated zip entry whose data has been truncated never reached the end of the entry. The
  "nowrap" inflater option needs one dummy byte at the end of the input, and that dummy byte was
  supplied afresh every time the inflater asked for more input after the entry's data had run out,
  rather than only once. Each dummy byte decodes as more deflate symbols, so the entry produced an
  endless supply of garbage bytes: `Resource#load()` ran until it died with `OutOfMemoryError:
  Required array size too large`, and reading the stream returned by `Resource#open()` never
  terminated at all. Such an entry now throws `EOFException` at the point where its data ends.

* The stream returned by `Resource#open()` for a deflated zip entry threw `IllegalArgumentException`
  from both `mark(int)` and `reset()`. `InputStream` requires `mark` to be a no-op when
  `markSupported()` is false, and requires `reset()` to throw `IOException`, which is what a caller
  written against `InputStream` will be catching. They now behave that way.

* A short read from a `FileChannel` was treated as a truncated file. `FileChannel#read` is not
  required to transfer the whole of the requested range in a single call, and a read from a network
  filesystem can be short, but every read of a fixed-size field took the first return at its word
  and threw `IOException: Premature EOF`. A read is now repeated until the requested number of bytes
  has been read or the end of the file is reached.

* A short read from an `InputStream` was treated the same way when a classfile was read from a
  module or from a directory, throwing `IOException: Buffer underflow` even though the whole of the
  classfile was available. `InputStream#read(byte[], int, int)` is not required to transfer the
  whole of the requested range in a single call, and both of the streams a classfile is read through
  are channel-backed and really can transfer less. A read is now repeated until the requested number
  of bytes has been read or the stream is exhausted.

* A few numbers in the verbose log were formatted in the JVM's default locale, although the log is
  meant to read the same way whatever that locale is — which is why its timestamps and elapsed times
  already used a fixed locale. The one that showed up in the output was the total scan time, printed
  with the locale's decimal separator and digits: under `ar-EG` it read `Total time: ٠٫١١٣ sec`. The
  others were the strings the log sorts its entries by, which are never printed but are compared as
  text, so formatting them in a locale-specific digit set risked an ordering that depended on where
  the code was run. All of them now use the same fixed locale as the timestamps.

* A backslash in a `.dot` file was escaped as `&lsol;`, which is not an entity GraphViz knows — and
  neither is `&bsol;`, the other name for it. GraphViz stops with `Error: undefined entity`, exits
  with an error status, and falls back to treating the whole label of the offending class as plain
  text, so that class is drawn as a box full of raw HTML markup instead of as a table. A backslash
  reaches the graph through the string values of annotation parameters and through field and method
  type signatures. It is now escaped as `&#x5C;`, the numeric character reference, which GraphViz
  does understand.

* `rejectClasspathElementsContainingResourcePath()` rejected only the matching resource, not the
  classpath element that contained it. The method is documented to stop the whole classpath element
  from being scanned, and originally did, but the element-level skip was lost in 4.8.150 (November
  2022) while fixing an unrelated problem — an I/O error while reading one directory entry used the
  same flag to abort the scan of the entire classpath element, and in removing that, the flag
  stopped being set for a rejected resource path as well. What replaced it tested the classpath
  element's own absolute path against the reject criteria, which can never match, because those
  criteria are matched against relative resource paths. So from then on, a rejected element was
  scanned in full apart from the one resource that matched, and it stayed in
  `ScanResult#getClasspathURIs()` and friends. Rejecting a resource path now excludes the whole
  classpath element again, as documented: scanning of that element stops at the rejected resource,
  and the element is left out of the scan result and out of the reported classpath. The accept side
  (`acceptClasspathElementsContainingResourcePath()`) was unaffected, and is unchanged.

* `enableMultiReleaseVersions()` permanently switched off runtime-invisible (`CLASS` retention)
  annotations. The method turns off the parts of a scan that do not make sense when every version of
  a multi-release class is scanned, annotation info among them, and it did that partly by setting
  the internal flag that suppresses runtime-invisible annotations. That flag is only read when
  annotation info is enabled, so it had no effect on the scan the method was configuring, but it
  survived a later `enableAnnotationInfo()` or `enableAllInfo()` on the same `ClassGraph` instance:
  a scan configured as `enableMultiReleaseVersions().enableAllInfo()` silently returned no
  `CLASS`-retention annotations. The flag is no longer set.

* `MethodInfoList#getSingleMethod(String)` named the wrong class in the exception it throws when the
  list holds more than one method with the requested name. It built the message from the first
  element of the list, which need not be one of the methods that the name matched, so for a
  subclass' method list the message reported the subclass although the overloads were declared by
  the superclass. It now names the class that declares the overloads. The method also threw
  `NullPointerException` rather than `IllegalArgumentException` if that first element had no
  `ClassInfo`.

* The modules of the JDK's own runtime image were added as classpath elements, one `jrt:/<module>`
  element per module, whenever the classpath was recovered from a classloader that ClassGraph does
  not recognize and whose parent is null. When such a classloader reports nothing about its own
  classpath, it is asked for the resources that sit in the root of a classpath element, and the
  resource path is stripped from the URLs it returns. Resources that the classloader serves only
  because it delegates to its parent are skipped, but the bootstrap classloader is reached by
  delegating to a *null* parent, and its resources were not enumerated at all — so the bootstrap
  classloader's copy of `module-info.class`, which it serves once per module of the runtime image,
  was never recognized as coming from the parent. Those elements are now filtered out, as they
  always were for a classloader with a non-null parent. On 5.x this is visible through
  `ClasspathFinder`, which is public API of `classgraph-classpath`.

* A scan run on an `ExecutorService` that had no free thread hung forever. The scan is submitted to
  the `ExecutorService`, and the work queue it then starts submits one worker per parallel task to
  the same `ExecutorService` and does a share of the work on its own thread, so that the work still
  gets done if no worker can be started — but the barrier at the end of the work queue waited for
  the result of every worker it had submitted, including the ones the `ExecutorService` had never
  had a free thread to start, and those cannot start until the thread waiting for them returns. So
  `scan(Executors.newSingleThreadExecutor(), 4)`, and any other call whose `ExecutorService` was
  smaller than its parallelism, or was shared with enough other work to leave no thread free, never
  returned. The barrier now waits only for workers that really started, and a worker that has not
  started by then is stopped from running the work loop if it starts later. (All the work is done by
  the time the barrier is reached, whether or not every worker ran.)

* `ScanResult#getClasspathContentsLastModifiedMillis()` returned the timestamps recorded during the
  scan, so its result never changed however the files changed, although it is documented to check
  the current timestamps "so this should increase between calls if something changes in accepted
  paths" — which is the only thing the method is useful for, and is what its companion
  `isClasspathContentsModifiedSinceScan()` has always done. It now reads the current timestamp of
  each file that the scan recorded. Timestamps in the future are still ignored, and a file that has
  been deleted since the scan no longer contributes a timestamp.

* A jar reached through a `jar:` URL — a jar nested inside another jar, which cannot be read
  straight from the filesystem — was fetched through a `JarURLConnection`, which registers the
  *outer* jar in the JVM-wide jar file cache. Nothing ever closes what that cache holds, so the
  outer jar stayed open for the life of the JVM, leaking a file handle per scan; and on Windows, an
  open file cannot be deleted or overwritten by anybody, so scanning a nested jar locked the jar
  that contained it. The connection now bypasses the cache, and closes the outer jar as soon as the
  nested jar has been read.

* `ScanResult#getPackageInfo()` and `ScanResult#getModuleInfo()` returned the packages and modules
  in the iteration order of the hashmap they are stored in, so the order was arbitrary and could
  differ from one run of the same scan to the next. Every other list the API returns is sorted by
  name, including `ModuleInfo#getPackageInfo()` and `PackageInfo#getChildren()`, which return the
  same kind of list. Both are now sorted by name too.

* A zipfile larger than 4 GB was misread. A central directory record has 32 bits for an entry's
  uncompressed size, its compressed size and the offset of its local file header; when one of those
  values does not fit, the record holds `0xffffffff` and the real value goes into the entry's Zip64
  extended information extra field instead. Only the values that overflowed are present there, in a
  fixed order, so which eight bytes hold which value depends on which of the three fields overflowed
  — but ClassGraph read all three from fixed offsets, and only from an extra field of at least 20
  bytes, with the offset read only from one of at least 28 bytes. The commonest case, a zipfile over
  4 GB whose entries are each smaller than 4 GB, carries only the local file header offset and so is
  8 bytes long: that field was ignored altogether, the offset was left as `0xffffffff`, and the
  entry was read from whatever happened to be at that position in the file. Where all three values
  were present, the two sizes were read correctly but the offset still was not. Each value is now
  read only if the field it belongs to overflowed, in the order the format defines.

* A zipfile whose comment is longer than 65514 bytes could not be opened, failing with `Jarfile
  central directory signature not found`. The End Of Central Directory record is found by scanning
  backwards from the end of the file, and the scan covered only the last 65536 bytes. The comment
  follows that record and can be 65535 bytes long, and the record itself is 22 bytes, so it can
  start as far back as 65557 bytes from the end. The scan now covers the whole of that range.

* An extra field that extends past the end of an entry's extra field area stops the extra fields
  being read, since an extra field's size is what says where the next one starts. The verbose log
  reported this as `Skipping zip entry with invalid extra field size`, which says the entry was
  skipped; it was not, and never had been — the entry is still read, using the values in its central
  directory record. Only the message was wrong, and it now says what actually happened.

* An entry whose compressed size runs past the end of the zipfile was read anyway when the size was
  large enough to overflow a 64-bit addition. The check that an entry's data lies within the file
  compared the end of the entry against the end of the file by addition, and a Zip64 compressed size
  near `Long.MAX_VALUE` wraps that sum negative, which makes an out-of-range entry look contained:
  reading the entry returned its real content followed by whatever bytes happened to follow it in
  the file. Where the sum did not overflow, the entry was rejected, but with an
  `IllegalArgumentException` escaping from methods whose contract is to throw `IOException`. The
  check is now made by subtraction, which cannot overflow, and an entry that does not fit in the
  zipfile is reported as an unexpected EOF.

* An Info-ZIP Unicode path extra field (tag 0x7075) with an empty data area made the whole zipfile
  unreadable. The field gives an entry's name in UTF-8, and its data area begins with a version
  byte; that byte was read whether or not the field had one, so for an empty field it came from
  whatever followed: the next extra field, the next central directory record, or, when the field was
  the last thing in the central directory, from outside it altogether. A byte that is not part of
  the field almost never reads as version 1, and the resulting `Unknown Unicode entry name format`
  error ends the reading of the zipfile rather than skipping the one entry. The field is now read
  only if it has a data area to read.

* A central directory record declaring an extra field area that extends past the end of the central
  directory also made the whole zipfile unreadable, for the same reason: reading the extra fields
  ran off the end of the central directory. A record whose *filename* extends past the end has
  always been handled by keeping the entries read so far and dropping the rest, since the length of
  such a record — and so the position of the record after it — is unknown; the extra field area is
  now bounds-checked in the same way, and handled the same way. (The comment length is deliberately
  not checked, because the comment is never read: an entry whose comment is the only part of it that
  does not fit is still perfectly readable.)

* A `Class-Path:` manifest entry inside a jarfile fetched over `http://` or `https://`, or over any
  custom URL scheme with an authority, resolved to a URL that could not be fetched, so the classpath
  element it declared was silently lost. The entry names a path relative to the directory the jar
  was fetched from, and the two were joined and then sanitized; sanitizing collapses empty path
  segments, and the empty segment between a scheme and its authority is one, so `http://host/dir`
  plus `x.jar` gave `http:/host/dir/x.jar`. The base path's scheme prefix is now split off before
  the join and added back afterwards. The authority goes with the prefix rather than with the path,
  so that a `..` segment resolves within the path and cannot climb up into the authority and point
  the URL at a different server.

Two further bugs found during the port were only reachable through the JSON serialization API, which
5.x removes (`AnnotationParameterValue#toString()` threw `NullPointerException` for a null parameter
value, and `ScanResult#fromJSON(String)` did not register the root object under its JSON id, so a
reference back to the root was not restored). Both are fixed on the 4.x branch.
