See also the [ClassGraph API overview](https://github.com/classgraph/classgraph/wiki/ClassGraph-API).

ClassGraph parses classfile-internal type signature and type descriptor strings (like `"Ljava/lang/String;"`) into type signature objects.

### Contents

* [Type signature class hierarchy](#type-signature-class-hierarchy)
* [Example usage](#example-usage)
* [Note on resolving type variables](#note-on-resolving-type-variables)
* [Type signature classes](#type-signature-classes)
  * [`ClassTypeSignature`](#classtypesignature)
  * [`MethodTypeSignature`](#methodtypesignature)
  * [`TypeSignature`](#typesignature)
    * [`BaseTypeSignature`](#basetypesignature)
    * [`ReferenceTypeSignature`](#referencetypesignature)
      * [`ArrayTypeSignature`](#arraytypesignature)
        * Special info class for array classes: [`ArrayClassInfo`](#arrayclassinfo)
      * [`ClassRefOrTypeVariableSignature`](#classrefortypevariablesignature)
        * [`ClassRefTypeSignature`](#classreftypesignature)
        * [`TypeVariableSignature`](#typevariablesignature)
* [Additional type-related classes](#additional-type-related-classes)
  * [`TypeArgument`](#typeargument)
  * [`TypeParameter`](#typeparameter)

## Type signature class hierarchy

The hierarchy of type signature classes reflects the structure of Java's internal type signature system.

<p align="center">
  <a href="https://github.com/classgraph/classgraph/wiki/TypeSignatureHierarchy.png"><img src="https://github.com/classgraph/classgraph/wiki/TypeSignatureHierarchy.png" width="640" height="353" alt="Type signature class hierarchy"/></a>
</p>

## Example usage

The following methods can be used to get a `TypeSignature` (`getTypeSignatureOrTypeDescriptor()` is preferable to calling either `getTypeSignature()` or `getTypeDescriptor()`, since it will use the type signature, including generic information, if available, otherwise it will fall back to using the type descriptor, without generic information):

* **Generic class type signature:** `ClassInfo#getTypeSignature()` -- returns a [`ClassTypeSignature`](#classtypesignature) for the type of the class, if the class is generic, otherwise returns `null`. (There is no method `ClassInfo#getTypeDescriptor()` -- classes don't have a type descriptor.)
* **Field type signature:** `FieldInfo#getTypeSignatureOrTypeDescriptor()` -- returns a [`TypeSignature`](#typesignature) for the type of the field.
* **Method type signature:**
  * **Method result type signature:** call `MethodInfo#getTypeSignatureOrTypeDescriptor()` to get a [`MethodTypeSignature`](#methodtypesignature) for the type of the method, then `MethodTypeSignature#getResultType()` to get the result type of the method as a [`TypeSignature`](#typesignature).
  * **Method parameter type signatures:** call `MethodInfo#getParameterInfo()` to get an array of [`MethodParameterInfo`](https://github.com/classgraph/classgraph/wiki/API:-MethodInfo#methodparameterinfo) objects for the method parameters, then for each method parameter, call `MethodParameterInfo#getTypeSignatureOrTypeDescriptor()` to get a [`TypeSignature`](#typesignature) for the method parameter.

For example, to check the result type of a method:

```java
try (ScanResult scanResult = new ClassGraph().enableAllInfo()
        .whitelistPackages(packageName).scan()) {
    ClassInfo classInfo = scanResult.getClassInfo(className);
    MethodInfoList methodInfoList = classInfo.getMethodInfo(methodName);
    MethodInfo methodInfo = methodInfoList.get(0);  // First method named {methodName}
    MethodTypeSignature methodTypeSignature = methodInfo
            .getTypeSignatureOrTypeDescriptor();
    TypeSignature resultTypeSignature = methodTypeSignature.getResultType();
    if (resultTypeSignature instanceof ArrayTypeSignature) {
        ArrayTypeSignature arrayTypeSignature =
                (ArrayTypeSignature) resultTypeSignature;
        System.out.println("Method " + methodInfo.getName() + " returns a "
                + arrayTypeSignature.getNumDimensions() + "-dimensional array of "
                + arrayTypeSignature.getElementTypeSignature());
    } else if (resultTypeSignature instanceof BaseTypeSignature) {
        BaseTypeSignature baseTypeSignature =
                (BaseTypeSignature) resultTypeSignature;
        System.out.println("Method " + methodInfo.getName() + " returns "
                + baseTypeSignature.getTypeStr());
    } else if (resultTypeSignature instanceof ClassRefTypeSignature) {
        ClassRefTypeSignature classRefTypeSignature =
                (ClassRefTypeSignature) resultTypeSignature;
        System.out.println("Method " + methodInfo.getName() + " returns "
                + classRefTypeSignature.getClassInfo().getName());
    } else if (resultTypeSignature instanceof TypeVariableSignature) {
        TypeVariableSignature typeVariableSignature =
                (TypeVariableSignature) resultTypeSignature;
        // Attempt to resolve type variable
        TypeParameter typeParameter = typeVariableSignature.resolve();
        System.out.println("Method " + methodInfo.getName()
                + " returns type variable " + typeVariableSignature.getName()
                + ", which resolves to " + typeParameter);
    }
}
```

## Note on resolving type variables

ClassGraph currently does not automatically resolve type variables into their concrete generic types, i.e. does not substitute type arguments into type parameters. This means you may unexpectedly get [`TypeVariableSignature`](#typevariablesignature) for the type signature of a field, method, method parameter, etc., where you were expecting a concrete actual type.

ClassGraph has the method `TypeVariableSignature#resolve()` for resolving type variables, by first resolving the type variable against the containing method, and then against the containing class. However, Java's type system has a lot of complex quirks, and it is complex to correctly resolve type variables in the general case. Currently this `resolve()` method is somewhat simplistic. Pull requests to improve type resolution are welcome.

You may also load the class using `ClassInfo#loadClass()`, then use a library like [gentyref](https://code.google.com/archive/p/gentyref/) / [GeAnTyRef](https://github.com/leangen/geantyref#creating-annotated-types-dynamically-using-typefactory) to find the concrete and generic type signature of the class.

## Type signature classes

### `ClassTypeSignature`

A type signature for a generic class, returned by `ClassInfo#getTypeSignature()`.

* **`.getTypeParameters`** returns the type parameters of the class as a `List` of [`TypeParameter`] objects.
* **`.getSuperclassSignature()`** returns a [`ClassRefTypeSignature`](#classreftypesignature) for the superclass of this class.
* **`.getSuperinterfaceSignatures()`** returns a `List` of [`ClassRefTypeSignature`](#classreftypesignature) objects for the interfaces implemented by this class.

### `MethodTypeSignature`

A type signature for a method, returned by `ClassInfo#getTypeSignatureOrTypeDescriptor()`.

* **`.getTypeParameters`** returns the type parameters of the class as a `List` of [`TypeParameter`](#typeparameter) objects.
* **`.getResultType()`** returns a [`TypeSignature`](#typesignature) for the result type of the method.
* **`.getThrowsSignatures()`** returns a `List` of [`ClassRefOrTypeVariableSignature`](#classrefortypevariablesignature) objects for any exceptions or errors that can be thrown by the method.
* To obtain method parameter type signatures, first call `MethodInfo#getParameterInfo()` to obtain an array of [`MethodParameterInfo`](https://github.com/classgraph/classgraph/wiki/API:-MethodInfo#methodparameterinfo) objects, one per method parameter, and then call `MethodParameterInfo#getTypeSignatureOrTypeDescriptor()`.

### `TypeSignature`

A type signature or type descriptor, representing the type of a field, the return type of a method, the type of a method parameter, etc. Subclasses are [`ReferenceTypeSignature`](#referencetypesignature) and [`BaseTypeSignature`](#basetypesignature).

### `BaseTypeSignature`

A type signature for a base type (a primitive type or `void`).

* **`.getType()`** returns `int.class`, `long.class`, `short.class`, `double.class`, `float.class`, `char.class`, `boolean.class`, `byte.class`, or `void.class`.
* **`.getTypeStr()`** retuns `"int"`, `"long"`, `"short"`, `"double"`, `"float"`, `"char"`, `"boolean"`, `"byte"` or `"void"`.

### `ReferenceTypeSignature`

A type signature for a reference type. Subclasses are [`ClassRefOrTypeVariableSignature`](#classrefortypevariablesignature) and [`ArrayTypeSignature`](#arraytypesignature).

### `ArrayTypeSignature`

A type signature for an array type.

* **`.getElementTypeSignature()`** returns the element type of the array.
* **`.getNumDimensions()`** returns the number of dimensions of the array.
* **`.loadClass()`** loads the array-type class (e.g. `Point[][].class`)
* **`.loadElementClass()`** loads the array element class and returns a `Class<?>` reference (e.g. returns `Point.class` for a type signature corresponding to `Point[][]`)
* **`.getArrayClassInfo()`** returns an [`ArrayClassInfo`](#arrayclassinfo) for the array class.

### `ArrayClassInfo`

`ArrayClassInfo` is a subclass of [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/API:-ClassInfo#classinfo) that is used to hold metadata about an array class, in other words, `ArrayClassInfo` is assignable to `ClassInfo` for convenience.

An `ArrayClassInfo` reference is obtained by calling `ArrayTypeSignature#getArrayClassInfo()`.

`ArrayClassInfo` extends `ClassInfo` with the following methods:

* **Dimensions:**
  * **`.getNumDimensions()`** gets the number of dimensions of the array as an `int`.
* **Element type:**
  * **`.getElementTypeSignature()`** will return the [`TypeSignature`](#typesignature) of the element type.
  * **`.getElementClassInfo()`** gets a `ClassInfo` object for the array element, if available. Will return `null` for an array element type that was not found during the scan, or a base type like `int`, `byte`, etc.
  * **`.loadElementClass()`** loads the array element class and returns a `Class<?>` reference for the class, e.g. this method will return `int.class` if the array type is `int[][]`.
* **Array type:**
  * **`.getArrayTypeSignature()`** will return the [`ArrayTypeSignature`](#arraytypesignature) object that this `ArrayClassInfo` was obtained from.
  * **`.getTypeSignatureStr()`** will return the raw internal type signature of the array class, e.g. will return `"[[I"` for an if the array type is `int[][]`.
  * **`.loadClass()`** creates an array class, given the element type and the number of dimensions, and returns a `Class<?>` reference, e.g. will return `int[][].class` given a raw type signature of `[[I`.

### `ClassRefOrTypeVariableSignature`

A type signature for a class reference or a type variable. Subclasses are [`ClassRefTypeSignature`](#classreftypesignature) and [`TypeVariableSignature`](#typevariablesignature).

### `ClassRefTypeSignature`

A type signature for a `Class` reference.

* **`.getBaseClassName()`** returns the base name of the referenced class (without suffixes or type arguments).
* **`.getFullyQualifiedClassName()`** returns the fully-qualified name of the referenced class (with suffixes, but without type arguments).
* **`.getTypeArguments()`** returns the type arguments of the class reference as a `List` of [`TypeArgument`](#typeargument) objects.
* **`.getSuffixes`** returns the class suffixes (for inner classes).
* **`.getSuffixTypeArguments`** returns the type arguments of the class reference as a `List` of `List`s of [`TypeArgument`](#typeargument) objects, one list for each suffix.
* **`.getClassInfo()`** returns the [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/API:-ClassInfo#classinfo) object for the referenced class, if the referenced class was encountered during scanning (causing a [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/API:-ClassInfo#classinfo) object to be created for it). May return null if the referenced class was not encountered during scanning (e.g. if the class was blacklisted). Even if `.getClassInfo()` returns null, `.loadClass()` may still be able to load the class by name.
* **`.loadClass()`** loads the referenced class, if it has not yet been loaded, and returns a `Class<?>` reference for the loaded class.
  * **`.loadClass(boolean ignoreExceptions)`** loads the referenced class, as above, but also allows you to ignore classloading exceptions (if there is an exception, it returns null instead).

### `TypeVariableSignature`

A type signature for a type variable.

* **`.getName()`** returns the name of the type variable (e.g. `"T"`) as a `String`.
* **`.resolve()`** looks up a type variable (e.g. `T`) in the defining method (or if that fails, looks up a type variable in the enclosing class), and returns the [`TypeParameter`](#typeparameter) with the same name (e.g. `T extends com.xyz.Cls`).

## Additional type-related classes

### `TypeArgument`

A (possibly-wildcarded) generic type argument.

* **`.getWildCard()`** returns a `Wildcard` enum value, which can be one of the values `NONE`, `ANY` (i.e. `?` in Java syntax), `EXTENDS` and `SUPER`.
* **`.getTypeSignature()`** returns a [`ReferenceTypeSignature`](#referencetypesignature) for the type bounded by the wildcard.

### `TypeParameter`

A generic type parameter.

* **`.getName()`** returns the type parameter identifier (e.g. `"T"`) as a `String`.
* **`.getClassBound()`** returns the type parameter class bound as a [`ReferenceTypeSignature`](#referencetypesignature). May be null if there is no class bound.
* **`.getInterfaceBounds()`** returns the type parameter interface bounds as a `List` of [`ReferenceTypeSignature`](#referencetypesignature) objects. Returns the empty list if there are no interface bounds.
