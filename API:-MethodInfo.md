See also the [ClassGraph API overview](https://github.com/classgraph/classgraph/wiki/ClassGraph-API).

### Contents

* [`MethodInfo`](#methodinfo)
  * [`MethodParameterInfo`](#methodparameterinfo)
* [`MethodInfoList`](#methodinfolist)

## `MethodInfo`

Holds information about one method of a class. Obtained by calling `ClassInfo#getMethodInfo()` and similar methods.

* **Properties:** (N.B. call `.enableMethodInfo()` before `.scan()` to enable method scanning, and call `.ignoreMethodVisibility()` if you want to scan non-public methods.)
  * **`.getName()`** returns the name of the method as a `String`. Constructors are named `"<init>"`, and class static initializer blocks are named `"<clinit>"`.
  * **`.getClassInfo()`** returns the [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/API:-ClassInfo#classinfo) object for the declaring class (i.e. the class that declares the method).
  * **`.getModifiers()`** returns the method modifier bits as an `int`.
  * **`.getModifiersStr()`** returns the method modifiers as a `String` (e.g. `"public static"`).
  * **`.isConstructor()`** returns `true` if the method is a constructor.
  * **`.isPublic()`** returns `true` if the method is public.
  * **`.isStatic()`** returns `true` if the method is static.
  * **`.isFinal()`** returns `true` if the method is final.
  * **`.isSynchronized()`** returns `true` if the method is synchronized.
  * **`.isSynthetic()`** returns `true` if the method is synthetic.
  * **`.isBridge()`** returns `true` if the method is a bridge method.
  * **`.isVarArgs()`** returns `true` if the method is a varargs method.
  * **`.isNative()`** returns `true` if the method is a native method.
  * **`.hasBody()`** returns `true` if the method has a body (or implementation).
  * **`.isDefault()`** returns `true` if the method is a default method on an interface.  
* **Parameters:**
  * **`.getParameterInfo()`** returns an array of [`MethodParameterInfo`](https://github.com/classgraph/classgraph/wiki/API:-MethodInfo#methodparameterinfo) objects, one per method parameter, or an empty array, if the method has no parameters.
* **Type:**
  * **`.getTypeSignature()`** returns the type signature of the method (including any generic type parameters) as a [`MethodTypeSignature`](https://github.com/classgraph/classgraph/wiki/API:-TypeSignature#methodtypesignature), if available, otherwise returns null.
    > 🛑 Currently ClassGraph makes no attempt to resolve type variables in the result types or parameter types of methods. If you need concrete types for a specific type context, you will need to do the type substitution yourself.
  * **`.getTypeSignatureStr()`** returns the type signature of the method (including any generic type parameters) as a raw internal Java type signature string, or null if there is no generic type signature.
  * **`.getTypeDescriptor()`** returns the type descriptor of the method (without generic type parameters) as a [`MethodTypeSignature`](https://github.com/classgraph/classgraph/wiki/API:-TypeSignature#methodtypesignature).
  * **`.getTypeDescriptorStr()`** returns the type descriptor of the method (without any generic type parameters) as a raw internal Java type descriptor string.
  * **`.getTypeSignatureOrTypeDescriptor()`** returns the type signature of the method, if available, otherwise returns the type descriptor.
  * **`.getTypeSignatureOrTypeDescriptor().getResultType()`** returns the result type for the method, as a [`TypeSignature`](https://github.com/classgraph/classgraph/wiki/API:-TypeSignature#typesignature), assuming `.getTypeSignatureOrTypeDescriptor()` does not return `null`.
  * **`.getParameterInfo()[parameterIndex].getTypeSignatureOrTypeDescriptor()`** returns the type of the parameter at index `parameterIndex`, assuming there is at least one parameter.
  * **`.getTypeSignatureOrTypeDescriptorStr()`** returns the raw internal type signature string of the method, if available, otherwise returns the raw internal type descriptor string of the method.
* **Annotations:**
  * **`.getAnnotationInfo()`** returns the annotations on this method as an [`AnnotationInfoList`](https://github.com/classgraph/classgraph/wiki/API:-AnnotationInfo#annotationinfolist).
  * **`.hasAnnotation(String annotationName)`** returns `true` if the method has the named annotation.
  * **`.getAnnotationInfo(String annotationName)`** returns the [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/API:-AnnotationInfo#annotationinfo) object for the named non-`@Repeatable` method annotation, or null if none.
  * **`.getAnnotationInfoRepeatable(String annotationName)`** returns the [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/API:-AnnotationInfo#annotationinfo) object for the named `@Repeatable` method annotation, as an [`AnnotationInfoList`](https://github.com/classgraph/classgraph/wiki/API:-AnnotationInfo#annotationinfolist), or the empty list if none.
  * **`.hasParameterAnnotation(String annotationName)`** returns `true` if the method has a parameter with the named annotation.
* **Classloading / reflection:**
  * **`.loadClassAndGetMethod()`** loads the defining class, then gets the `java.lang.reflection.Method` object for this method.

## `MethodParameterInfo`

Holds information about one parameter of a method. Obtained by calling `MethodInfo#getParameterInfo()`.

* **Properties:**
  * **`.getName()`** returns the method parameter name as a `String`.
    > 💡 Method parameter names are only available if you invoked `javac` with the `-parameters` switch (only available in JDK 8 and above). In Eclipse this setting is *Project Properties > Java Compiler > Store information about method parameters (usable via reflection)*.
  * **`.getModifiers()`** returns the method parameter modifier bits as an `int`.
  * **`.getModifiersStr()`** returns the method parameter modifiers as a `String`, e.g. `"final"`.
  * **`.isFinal()`** returns `true` if the method parameter is final.
  * **`.isSynthetic()`** returns `true` if the method parameter is synthetic.
  * **`.isMandated()`** returns `true` if the method parameter is mandated.
* **Type:**
  * **`.getTypeSignature()`** returns the type signature of the method parameter as a [`TypeSignature`](https://github.com/classgraph/classgraph/wiki/API:-TypeSignature#typesignature), if available, otherwise returns null.
    > 🛑 Currently ClassGraph makes no attempt to resolve type variables in the parameter types of methods. If you need concrete types for a specific type context, you will need to do the type substitution yourself.
  * **`.getTypeDescriptor()`** returns the type descriptor of the method parameter as a [`TypeSignature`](https://github.com/classgraph/classgraph/wiki/API:-TypeSignature#typesignature).
  * **`.getTypeSignatureOrTypeDescriptor()`** returns the type signature of the method parameter, if available, otherwise returns the type descriptor.
* **Annotations:**
  * **`.getAnnotationInfo()`** returns an [`AnnotationInfoList`](https://github.com/classgraph/classgraph/wiki/API:-AnnotationInfo#annotationinfolist) of `AnnotationInfo` objects for annotations on the method parameter, or the empty list if none.
  * **`.hasAnnotation(String annotationName)`** returns `true` if the method parameter has the named annotation.
  * **`.getAnnotationInfo(String annotationName)`** returns the [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/API:-AnnotationInfo#annotationinfo) object for the named non-`@Repeatable` method parameter annotation, or null if none.
  * **`.getAnnotationInfoRepeatable(String annotationName)`** returns the [`AnnotationInfo`](https://github.com/classgraph/classgraph/wiki/API:-AnnotationInfo#annotationinfo) object for the named `@Repeatable` method parameter annotation, as an [`AnnotationInfoList`](https://github.com/classgraph/classgraph/wiki/API:-AnnotationInfo#annotationinfolist), or the empty list if none.

## `MethodInfoList`

Extends `ArrayList<MethodInfo>` with the following convenience methods:

* **`.asMap()`** returns the `MethodInfoList` as a `Map<String, MethodInfoList>` mapping the method name to a `MethodInfoList` of methods with that name. (There may be multiple methods in the list with a given name, due to overloading.)
* **`.getNames()`** returns a list of the names of the methods in this list, as a `List<String>`.
* **`.getAsStrings()`** returns a list of the result of calling `.toString()` on each [`MethodInfo`](https://github.com/classgraph/classgraph/wiki/API:-MethodInfo#methodinfo) object in this list, producing a `List<string>` of `String` representations of each method, including annotations, modifiers, generic type params, method name, method parameters, etc.
* **`.containsName(String methodName)`** returns `true` if one or more methods of the given name is contained in this list.
* **`.get(String methodName)`** returns a new `MethodInfoList` consisting of the [`MethodInfo`](https://github.com/classgraph/classgraph/wiki/API:-MethodInfo#methodinfo) objects in this list with the requested name, or the empty list if none. (There may be multiple methods in the list with a given name, due to overloading.)
* **`.getSingleMethod(String methodName)`** returns the single [`MethodInfo`](https://github.com/classgraph/classgraph/wiki/API:-MethodInfo#methodinfo) object in this list with the requested name, if there is exactly one method with the requested name. Returns null if there are no methods with the requested name. Throws `IllegalArgumentException` if there are two or more methods with the requested name.
* **`.filter(MethodInfoFilter filter)`** returns a `MethodInfoList` that is a subset of the original list, obtained by applying the given filter predicate to each [`MethodInfo`](https://github.com/classgraph/classgraph/wiki/API:-MethodInfo#methodinfo) object in the list.
  * **`MethodInfoFilter`** is a `FunctionalInterface` with the single abstract method `boolean accept(MethodInfo methodInfo)`.
