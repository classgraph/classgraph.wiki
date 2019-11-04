See also the [ClassGraph API overview](https://github.com/classgraph/classgraph/wiki/ClassGraph-API).

### Contents

* [`FieldInfo`](#fieldinfo)
* [`FieldInfoList`](#fieldinfolist)

## `FieldInfo`

Holds information about one field of a class. Obtained by calling `ClassInfo#getFieldInfo()` and similar methods.

* **Properties:** (N.B. call `.enableFieldInfo()` before `.scan()` to enable field scanning, and call `.ignoreFieldVisibility()` if you want to scan non-public fields.)
  * **`.getName()`** returns the name of the field as a `String`.
  * **`.getClassInfo()`** returns the [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/API:-ClassInfo#classinfo) object for the declaring class (i.e. the class that declares the field).
  * **`.getModifiers()`** returns the field modifier bits as an `int`.
  * **`.getModifiersStr()`** returns the field modifiers as a `String` (e.g. `"public static"`).
  * **`.isPublic()`** returns `true` if the field is public.
  * **`.isStatic()`** returns `true` if the field is static.
  * **`.isFinal()`** returns `true` if the field is final.
  * **`.isTransient()`** returns `true` if the field is transient.
* **Type:**
  * **`.getTypeSignature()`** returns the type signature of the field (including any generic type parameters) as a [`TypeSignature`](https://github.com/classgraph/classgraph/wiki/API:-TypeSignature#typesignature), if available, otherwise returns null.
    > 🛑 Currently ClassGraph makes no attempt to resolve type variables in the types of fields. If you need concrete types for a specific type context, you will need to do the type substitution yourself.
  * **`.getTypeSignatureStr()`** returns the type signature of the field (including any generic type parameters) as a raw internal Java type signature string.
  * **`.getTypeDescriptor()`** returns the type descriptor of the field (without generic type parameters) as a [`TypeSignature`](https://github.com/classgraph/classgraph/wiki/API:-TypeSignature#typesignature).
  * **`.getTypeDescriptorStr()`** returns the type descriptor of the field (without any generic type parameters) as a raw internal Java type descriptor string, or null if there is no generic type signature.
  * **`.getTypeSignatureOrTypeDescriptor()`** returns the type signature of the field, if available, otherwise returns the type descriptor.
  * **`.getTypeSignatureOrTypeDescriptorStr()`** returns the raw internal type signature string of the field, if available, otherwise returns the raw internal type descriptor string of the field.
* **Constant initializer value:**
  * **`.getConstantInitializerValue()`** if this is a `static final` field, and it is initialized with a constant literal value, and `ClassGraph#enableStaticFinalFieldConstantInitializerValues()` was called, this returns the constant initializer value.
    > 💡 Constant initializer values include string and primitive values, potentially resulting from basic math or string concatenation that can be evaluated by the compiler, but cannot be the result of object construction, other than for the case of `String`.

    > 💡 If a field is initialized to a constant primitive value, this method will return the constant wrapped in a boxed type (e.g. `Integer` for a primitive int-typed constant value).
* **Annotations:**
  * **`.getAnnotationInfo()`** returns the annotations on this field as an [`AnnotationInfoList`](https://github.com/classgraph/classgraph/wiki/API:-AnnotationInfo#annotationinfolist).
  * **`.hasAnnotation(String annotationName)`** returns `true` if the field has the named annotation.
  * **`.getAnnotationInfo(String annotationName)`** returns the [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/API:-AnnotationInfo#annotationinfo) object for the named non-`@Repeatable` field annotation, or null if none.
  * **`.getAnnotationInfoRepeatable(String annotationName)`** returns the [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/API:-AnnotationInfo#annotationinfo) object for the named `@Repeatable` field annotation, as an [`AnnotationInfoList`](https://github.com/classgraph/classgraph/wiki/API:-AnnotationInfo#annotationinfolist), or the empty list if none.
* **Classloading / reflection:**
  * **`.loadClassAndGetField()`** loads the defining class, then gets the `java.lang.reflection.Field` object for this field.

## `FieldInfoList`

Extends `ArrayList<FieldInfo>` with the following convenience methods:

* **`.asMap()`** returns the `FieldInfoList` as a `Map<String, FieldInfo>` mapping the field name to the corresponding [`FieldInfo`](https://github.com/classgraph/classgraph/wiki/API:-FieldInfo#fieldinfo) object.
* **`.getNames()`** returns a list of the names of the fields in this list as a `List<String>`.
* **`.getAsStrings()`** returns a list of the result of calling `.toString()` on each [`FieldInfo`](https://github.com/classgraph/classgraph/wiki/API:-FieldInfo#fieldinfo) object in this list, producing a `List<string>` of `String` representations of each field, including annotations, modifiers, generic type params, and field name.
* **`.containsName(String fieldName)`** returns `true` if a field of the given name is contained in this list.
* **`.get(String fieldName)`** returns the [`FieldInfo`](https://github.com/classgraph/classgraph/wiki/API:-FieldInfo#fieldinfo) object in this list with the requested name, if present, otherwise returns null.
* **`.filter(FieldInfoFilter filter)`** returns a `FieldInfoList` that is a subset of the original list, obtained by applying the given filter predicate to each [`FieldInfo`](https://github.com/classgraph/classgraph/wiki/API:-FieldInfo#fieldinfo) object in the list.
  * **`FieldInfoFilter`** is a `FunctionalInterface` with the single abstract method `boolean accept(FieldInfo fieldInfo)`.
