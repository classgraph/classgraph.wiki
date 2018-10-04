### Contents

* [`AnnotationInfo`](#annotationinfo)
* [`MethodInfoList`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API:-MethodInfo#methodinfolist)
* [`AnnotationParameterValue`](#annotationparametervalue)
* [`AnnotationEnumValue`](#annotationenumvalue)
* [`AnnotationClassRef`](#annotationclassref)
* [`AnnotationInfoList`](#annotationinfolist)

## `AnnotationInfo`

Holds information about one concrete annotation instance, for an annotation on a class, field, method, or method parameter.  Obtained by calling `ClassInfo#getAnnotationInfo()`, `FieldInfo#getAnnotationInfo()`, `MethodInfo#getAnnotationInfo()`, and `MethodParameterInfo#getAnnotationInfo()`.

This is the information about a *concrete* annotation in the sense that it contains information not just about the annotating class, but also the specific annotation parameters, which may or may not override default annotation parameter values associated with the annotation class.

* **Properties:** (N.B. call `.enableAnnotationInfo()` before `.scan()` to enable annotation scanning, and call `.ignoreAnnotationVisibility()` if you want to scan non-public annotations.)
  * **`.getName()`** returns the name of the annotation as a `String`.
  * **`.getClassInfo()`** returns the [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API:-ClassInfo#classinfo) object for the annotation class.
  * **`.isInherited()`** returns `true` if the annotation is meta-annotated with `@Inherited`, which means the annotation is inherited by the subclasses of annotated classes.
* **Parameters:**
  * **`.getParameterValues()`** returns the parameter values of this annotation (including possibly-overridden default parameter values) as a `List` of [`AnnotationParameterValue`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API:-AnnotationInfo#annotationparametervalue) objects.
  * **`.getDefaultParameterValues()`** returns the default parameter values of associated with the annotation class returned by `.getClassInfo()`, as a `List` of [`AnnotationParameterValue`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API:-AnnotationInfo#annotationparametervalue) objects.

## `AnnotationParameterValue`

Holds an annotation parameter name and value.

* **`.getName()`** returns the name of the annotation parameter as a `String`.
* **`.getValue()`** returns the annotation parameter value as an `Object`. May be one of the following types:
  * `String` for string constants
  * `Integer`, `Long`, `Short`, `Boolean`, `Character`, `Float`, `Double` or `Byte` for primitive-typed constants
  * [`AnnotationEnumValue`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API:-AnnotationInfo#annotationenumvalue) for enum constants
  * [`AnnotationClassRef`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API:-AnnotationInfo#annotationclassref) for `Class<?>` references within annotations
  * [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API:-AnnotationInfo#annotationinfo) for nested annotations
  * An array, with element type matching one of the types in this list, for array annotation parameter types.

## `AnnotationEnumValue`

Represents an enum constant in an annotation parameter value.

* **`.getClassName()`** returns the name of the enum class as a `String`.
* **`.getValueName()`** returns the name of the enum constant value as a `String`.
* **`.getName()`** returns the fully-qualified name of the enum const value (i.e. `getClassName() + "." + getConstValueName()`) as a `String`.
* **`.loadClassAndReturnConstValue()`** loads the enum class, if it has not yet been loaded, instantiates the enum constants, and returns the enum constant value represented by this [`AnnotationEnumValue`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API:-AnnotationInfo#annotationenumvalue).
  > 🛑 Make sure that you are not trying to load classes after the [`ScanResult`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API:-ScanResult#scanresult) goes out of scope or `ScanResult#close()` is called. The [`ScanResult`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API:-ScanResult#scanresult) must still exist for classloading to succeed.
  * **`.loadClassAndReturnConstValue(boolean ignoreExceptions)`** loads the enum class and returns the enum constant value, as above, but also allows you to ignore classloading exceptions (if there is an exception, it returns null instead).

## `AnnotationClassRef`

Represents a `Class<?>` reference in an annotation parameter value.

* **`.getName()`** returns the name of the referenced class as a `String`.
* **`.getClassInfo()`** returns the [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API:-ClassInfo#classinfo) object for the referenced class, if the referenced class was encountered during scanning (causing a [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API:-ClassInfo#classinfo) object to be created for it), otherwise returns null if the referenced class is an "external class" that was not encountered during scanning. Even if `.getClassInfo()` returns null, `.loadClass()` may still be able to load the class by name.
* **`.loadClass()`** loads the referenced class, if it has not yet been loaded, and returns a `Class<?>` reference for the loaded class.
  > 🛑 Make sure that you are not trying to load classes after the [`ScanResult`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API:-ScanResult#scanresult) goes out of scope or `ScanResult#close()` is called. The [`ScanResult`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API:-ScanResult#scanresult) must still exist for classloading to succeed.
  * **`.loadClass(boolean ignoreExceptions)`** loads the referenced class, as above, but also allows you to ignore classloading exceptions (if there is an exception, it returns null instead).

## `AnnotationInfoList`

Extends `ArrayList<AnnotationInfo>` with the following convenience methods:

* **`.asMap()`** returns the `AnnotationInfoList` as a `Map<String, AnnotationInfo>` mapping the annotation name to the corresponding [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API:-AnnotationInfo#annotationinfo) object.
* **`.getNames()`** returns a list of the names of the annotations in this list, as a `List<String>`.
* **`.getAsStrings()`** returns a list of the result of calling `.toString()` on each [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API:-AnnotationInfo#annotationinfo) object in this list, producing a `List<string>` of `String` representations of each annotation, including annotation parameters, etc.
* **`.containsName(String annotationName)`** returns `true` if the annotation of the given name is contained in this list.
* **`.get(String annotationName)`** returns the [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API:-AnnotationInfo#annotationinfo) object in this list with the requested name, if present, otherwise returns null.
* **`.filter(AnnotationInfoFilter filter)`** returns an `AnnotationInfoList` that is a subset of the original list, obtained by applying the given filter predicate to each [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/ClassGraph-API:-AnnotationInfo#annotationinfo) object in the list.
  * **`AnnotationInfoFilter`** is a `FunctionalInterface` with the single abstract method `boolean accept(AnnotationInfo annotationInfo)`.
