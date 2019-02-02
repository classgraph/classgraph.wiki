See also the [ClassGraph API overview](https://github.com/classgraph/classgraph/wiki/ClassGraph-API).

### Contents

* [`ModuleInfo`](#moduleinfo)
* [`ModuleInfoList`](#moduleinfolist)

## `ModuleInfo`

Holds information about a module encountered during scanning. Obtained by calling `ScanResult#getModuleInfo(moduleName)` or `ScanResult#getModuleInfo()`.

* **Properties:** (N.B. call `.enableClassInfo()` before `.scan()` to enable `ModuleInfo`, and call `.ignoreClassVisibility()` if you want to get modules for non-public classes.)
  * **`.getName()`** returns the name of the module as a `String`.
  * **`.getLocation()`** returns the location of the module as a `URI`.
  * **`.getModuleRef()`** returns the [`ModuleRef`](https://github.com/classgraph/classgraph/wiki/API:-ModuleRef) for the module.
* **Classes:**
  * **`.getClassInfo()`** returns a [`ClassInfoList`](https://github.com/classgraph/classgraph/wiki/API:-ClassInfo#classinfolist) of [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/API:-ClassInfo#classinfo) objects for all classes found in this module.
  * **`.getClassInfo(String className)`** returns the [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/API:-ClassInfo#classinfo) object for the named class in this module, or null if the class was not found in this module.
/wiki/API:-PackageInfo#packageinfo) object for the named package in this module, or null if the package was not found in this module.
* **Annotations:** (module annotations are annotations on the `module-info.java` module descriptor)
  * **`.getAnnotationInfo()`** returns the annotations on this module as an [`AnnotationInfoList`](https://github.com/classgraph/classgraph/wiki/API:-AnnotationInfo#annotationinfolist).
  * **`.hasAnnotation(String annotationName)`** returns `true` if the module has the named annotation.
  * **`.getAnnotationInfo(String annotationName)`** returns the [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/API:-AnnotationInfo#annotationinfo) object for the named module annotation, or null if none.
* **Packages:**
  * **`.getPackageInfo()`** returns a [`PackageInfoList`](https://github.com/classgraph/classgraph/wiki/API:-PackageInfo#packageinfolist) of [`PackageInfo`](https://github.com/classgraph/classgraph/wiki/API:-PackageInfo#packageinfo) objects for all packages found in this module.
  * **`.getPackageInfo(String packageName)`** returns the [`PackageInfo`](https://github.com/classgraph/classgraph/wiki/API:-PackageInfo#packageinfo) object for the package of the given name in this module.

## `ModuleInfoList`

Extends `ArrayList<ModuleInfo>` with the following convenience methods:

* **`.asMap()`** returns the `ModuleInfoList` as a `Map<String, ModuleInfo>` mapping the module name to the corresponding [`ModuleInfo`](https://github.com/classgraph/classgraph/wiki/API:-ModuleInfo#moduleinfo) object.
* **`.getNames()`** returns a list of the names of the modules in this list as a `List<String>`.
* **`.getAsStrings()`** returns a list of the result of calling `.toString()` on each [`ModuleInfo`](https://github.com/classgraph/classgraph/wiki/API:-ModuleInfo#moduleinfo) object in this list, producing a `List<string>` of `String` representations of each module, including the module name and the module location URI.
* **`.containsName(String moduleName)`** returns `true` if a module of the given name is contained in this list.
* **`.get(String moduleName)`** returns the [`ModuleInfo`](https://github.com/classgraph/classgraph/wiki/API:-ModuleInfo#moduleinfo) object in this list with the requested name, if present, otherwise returns null.
* **`.filter(ModuleInfoFilter filter)`** returns a `ModuleInfoList` that is a subset of the original list, obtained by applying the given filter predicate to each [`ModuleInfo`](https://github.com/classgraph/classgraph/wiki/API:-ModuleInfo#moduleinfo) object in the list.
  * **`ModuleInfoFilter`** is a `FunctionalInterface` with the single abstract method `boolean accept(ModuleInfo moduleInfo)`.
