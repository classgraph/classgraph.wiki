See also the [ClassGraph API overview](https://github.com/classgraph/classgraph/wiki/ClassGraph-API).

### Contents

* [`AnnotationInfo`](#annotationinfo)
  * [`AnnotationParameterValue`](#annotationparametervalue)
  * [`AnnotationParameterValueList`](#annotationparametervaluelist)
  * [`AnnotationEnumValue`](#annotationenumvalue)
  * [`AnnotationClassRef`](#annotationclassref)
* [`AnnotationInfoList`](#annotationinfolist)

## `AnnotationInfo`

Holds information about one concrete annotation instance, for an annotation on a class, field, method, method parameter, package or module. Obtained by calling `.getAllAnnotationInfo()` or `.getDirectAnnotationInfo()` on a [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfo), [`FieldInfo`](https://github.com/classgraph/classgraph/wiki/FieldInfo-API#fieldinfo), [`MethodInfo`](https://github.com/classgraph/classgraph/wiki/MethodInfo-API#methodinfo), [`MethodParameterInfo`](https://github.com/classgraph/classgraph/wiki/MethodInfo-API#methodparameterinfo), [`PackageInfo`](https://github.com/classgraph/classgraph/wiki/PackageInfo-API#packageinfo) or [`ModuleInfo`](https://github.com/classgraph/classgraph/wiki/ModuleInfo-API#moduleinfo) object.

An `AnnotationInfo` describes one use of an annotation: it holds the annotation class, and also the parameter values given at that use site, which may override the default values declared by the annotation class.

* **Properties:** (Needs `.enableAnnotationInfo()` before `.scan()`. Call `.ignoreClassVisibility()` as well to scan non-public annotation classes.)
  * **`.getName()`** returns the name of the annotation as a `String`.
  * **`.getClassInfo()`** returns the [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfo) object for the annotation class, or null if the annotation class was not encountered during scanning.
  * **`.isInherited()`** returns `true` if the annotation is meta-annotated with `@Inherited`, which means the annotation is inherited by the subclasses of annotated classes. If the annotation class was not scanned, this is not known, and `false` is returned.
  * **`.toStringWithSimpleNames()`** returns a simpler rendering of the annotation than `AnnotationInfo#toString()`, by using only the [simple name](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Class.html#getSimpleName()) of any referenced classes.
  * If the default values of annotation classes form a cycle (an element of `@A` whose default value is `@B`, and an element of `@B` whose default value is `@A`), which javac never writes, `AnnotationInfo#toString()` and `.toStringWithSimpleNames()` write an annotation that is reached again inside its own parameter values without those values, as `@A(...)`.
* **Parameters:** (the parameter values returned by all three of the following methods are sorted by parameter name, which is also the order they are listed in by `AnnotationInfo#toString()`)
  * **`.getParameterValues()`** returns the parameter values of this annotation, including any parameter values that were not given explicitly at the annotation use site but that have a default value declared by the annotation type, as an [`AnnotationParameterValueList`](#annotationparametervaluelist) of [`AnnotationParameterValue`](#annotationparametervalue) objects. This is usually the method you want. If the annotation class was scanned, values are returned only for the elements the annotation class declares; a value given for an element it does not declare, because the element was removed after the annotated class was compiled, is left out, as the JDK does.
  * **`.getDeclaredParameterValues()`** returns only the parameter values that were given explicitly at the annotation use site, without filling in any defaults.
  * **`.getDefaultParameterValues()`** returns only the default parameter values declared by the annotation class returned by `.getClassInfo()`. Default parameter values are declared by the annotation class, so if the annotation class was not scanned, the empty list is returned.

## `AnnotationParameterValue`

Holds an annotation parameter name and value.

* **`.getName()`** returns the name of the annotation parameter as a `String`.
* **`.getValue()`** returns the annotation parameter value as an `Object`. May be one of the following types:
  * `String` for string constants, or `String[]` for arrays of strings
  * A boxed type -- `Integer`, `Long`, `Short`, `Boolean`, `Character`, `Float`, `Double` or `Byte` -- for primitive-typed constants
  * A one-dimensional primitive array (`int[]`, `long[]`, `short[]`, `char[]`, `byte[]`, `boolean[]`, `float[]` or `double[]`) for arrays of primitives
  * A one-dimensional `Object[]` array for other array types, where the array element type may be any of the types in this list
  * [`AnnotationEnumValue`](#annotationenumvalue) for enum constants
  * [`AnnotationClassRef`](#annotationclassref) for `Class<?>` references within annotations
  * [`AnnotationInfo`](#annotationinfo) for nested annotations

  An array is copied each time it is returned, so changing it does not change the parameter value. If the annotation class was not scanned, an empty array is returned as `Object[]`, since its element type cannot be known. An array is also returned as `Object[]` if the annotation class does not declare a one-dimensional array type for this parameter, or if the array's elements cannot be stored in an array of the declared element type, even by a widening conversion such as `int` to `long`. This happens when the annotation class was changed after the annotated class was compiled. (The JDK reports such a value as an `AnnotationTypeMismatchException` when it is read.) An array is also returned as `Object[]` if the annotation class holds a malformed type descriptor for this parameter, which javac never writes.

## `AnnotationParameterValueList`

An [unmodifiable](https://github.com/classgraph/classgraph/wiki/ClassGraph-API#what-all-the-info-lists-have-in-common) `List<AnnotationParameterValue>`, whether returned by ClassGraph or constructed from a completed collection, with the following convenience methods:

* **`.asMap()`** returns the `AnnotationParameterValueList` as a `Map<String, AnnotationParameterValue>` mapping each annotation parameter name to the corresponding [`AnnotationParameterValue`](#annotationparametervalue) object, sorted by parameter name.
* **`.getNames()`** returns a list of the names of the annotation parameters in this list, as a `List<String>`.
* **`.getAsStrings()`** returns a list of the result of calling `.toString()` on each [`AnnotationParameterValue`](#annotationparametervalue) object in this list, producing a `List<String>` of `String` representations of each annotation parameter name and value.
  * **`.getAsStringsWithSimpleNames()`** works like `.getAsStrings()`, but uses only the [simple name](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Class.html#getSimpleName()) of any referenced classes, by calling `.toStringWithSimpleNames()` on each list element rather than `.toString()`.
* **`.containsName(String parameterName)`** returns `true` if the list contains an annotation parameter of the requested name.
* **`.get(String parameterName)`** returns the [`AnnotationParameterValue`](#annotationparametervalue) object in this list with the requested parameter name, or `null` if not found.
* **`.getValue(String parameterName)`** returns the value of the [`AnnotationParameterValue`](#annotationparametervalue) object in this list with the requested parameter name, by calling `AnnotationParameterValue#getValue()` on that object, or `null` if not found.

## `AnnotationEnumValue`

Represents an enum constant in an annotation parameter value. ClassGraph reads the enum class name and the constant name straight from the classfile, so the enum class is never loaded or initialized.

* **`.getClassName()`** returns the name of the enum class as a `String`.
* **`.getValueName()`** returns the name of the enum constant value as a `String`.
* **`.getName()`** returns the fully-qualified name of the enum constant value (i.e. `getClassName() + "." + getValueName()`) as a `String`.

> 💡 To get the [`FieldInfo`](https://github.com/classgraph/classgraph/wiki/FieldInfo-API#fieldinfo) objects for the constants of an enum class, without loading it, call [`ClassInfo#getEnumConstants()`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfo).

## `AnnotationClassRef`

Represents a `Class<?>` reference in an annotation parameter value. Only the name of the referenced class is read from the classfile -- the class itself is never loaded.

* **`.getName()`** returns the name of the referenced class as a `String`.
* **`.getClassInfo()`** returns the [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfo) object for the referenced class, if the referenced class was encountered during scanning (causing a [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfo) object to be created for it). Returns `null` if the referenced class was not encountered during scanning, e.g. if its classfile was not found. For an array class such as `String[].class`, returns an `ArrayClassInfo`, never `null`. For a primitive class such as `int.class`, always returns `null`.

Both `.getName()` and `.getClassInfo()` throw `IllegalArgumentException` if the classfile holds a malformed class descriptor, which javac never writes. `.toString()` then prints the raw descriptor followed by `.class`.

## `AnnotationInfoList`

An [unmodifiable](https://github.com/classgraph/classgraph/wiki/ClassGraph-API#what-all-the-info-lists-have-in-common) `List<AnnotationInfo>`, whether returned by ClassGraph or constructed from a completed collection, with the following convenience methods:

* **`.asMap()`** returns the `AnnotationInfoList` as a `Map<String, AnnotationInfo>` mapping each annotation name to the corresponding [`AnnotationInfo`](#annotationinfo) object, sorted by annotation name. If the list holds more than one annotation with the same name, such as a repeated annotation, the name maps to the one that `.get(String)` returns. Use `.getRepeatable(...)` to get all of them.
* **`.directOnly()`** returns the list of direct annotations, excluding meta-annotations. If this `AnnotationInfoList` consists of class annotations, i.e. if it was produced by calling `ClassInfo#getAllAnnotationInfo()`, then the returned list also excludes annotations inherited from a superclass or implemented interface that was annotated with `@java.lang.annotation.Inherited`. (Calling `.getDirectAnnotationInfo()` on the annotated element is shorthand for exactly this.)
* **`.getNames()`** returns a list of the names of the annotations in this list, as a `List<String>`.
* **`.getAsStrings()`** returns a list of the result of calling `.toString()` on each [`AnnotationInfo`](#annotationinfo) object in this list, producing a `List<String>` of `String` representations of each annotation, including annotation parameters, etc.
  * **`.getAsStringsWithSimpleNames()`** works like `.getAsStrings()`, but uses only the [simple name](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Class.html#getSimpleName()) of any referenced classes.
* **`.containsName(String annotationName)`** returns `true` if this list contains an annotation of the requested name.
* **`.get(String annotationName)`** returns the first [`AnnotationInfo`](#annotationinfo) object in this list with the requested name, if present, otherwise returns `null`. There will only be one annotation in the list with a given name, unless the annotation is a `@Repeatable` annotation. The repeats of a repeated annotation keep the order they were written in, so this returns the first one written in the source. The container annotation that holds the repeats in the classfile is also kept in the list, as a separate entry under its own name, as in `AnnotatedElement#getAnnotations()`.
* **`.getRepeatable(String annotationName | Class<? extends Annotation> annotationClass)`** returns all [`AnnotationInfo`](#annotationinfo) objects in this list with the requested annotation name or class, as an `AnnotationInfoList`, otherwise returns the empty list. The returned list will only contain zero or one elements unless the named annotation is `@Repeatable`.
* **`.filter(Predicate<AnnotationInfo> filter)`** returns an `AnnotationInfoList` that is a subset of the original list, obtained by applying the given predicate to each [`AnnotationInfo`](#annotationinfo) object in the list, e.g. `.filter(AnnotationInfo::isInherited)`.
