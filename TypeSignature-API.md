See also the [ClassGraph API overview](https://github.com/classgraph/classgraph/wiki/ClassGraph-API).

ClassGraph parses classfile-internal type signature and type descriptor strings (like `"Ljava/lang/String;"`) into type signature objects [`ClassTypeSignature`](#classtypesignature), [`MethodTypeSignature`](#methodtypesignature), and [`TypeSignature`](#typesignature).

### Contents

* [Type signature class hierarchy](#type-signature-class-hierarchy)
* [Example usage](#example-usage)
* [Resolving type variables](#resolving-type-variables)
* [Type signature classes](#type-signature-classes)
  * [`ClassTypeSignature`](#classtypesignature)
  * [`MethodTypeSignature`](#methodtypesignature)
  * [`TypeSignature`](#typesignature)
    * [`BaseTypeSignature`](#basetypesignature)
    * [`ReferenceTypeSignature`](#referencetypesignature)
      * [`ArrayTypeSignature`](#arraytypesignature)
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
  * **Method parameter type signatures:** call `MethodInfo#getParameterInfo()` to get an array of [`MethodParameterInfo`](https://github.com/classgraph/classgraph/wiki/MethodInfo-API#methodparameterinfo) objects for the method parameters, then for each method parameter, call `MethodParameterInfo#getTypeSignatureOrTypeDescriptor()` to get a [`TypeSignature`](#typesignature) for the method parameter.

For example, to check the result type of a method:

```java
try (ScanResult scanResult = new ClassGraph().enableAllInfo()
        .acceptPackages(packageName).scan()) {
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

You probably have to cast a value of [`TypeSignature`](#typesignature) returned by the ClassGraph API into the correct subclass type (e.g. [`ClassRefTypeSignature`](#classreftypesignature)) to get any useful information. For example:

```java
public class TestReadingTypeArgs {
    static class A<X> {
    }

    static abstract class B {
        abstract A<Integer> a();
    }

    public static void main(String[] args) {
        try (ScanResult scanResult = new ClassGraph()
                .acceptPackages(TestReadingTypeArgs.class.getPackage().getName())
                .enableAllInfo().scan()) {
            ClassInfo bClass = scanResult.getClassInfo(B.class.getName());
            MethodInfo aMethodInfo = bClass.getMethodInfo("a").get(0);
            MethodTypeSignature aType = aMethodInfo.getTypeSignatureOrTypeDescriptor();
            TypeSignature aResultType = aType.getResultType();
            ClassRefTypeSignature aResultTypeConcrete = (ClassRefTypeSignature) aResultType;
            String aTypeBaseClassName = aResultTypeConcrete.getBaseClassName();
            List<TypeArgument> aTypeArgs = aResultTypeConcrete.getTypeArguments();
            TypeArgument aTypeArg0 = aTypeArgs.get(0);
            String aTypeArg0BaseClassName =
                    ((ClassRefTypeSignature) aTypeArg0.getTypeSignature()).getBaseClassName();
            System.out.println("Method a() returns type " + aTypeBaseClassName
                    + " with argument " + aTypeArg0BaseClassName);
        }
    }
}
```

This prints:

```
Method a() returns type TestReadingTypeArgs$A with argument java.lang.Integer
```

## Resolving type variables

ClassGraph does not substitute type arguments into type parameters automatically, so you may get a [`TypeVariableSignature`](#typevariablesignature) for the type signature of a field, method, method parameter, etc., where you were expecting a concrete type. This is not an omission: a type variable has no single concrete value. Given

```java
interface Base<T> {
    T getT();
}

class DerivedA implements Base<String>  { }
class DerivedB implements Base<Integer> { }
```

the result type of `Base#getT()` is genuinely just `T`. It is `String` only when viewed through `DerivedA`, and `Integer` only when viewed through `DerivedB`.

### `TypeSignature#resolveTypeVariables(ClassInfo contextClass)`

Use this method to substitute the type arguments that a particular subtype supplies:

```java
ClassInfo base = scanResult.getClassInfo("Base");
ClassInfo derivedA = scanResult.getClassInfo("DerivedA");

TypeSignature resultType = base.getMethodInfo("getT").get(0)
        .getTypeSignatureOrTypeDescriptor().getResultType();

resultType.toString();                                    // "T"
resultType.resolveTypeVariables(derivedA).toString();      // "java.lang.String"
```

`contextClass` is the *subtype you are viewing the declaring class through* — it is the answer to "what type does this method return when called on a `DerivedA`?". It is not an enclosing class, and it is required rather than inferred because a `MethodInfo` or `FieldInfo` belongs to the class that declares it and is shared by every subclass that inherits it, so it does not itself record which subtype you reached it through.

Because the method is defined on `TypeSignature`, it applies equally to method result types, method parameter types and field types:

```java
// Method parameter type
methodInfo.getParameterInfo()[0].getTypeSignatureOrTypeDescriptor()
        .resolveTypeVariables(contextClass);

// Field type
fieldInfo.getTypeSignatureOrTypeDescriptor().resolveTypeVariables(contextClass);
```

Resolution walks up the superclass and superinterface chain of the context class, composing the type arguments each level supplies for the level above it, so bindings passed through intermediate classes are resolved too:

```java
class Mid<U> implements Base<U> { }
class Derived extends Mid<Integer> { }   // Base's T resolves to Integer
```

Type variables are substituted inside type arguments at any depth (`Map<A, List<B>>`) and inside array element types (`T[][]`). The original type signature is never modified — a new one is returned, or the same object if nothing was substituted.

A type variable is deliberately **left unchanged** when it cannot be resolved:

* the context class is not a subtype of the class declaring the type variable;
* the supertype is used in raw form, so supplies no type argument;
* the type variable is shadowed by a type parameter of the method that declares the type (`<T> T identity(T t)` declares its own `T`);
* the type argument is a wildcard with no equivalent outside type-argument position — `?` or `? super X`. An upper-bounded wildcard `? extends X` resolves to `X`. Within type-argument position, wildcards are substituted verbatim, so `List<T>` with `T := ? extends Number` resolves to `List<? extends Number>`;
* the type variable is one that an inner class inherits from its enclosing class, since the classfile records it as declared by the inner class, which is not on the supertype chain of a subclass of the enclosing class.

### Other options

`TypeVariableSignature#resolve()` resolves a type variable to its declaration (its [`TypeParameter`](#typeparameter)), by looking first at the containing method and then at the containing class. That gives you the variable's bounds, not a substituted type argument.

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
* To obtain method parameter type signatures, first call `MethodInfo#getParameterInfo()` to obtain an array of [`MethodParameterInfo`](https://github.com/classgraph/classgraph/wiki/MethodInfo-API#methodparameterinfo) objects, one per method parameter, and then call `MethodParameterInfo#getTypeSignatureOrTypeDescriptor()`.
* **`.getReceiverTypeAnnotationInfo()`** returns an [`AnnotationInfoList`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationinfolist) of any type annotations on an explicit receiver parameter of the method, if present, otherwise returns null.

### `TypeSignature`

A type signature or type descriptor, representing the type of a field, the return type of a method, the type of a method parameter, etc. Subclasses are [`ReferenceTypeSignature`](#referencetypesignature) and [`BaseTypeSignature`](#basetypesignature).

All subclasses of `TypeSignature` include the following methods:

* **`.getTypeAnnotationInfo()`** returns an [`AnnotationInfoList`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationinfolist) of any type annotations on the type signature, if present, otherwise returns null.
* **`.toStringWithSimpleNames()`** returns a simpler rendering of the type signature than than `TypeSignature#toString()`, by using only the [simple name](https://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/lang/Class.html#getSimpleName()) of any classes or annotations in the type signature.
* **`.resolveTypeVariables(ClassInfo contextClass)`** returns this type signature with any type variables substituted by the type arguments that `contextClass` supplies for them, or this type signature itself if nothing could be substituted. See [Resolving type variables](#resolving-type-variables).

### `BaseTypeSignature`

A type signature for a base type (a primitive type or `void`).

* **`.getType()`** returns `int.class`, `long.class`, `short.class`, `double.class`, `float.class`, `char.class`, `boolean.class`, `byte.class`, or `void.class`.
* **`.getTypeStr()`** retuns `"int"`, `"long"`, `"short"`, `"double"`, `"float"`, `"char"`, `"boolean"`, `"byte"` or `"void"`.

### `ReferenceTypeSignature`

A type signature for a reference type. Subclasses are [`ClassRefOrTypeVariableSignature`](#classrefortypevariablesignature) and [`ArrayTypeSignature`](#arraytypesignature).

### `ArrayTypeSignature`

A type signature for an array type.

* **`.getElementTypeSignature()`** returns the type of the innermost nested element type of the array (e.g. for an array of type `int[][][]`, this returns a [`BaseTypeSignature`](#basetypesignature) representing `int.class`).
* **`.getNumDimensions()`** returns the number of dimensions of the array.
* **`.getNestedType()`** returns a `TypeSignature` for the array class with one dimension fewer, or the innermost element type if there are no nested array dimensions.
* **`.loadClass()`** loads and returns the array class represented by the type signature (e.g. `Point[][].class`).
* **`.loadElementClass()`** loads the class for the innermost nested element type of the array, and returns a `Class<?>` reference (e.g. returns `Point.class` for a type signature corresponding to `Point[][]`).
* **`.getArrayClassInfo()`** returns an [`ArrayClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#arrayclassinfo) for the array class.

### `ClassRefOrTypeVariableSignature`

A type signature for a class reference or a type variable. Subclasses are [`ClassRefTypeSignature`](#classreftypesignature) and [`TypeVariableSignature`](#typevariablesignature).

### `ClassRefTypeSignature`

A type signature for a `Class` reference.

* **`.getBaseClassName()`** returns the base name of the referenced class (without suffixes or type arguments).
* **`.getFullyQualifiedClassName()`** returns the fully-qualified name of the referenced class (with suffixes, but without type arguments).
* **`.getTypeArguments()`** returns the type arguments of the class reference as a `List` of [`TypeArgument`](#typeargument) objects.
* **`.getSuffixes`** returns the class suffixes (for inner classes).
* **`.getSuffixTypeArguments`** returns the type arguments of the class reference as a `List` of `List`s of [`TypeArgument`](#typeargument) objects, one list for each suffix.
* **`.getSuffixTypeAnnotationInfo`** returns the a `List` of [`AnnotationInfoList`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationinfolist) elements, one for each suffix, consisting of the type annotations of the suffix, or `null` if there are no suffix type annotations. Note that the type annotation on the base class is obtained by calling the superclass method `TypeSignature#getTypeAnnotationInfo()`.
* **`.getClassInfo()`** returns the [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfo) object for the referenced class, if the referenced class was encountered during scanning (causing a [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfo) object to be created for it). May return null if the referenced class was not encountered during scanning (e.g. if the class was rejected). Even if `.getClassInfo()` returns null, `.loadClass()` may still be able to load the class by name.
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
