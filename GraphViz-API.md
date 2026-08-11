The `classgraph-viz` library renders a scan result as a [GraphViz](https://graphviz.org/) `.dot` file, which GraphViz can then lay out and turn into an image.

```xml
<dependency>
    <groupId>io.github.classgraph</groupId>
    <artifactId>classgraph-viz</artifactId>
    <version>LATEST</version>
</dependency>
```

`classgraph-viz` depends on `classgraph`, so this one dependency is all you need -- it brings the scanner with it.

## Contents

* [Generating a graph](#generating-a-graph)
* [The two kinds of graph](#the-two-kinds-of-graph)
* [GraphVizDotFile](#graphvizdotfile)
* [GraphVizDotFileOptions](#graphvizdotfileoptions)
* [What has to be enabled before scanning](#what-has-to-be-enabled-before-scanning)

## Generating a graph

```java
import io.github.classgraph.*;
import io.github.classgraph.viz.*;
import java.nio.file.Path;

try (ScanResult scanResult = new ClassGraph()
        .acceptPackages("com.xyz")
        .enableAllInfo()
        .scan()) {
    GraphVizDotFile.write(scanResult, scanResult.getAllClasses(), Path.of("classgraph.dot"));
}
```

Then run GraphViz over the file:

```
dot -Tsvg classgraph.dot > classgraph.svg
```

Use `GraphVizDotFile.generate(...)` instead of `write(...)` if you want the `.dot` file contents as a `String` rather than written to a file. The file is written in UTF-8.

> [See example graph output here](https://raw.githubusercontent.com/classgraph/classgraph/main/classgraph-viz/src/test/java/com/xyz/classgraph-fig.png)

> [See the graph legend here](https://raw.githubusercontent.com/classgraph/classgraph/main/classgraph-viz/src/test/java/com/xyz/classgraph-fig-legend.png)

## The two kinds of graph

**`generate` / `write`** draw the classes themselves: each class is a box listing its fields, methods and annotations, and the boxes are connected to superclasses, superinterfaces, and the types of fields, method parameters and return values. Class boxes are colored by kind: standard classes yellow, interfaces blue, annotations purple.

This graph cannot show a dependency that only exists inside a method body -- a class referenced by a local variable or an intermediate value. For those, use the second kind of graph.

**`generateFromInterClassDependencies` / `writeFromInterClassDependencies`** draw only the class names, connected by "depends upon" edges. This needs `ClassGraph#enableInterClassDependencies()` before scanning, and covers every kind of reference, including references inside method bodies. There is only one arrow type: it says that one class depends upon another in some way, without saying how. The exact relationship cannot be recovered without parsing the full bytecode of every method, which ClassGraph does not attempt -- these dependencies are found from the types of fields and methods, and from the class names in each class' constant pool.

## GraphVizDotFile

Every method is static, and takes the `ScanResult` the classes came from, and the `ClassInfoList` to plot (e.g. `scanResult.getAllClasses()`, or any list you have filtered down yourself).

| Method | Returns |
| --- | --- |
| `String generate(ScanResult, ClassInfoList)` | The `.dot` file contents, with default options. |
| `String generate(ScanResult, ClassInfoList, GraphVizDotFileOptions)` | The `.dot` file contents. |
| `Path write(ScanResult, ClassInfoList, Path)` | Writes the `.dot` file in UTF-8, and returns the path. Throws `IOException`. |
| `Path write(ScanResult, ClassInfoList, Path, GraphVizDotFileOptions)` | The same, with options. |
| `String generateFromInterClassDependencies(ScanResult, ClassInfoList)` | The inter-class dependency graph, with default options. |
| `String generateFromInterClassDependencies(ScanResult, ClassInfoList, GraphVizDotFileOptions)` | The inter-class dependency graph. |
| `Path writeFromInterClassDependencies(ScanResult, ClassInfoList, Path)` | Writes the inter-class dependency graph. Throws `IOException`. |
| `Path writeFromInterClassDependencies(ScanResult, ClassInfoList, Path, GraphVizDotFileOptions)` | The same, with options. |

`generate` and `write` throw `IllegalStateException` if `ClassGraph#enableClassInfo()` was not called before scanning, and the `...FromInterClassDependencies` methods throw it if `ClassGraph#enableInterClassDependencies()` was not called -- in either case there would be nothing to graph.

## GraphVizDotFileOptions

A freshly constructed `GraphVizDotFileOptions` holds the defaults. Each method switches one option away from its default and returns `this`, so options can be chained:

```java
GraphVizDotFile.generate(scanResult, scanResult.getAllClasses(),
        new GraphVizDotFileOptions().layoutSize(12, 8).hideFields().hideMethods());
```

| Method | Effect | Default |
| --- | --- | --- |
| `layoutSize(float sizeX, float sizeY)` | The image output size in inches, for when GraphViz renders the file. | 10.5 by 8 inches |
| `hideFields()` | Do not show fields within class boxes. | fields shown |
| `hideFieldTypeDependencyEdges()` | Do not draw edges from a class to the types of its fields. | edges shown |
| `hideMethods()` | Do not show methods within class boxes. | methods shown |
| `hideMethodTypeDependencyEdges()` | Do not draw edges from a class to its methods' return and parameter types. | edges shown |
| `hideAnnotations()` | Do not show annotations within class boxes. Covers annotations on the class, and on its fields, its methods and their parameters. | annotations shown |
| `hideAnnotationDependencyEdges()` | Do not draw edges from a class to the annotations on it. | edges shown |
| `useFullyQualifiedNames()` | Show class names in field and method type signatures fully qualified. | package name stripped |
| `includeExternalClasses()` | Show external (non-accepted) classes in the inter-class dependency graph. Only has an effect if `ClassGraph#enableExternalClasses()` was called before scanning. | follows the scan's own setting |
| `excludeExternalClasses()` | Do not show external classes in the inter-class dependency graph, even if `ClassGraph#enableExternalClasses()` was called. | follows the scan's own setting |

The inter-class dependency graph reads only `layoutSize`, `includeExternalClasses` and `excludeExternalClasses` -- the options that show or hide the contents of a class box have no effect on it, since it does not draw class contents.

## What has to be enabled before scanning

A class box only shows what the scan actually collected, so enable the information you want to see before scanning:

| To show | Call before scanning |
| --- | --- |
| Classes at all (required) | `enableClassInfo()` or `enableAllInfo()` (the package and class `accept`/`reject` methods enable it implicitly) |
| Non-public classes | `ignoreClassVisibility()` |
| Fields | `enableFieldInfo()` |
| Non-public fields | `ignoreFieldVisibility()` |
| Methods | `enableMethodInfo()` |
| Non-public methods | `ignoreMethodVisibility()` |
| Annotations | `enableAnnotationInfo()` |
| Non-public annotations | `ignoreFieldVisibility()` (there is no separate visibility modifier for annotations) |
| The inter-class dependency graph | `enableInterClassDependencies()` |
| External (non-accepted) classes | `enableExternalClasses()` |

`enableAllInfo()` covers everything in that table except the last two rows: it enables class, field, method and annotation info, and ignores class, field and method visibility. Add `enableInterClassDependencies()` and `enableExternalClasses()` yourself if you want them.

> Method parameter *names* only appear in the graph if the code being scanned was compiled with `javac -parameters`. In Eclipse this setting is *Project Properties > Java Compiler > Store information about method parameters (usable via reflection)*.
