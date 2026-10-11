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

The abstract classes in this hierarchy are sealed, so a pattern `switch` over a `TypeSignature` that lists `BaseTypeSignature`, `ArrayTypeSignature`, `ClassRefTypeSignature` and `TypeVariableSignature` needs no `default` case.

## Example usage

The following methods return a `TypeSignature`. Prefer `getTypeSignatureOrTypeDescriptor()` to `getTypeSignature()` or `getTypeDescriptor()`: it returns the type signature, which includes generic type information, if there is one, and otherwise the type descriptor, which does not.

* **Generic class type signature:** `ClassInfo#getTypeSignature()` -- returns a [`ClassTypeSignature`](#classtypesignature) for the type of the class, if the class is generic, otherwise returns `null`. A class has no type descriptor in the classfile, so `ClassInfo#getTypeDescriptor()` synthesizes one from the class name, the superclass name and the implemented interface names, and `ClassInfo#getTypeSignatureOrTypeDescriptor()` falls back to that for non-generic classes.
* **Field type signature:** `FieldInfo#getTypeSignatureOrTypeDescriptor()` -- returns a [`TypeSignature`](#typesignature) for the type of the field.
* **Method type signature:**
  * **Method result type signature:** call `MethodInfo#getTypeSignatureOrTypeDescriptor()` to get a [`MethodTypeSignature`](#methodtypesignature) for the type of the method, then `MethodTypeSignature#getResultType()` to get the result type of the method as a [`TypeSignature`](#typesignature).
  * **Method parameter type signatures:** call `MethodInfo#getParameterInfo()` to get a `List` of [`MethodParameterInfo`](https://github.com/classgraph/classgraph/wiki/MethodInfo-API#methodparameterinfo) objects for the method parameters, then for each method parameter, call `MethodParameterInfo#getTypeSignatureOrTypeDescriptor()` to get a [`TypeSignature`](#typesignature) for the method parameter.

For example, to check the result type of a method:

```java
try (ScanResult scanResult = new ClassGraph().enableNonSystemModules().enableClasspath()
        .enableClassInfo().enableMethodInfo()
        .acceptPackages(packageName).scan()) {
    ClassInfo classInfo = scanResult.getClassInfo(className);
    MethodInfoList methodInfoList = classInfo.getMethodInfo(methodName);
    MethodInfo methodInfo = methodInfoList.get(0);  // First method named {methodName}
    MethodTypeSignature methodTypeSignature = methodInfo
            .getTypeSignatureOrTypeDescriptor();
    TypeSignature resultTypeSignature = methodTypeSignature.getResultType();
    if (resultTypeSignature instanceof ArrayTypeSignature arrayTypeSignature) {
        System.out.println("Method " + methodInfo.getName() + " returns a "
                + arrayTypeSignature.getNumDimensions() + "-dimensional array of "
                + arrayTypeSignature.getElementTypeSignature());
    } else if (resultTypeSignature instanceof BaseTypeSignature baseTypeSignature) {
        System.out.println("Method " + methodInfo.getName() + " returns "
                + baseTypeSignature.getTypeName());
    } else if (resultTypeSignature instanceof ClassRefTypeSignature classRefTypeSignature) {
        System.out.println("Method " + methodInfo.getName() + " returns "
                + classRefTypeSignature.getFullyQualifiedClassName());
    } else if (resultTypeSignature instanceof TypeVariableSignature typeVariableSignature) {
        // Look up the declaration of the type variable
        TypeParameter typeParameter = typeVariableSignature.resolve();
        System.out.println("Method " + methodInfo.getName()
                + " returns type variable " + typeVariableSignature.getName()
                + ", which is declared as " + typeParameter);
    }
}
```

Most of the information in a [`TypeSignature`](#typesignature) is only available from its subclasses, so you usually have to test or cast it to the right subclass (e.g. [`ClassRefTypeSignature`](#classreftypesignature)) first. For example:

```java
public class TestReadingTypeArgs {
    static class A<X> {
    }

    static abstract class B {
        abstract A<Integer> a();
    }

    public static void main(String[] args) {
        try (ScanResult scanResult = new ClassGraph().enableNonSystemModules().enableClasspath()
                .acceptPackages(TestReadingTypeArgs.class.getPackage().getName())
                .enableClassInfo().enableMethodInfo().ignoreClassVisibility()
                .ignoreMethodVisibility().scan()) {
            ClassInfo bClass = scanResult.getClassInfo(B.class.getName());
            MethodInfo aMethodInfo = bClass.getMethodInfo("a").get(0);
            MethodTypeSignature aType = aMethodInfo.getTypeSignatureOrTypeDescriptor();
            TypeSignature aResultType = aType.getResultType();
            ClassRefTypeSignature aResultTypeConcrete = (ClassRefTypeSignature) aResultType;
            String aTypeClassName = aResultTypeConcrete.getFullyQualifiedClassName();
            // A is a nested class, so its type arguments belong to the last suffix, "A"
            List<List<TypeArgument>> aSuffixTypeArgs = aResultTypeConcrete.getSuffixTypeArguments();
            List<TypeArgument> aTypeArgs = aSuffixTypeArgs.get(aSuffixTypeArgs.size() - 1);
            TypeArgument aTypeArg0 = aTypeArgs.get(0);
            String aTypeArg0BaseClassName =
                    ((ClassRefTypeSignature) aTypeArg0.getTypeSignature()).getBaseClassName();
            System.out.println("Method a() returns type " + aTypeClassName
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

class DerivedA implements Base<String>  { public String  getT() { return ""; } }
class DerivedB implements Base<Integer> { public Integer getT() { return 0;  } }
```

the result type of `Base#getT()` is just `T`. It is `String` only when viewed through `DerivedA`, and `Integer` only when viewed through `DerivedB`.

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

`contextClass` is the *subtype you are viewing the declaring class through* -- it is the answer to "what type does this method return when called on a `DerivedA`?". It is not an enclosing class, and it is required rather than inferred because a `MethodInfo` or `FieldInfo` belongs to the class that declares it and is shared by every subclass that inherits it, so it does not itself record which subtype you reached it through.

Because the method is defined on `TypeSignature`, it applies equally to method result types, method parameter types and field types:

```java
// Method parameter type
methodInfo.getParameterInfo().get(0).getTypeSignatureOrTypeDescriptor()
        .resolveTypeVariables(contextClass);

// Field type
fieldInfo.getTypeSignatureOrTypeDescriptor().resolveTypeVariables(contextClass);
```

Resolution walks up the superclass and superinterface chain of the context class, composing the type arguments each level supplies for the level above it, so bindings passed through intermediate classes are resolved too:

```java
class Mid<U> implements Base<U> { }
class Derived extends Mid<Integer> { }   // Base's T resolves to Integer
```

A type variable that an inner class inherits from its enclosing class is matched by the enclosing class. Given `class Outer<V> { abstract class Inner implements Base<V> {} }`, the result type of `Base#getT()` resolves to `String` against a subclass of `Outer<String>.Inner`, and a type variable used in `Inner` resolves against a subclass of `Outer<String>`.

Type variables are substituted inside type arguments at any depth (`Map<A, List<B>>`) and inside array element types (`T[][]`). An array type substituted for the element type of an array type adds its dimensions, so `E[]` with `E := String[]` resolves to `String[][]`. Type annotations are kept: a type annotation on a use of a type variable, such as the `@A` in `@A T` or `List<@A T>`, is placed on the type that replaces the type variable, before that type's own type annotations -- on the innermost class of a nested class type (as in `Map.@A Entry`), on the outermost dimension of an array type, and on the wildcard of a wildcard type argument. The original type signature is never modified -- a new one is returned, or the same object if nothing was substituted.

A type variable is deliberately **left unchanged** when it cannot be resolved:

* the context class is not a subtype of the class declaring the type variable;
* the supertype, or any supertype between it and the context class, is used in raw form, so supplies no type argument (an inner class of a generic class that is referenced with no type arguments, as in `Outer.Inner`, is used in raw form);
* the type variable is shadowed by a type parameter of the method that declares the type (`<T> T identity(T t)` declares its own `T`);
* the type argument is a wildcard with no equivalent outside type-argument position -- `?` or `? super X`. An upper-bounded wildcard `? extends X` resolves to `X`. Within type-argument position, wildcards are substituted verbatim, so `List<T>` with `T := ? extends Number` resolves to `List<? extends Number>`;
* the result would have more than 255 array dimensions, the most the JVM allows.

### Other options

`TypeVariableSignature#resolve()` resolves a type variable to its declaration (its [`TypeParameter`](#typeparameter)), by looking first at the method whose signature it is part of, then at the class it is used in, then, for an inner class, at the classes it is nested in. That gives you the variable's bounds, not a substituted type argument.

If you are willing to load the classes, you can instead use the reflection API together with a library like [gentyref](https://code.google.com/archive/p/gentyref/) / [GeAnTyRef](https://github.com/leangen/geantyref#creating-annotated-types-dynamically-using-typefactory), which can find the concrete and generic type signature of a loaded class.

## Type signature classes

### `ClassTypeSignature`

A type signature for a generic class, returned by `ClassInfo#getTypeSignature()`.

* **`.getTypeParameters()`** returns the type parameters of the class as a `List` of [`TypeParameter`](#typeparameter) objects.
* **`.getSuperclassSignature()`** returns a [`ClassRefTypeSignature`](#classreftypesignature) for the superclass of this class, or null for `java.lang.Object`.
* **`.getSuperinterfaceSignatures()`** returns a `List` of [`ClassRefTypeSignature`](#classreftypesignature) objects for the interfaces implemented by this class.

### `MethodTypeSignature`

A type signature for a method, returned by `MethodInfo#getTypeSignature()` or `MethodInfo#getTypeSignatureOrTypeDescriptor()`.

* **`.getTypeParameters()`** returns the type parameters of the method as a `List` of [`TypeParameter`](#typeparameter) objects, or the empty list if the method is not generic.
* **`.getResultType()`** returns a [`TypeSignature`](#typesignature) for the result type of the method.
* **`.getThrowsSignatures()`** returns a `List` of [`ClassRefOrTypeVariableSignature`](#classrefortypevariablesignature) objects for any exceptions or errors that can be thrown by the method.
* To obtain method parameter type signatures, first call `MethodInfo#getParameterInfo()` to obtain a `List` of [`MethodParameterInfo`](https://github.com/classgraph/classgraph/wiki/MethodInfo-API#methodparameterinfo) objects, one per method parameter, and then call `MethodParameterInfo#getTypeSignatureOrTypeDescriptor()` on each of them.
* **`.getReceiverTypeAnnotationInfo()`** returns an [`AnnotationInfoList`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationinfolist) of any type annotations on an explicit receiver parameter of the method, or the empty list if there are none (including when the method has no explicit receiver parameter). The list is sorted and unpacked as for `.getTypeAnnotationInfo()`, and the same `IllegalStateException` is thrown if `ClassGraph#enableAnnotationInfo()` was not called. `toString()` renders these annotations as a first parameter named `this`, without its type, as in `void (@A this, int)`.

### `TypeSignature`

A type signature or type descriptor, representing the type of a field, the return type of a method, the type of a method parameter, etc. Subclasses are [`ReferenceTypeSignature`](#referencetypesignature) and [`BaseTypeSignature`](#basetypesignature).

All subclasses of `TypeSignature` include the following methods:

* **`.resolveTypeVariables(ClassInfo contextClass)`** returns this type signature with any type variables substituted by the type arguments that `contextClass` supplies for them, or this type signature itself if nothing could be substituted. See [Resolving type variables](#resolving-type-variables).
* **`.equalsIgnoringTypeParams(TypeSignature other)`** returns `true` if this type signature and the other type signature are equal, ignoring any type parameters (including those of the enclosing classes of an inner class, as in `Outer<String>.Inner<Integer>`) and any type annotations. A type variable is considered equal to a class reference if the type variable's bound can be reconciled with that class, so that a type signature parsed from a generic signature can be compared with the corresponding erased type descriptor.
* **`.toString(boolean useSimpleNames, Collection<AnnotationInfo> annotationsToExclude)`** returns the type as `toString()` does, or as `toStringWithSimpleNames()` does if `useSimpleNames` is true, but leaves out the given annotations where they are written on the type itself (for an array type, on its element type; for a static nested class such as `Map.Entry`, on the nested class). An annotation whose `@Target` includes `TYPE_USE` as well as a declaration kind such as `FIELD` is recorded by the compiler both on the declaration and on the declared type, so passing the annotations of a field, method or method parameter renders its type without repeating them. An annotation written inside the type, such as on a type argument in `List<@NonNull String>`, is part of the type and is kept.

The following two methods are available on every type signature class on this page, including [`ClassTypeSignature`](#classtypesignature), [`MethodTypeSignature`](#methodtypesignature), [`TypeArgument`](#typeargument) and [`TypeParameter`](#typeparameter), which are not subclasses of `TypeSignature`:

* **`.getTypeAnnotationInfo()`** returns an [`AnnotationInfoList`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationinfolist) of any type annotations on the type signature, or the empty list if there are none. The list is sorted by annotation name, since the order of type annotations in a classfile is not specified; annotations with the same name keep the order they were read in. The repeats of a `@Repeatable` annotation are unpacked from their container annotation, as in the [`AnnotationInfoList`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationinfolist) of the annotations on a declaration. Throws `IllegalStateException` if `ClassGraph#enableAnnotationInfo()` was not called before the scan, since type annotations are only read when it is.
* **`.toStringWithSimpleNames()`** returns a simpler rendering of the type signature than `toString()`, by using only the [simple name](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Class.html#getSimpleName()) of any classes or annotations in the type signature.

### `BaseTypeSignature`

A type signature for a base type (a primitive type or `void`).

* **`.getType()`** returns `int.class`, `long.class`, `short.class`, `double.class`, `float.class`, `char.class`, `boolean.class`, `byte.class`, or `void.class`.
* **`.getTypeName()`** returns `"int"`, `"long"`, `"short"`, `"double"`, `"float"`, `"char"`, `"boolean"`, `"byte"` or `"void"`, matching `Class#getTypeName()`.
* **`.getTypeSignatureChar()`** returns the single character used to represent the type in a classfile-internal type signature: `I`, `J`, `S`, `D`, `F`, `C`, `Z`, `B` or `V` respectively.

### `ReferenceTypeSignature`

A type signature for a reference type. Subclasses are [`ClassRefOrTypeVariableSignature`](#classrefortypevariablesignature) and [`ArrayTypeSignature`](#arraytypesignature).

### `ArrayTypeSignature`

A type signature for an array type.

* **`.getElementTypeSignature()`** returns the type of the innermost nested element type of the array (e.g. for an array of type `int[][][]`, this returns a [`BaseTypeSignature`](#basetypesignature) representing `int.class`).
* **`.getNumDimensions()`** returns the number of dimensions of the array.
* **`.getNestedType()`** returns a `TypeSignature` for the array class with one dimension fewer, or the innermost element type if there are no nested array dimensions.
* **`.getTypeSignatureString()`** returns the raw classfile-internal array type signature string, e.g. `"[[I"` for `int[][]`.
* **`.getArrayClassInfo()`** returns an [`ArrayClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#arrayclassinfo) for the array class. Every array type with the same class name shares one `ArrayClassInfo`, which describes the erased array class, so its type signature has no type arguments or type annotations; those are only on this `ArrayTypeSignature`. An array of a type variable is named after the erasure of the type variable, so `T[]` with `T extends Number` gives the `ArrayClassInfo` for `java.lang.Number[]`.

### `ClassRefOrTypeVariableSignature`

A type signature for a class reference or a type variable. Subclasses are [`ClassRefTypeSignature`](#classreftypesignature) and [`TypeVariableSignature`](#typevariablesignature).

### `ClassRefTypeSignature`

A type signature for a `Class` reference.

* **`.getBaseClassName()`** returns the base name of the referenced class (without suffixes or type arguments).
* **`.getFullyQualifiedClassName()`** returns the fully-qualified name of the referenced class (with suffixes, but without type arguments).
* **`.getTypeArguments()`** returns the type arguments of the base class (not of any suffix) as a `List` of [`TypeArgument`](#typeargument) objects.
* **`.getSuffixes()`** returns the class suffixes, which are the simple names of nested classes. A `'$'` that is not followed by a name is part of the name before it, so `Lp/Obj$;` (the class of a Scala `object`) has the base class name `p.Obj$` and no suffixes. After a `'.'`, which javac writes once an enclosing class has type arguments, a `'$'` is part of the name, so `Lp/Outer<TT;>.Inner$Name;` has the one suffix `Inner$Name`. A `'$'` at the start of a class name or of a package segment is part of that name, so `Lcom/foo/$AutoValue_Foo;` has the base class name `com.foo.$AutoValue_Foo` and no suffixes. Any other `'$'` is read as a separator, even where it is part of a class name, since only the classfile of the class itself can tell the two apart: Scala's `Lsc/$colon$colon;` has the base class name `sc.$colon` and the suffix `colon`, while `.getFullyQualifiedClassName()` is still `sc.$colon$colon`.
* **`.getSuffixTypeArguments()`** returns the type arguments of the suffixes as a `List` of `List`s of [`TypeArgument`](#typeargument) objects, one list for each suffix.
* **`.getSuffixTypeAnnotationInfo()`** returns a `List` of [`AnnotationInfoList`](https://github.com/classgraph/classgraph/wiki/AnnotationInfo-API#annotationinfolist) elements, one for each suffix, consisting of the type annotations of that suffix. The list for a suffix with no type annotations is empty, and the result is empty if there are no suffixes. Each list is sorted and unpacked as for `.getTypeAnnotationInfo()`, and the same `IllegalStateException` is thrown if `ClassGraph#enableAnnotationInfo()` was not called. The type annotations on the base class are returned by the superclass method `TypeSignature#getTypeAnnotationInfo()`.
* **`.getClassInfo()`** returns the [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfo) object for the referenced class, if the referenced class was encountered during scanning (causing a [`ClassInfo`](https://github.com/classgraph/classgraph/wiki/ClassInfo-API#classinfo) object to be created for it). Returns null if the referenced class was not encountered during scanning, e.g. if it is outside the accepted packages and the scan did not come across it -- call `.getFullyQualifiedClassName()` if you need the class name in that case.

### `TypeVariableSignature`

A type signature for a type variable.

* **`.getName()`** returns the name of the type variable (e.g. `"T"`) as a `String`.
* **`.resolve()`** looks up a type variable (e.g. `T`) in the type parameters of the method whose signature it is part of, then in those of the class it is used in, then, if that class is an inner (non-static member) class, in those of the classes it is nested in, innermost first. It returns the [`TypeParameter`](#typeparameter) with the same name (e.g. `T extends com.xyz.Cls`). If none of these declares a type parameter of that name, an unbounded `TypeParameter` with just the type variable's name is returned. The search stops at a class that was not scanned, and at a local or anonymous class, since ClassGraph does not look up the type parameters of the enclosing method, or whether that method is static. Throws `IllegalStateException` if the class that the type variable is used in was not found during the scan.
  * A type variable declared by a method does not equal a type variable of the same name declared by a class, even when both are used in the same class.
* **`.toStringWithTypeBound()`** returns the type variable along with its type bound, if available (e.g. `"T extends com.xyz.Cls"`), or just the type variable if it has no bound or the bound could not be determined. This is the string form of what `.resolve()` returns.

## Additional type-related classes

### `TypeArgument`

A (possibly-wildcarded) generic type argument.

* **`.getWildcard()`** returns a `Wildcard` enum value, which can be one of the values `NONE`, `ANY` (i.e. `?` in Java syntax), `EXTENDS` and `SUPER`.
* **`.getTypeSignature()`** returns a [`ReferenceTypeSignature`](#referencetypesignature) for the type bounded by the wildcard, or null if the wildcard is `ANY`.

### `TypeParameter`

A generic type parameter.

* **`.getName()`** returns the type parameter identifier (e.g. `"T"`) as a `String`.
* **`.getClassBound()`** returns the type parameter class bound as a [`ReferenceTypeSignature`](#referencetypesignature). May be null if there is no class bound.
* **`.getInterfaceBounds()`** returns the type parameter interface bounds as a `List` of [`ReferenceTypeSignature`](#referencetypesignature) objects. Returns the empty list if there are no interface bounds.
