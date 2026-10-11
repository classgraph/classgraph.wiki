See also the [ClassGraph API overview](https://github.com/classgraph/classgraph/wiki/ClassGraph-API).

### Contents

* [`PackageInfo`](#packageinfo)
* [`PackageInfoList`](#packageinfolist)

## `PackageInfo`

Holds information about a package encountered during scanning. Obtained by calling `ScanResult#getPackageInfo(packageName)` or `ScanResult#getPackageInfo()`.

* **Properties:** (Needs `.enableClassInfo()` before `.scan()`. Call `.ignoreClassVisibility()` as well to get the packages of non-public classes.)
  * **`.getName()`** returns the name of the package as a `String` (`""` for the root package).
* **Classes:**
  * **`.getClassInfo()`** returns a [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfolist) of [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfo) objects for all classes found in this package. Rejected classes are not listed, and neither are external classes unless `ClassGraph#enableExternalClasses()` was called before the scan.
  * **`.getClassInfoRecursive()`** returns a [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfolist) of [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfo) objects for all classes found in this package or its subpackages.
  * **`.getClassInfo(String className)`** returns the [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfo) object for the named class in this package, or null if the class was not found in this package.
* **Annotations:** (package annotations are the annotations on the `package-info.java` package descriptor)
  * **`.getAllAnnotationInfo()`** / **`.getDirectAnnotationInfo()`** returns the annotations on this package as an [`AnnotationInfoList`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationinfolist). The `All` form also includes meta-annotations -- the annotations on the package's own annotations, transitively.
  * **`.hasAnnotation(String annotationName | Class<? extends Annotation> annotationClass)`** returns `true` if the package has the given annotation.
  * **`.getAllAnnotationInfo(String annotationName | Class<? extends Annotation> annotationClass)`** / **`.getDirectAnnotationInfo(...)`** returns the [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationinfo) object for the given non-`@Repeatable` package annotation, or null if none.
  * **`.getAllAnnotationInfoRepeatable(String annotationName | Class<? extends Annotation> annotationClass)`** / **`.getDirectAnnotationInfoRepeatable(...)`** returns the [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationinfo) objects for the given `@Repeatable` package annotation, as an [`AnnotationInfoList`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationinfolist), or the empty list if none.
* **Related packages:**
  * **`.getParent()`** returns the [`PackageInfo`](#packageinfo) object for the parent package, or null if this is the root package (`""`) or if the parent package was not accepted for scanning (for example, after `.acceptPackages("com.xyz.widgets")`, the parent of `com.xyz.widgets` is null).
  * **`.getChildren()`** returns a [`PackageInfoList`](#packageinfolist) of [`PackageInfo`](#packageinfo) objects for child packages (packages nested within this package), or the empty list if none.

## `PackageInfoList`

An [unmodifiable](https://github.com/classgraph/classgraph/wiki/ClassGraph-API#what-all-the-info-lists-have-in-common) `List<PackageInfo>`, whether returned by ClassGraph or constructed from a completed collection, with the following convenience methods:

* **`.asMap()`** returns the `PackageInfoList` as a `Map<String, PackageInfo>` mapping the package name to the corresponding [`PackageInfo`](#packageinfo) object, sorted by package name.
* **`.getNames()`** returns a list of the names of the packages in this list as a `List<String>`.
* **`.containsName(String packageName)`** returns `true` if a package of the given name is contained in this list.
* **`.get(String packageName)`** returns the [`PackageInfo`](#packageinfo) object in this list with the requested name, if present, otherwise returns null.
* **`.filter(Predicate<PackageInfo> filter)`** returns a `PackageInfoList` that is a subset of the original list, obtained by applying the given predicate to each [`PackageInfo`](#packageinfo) object in the list.
