You can pass a scanning specification to the constructor of `FastClasspathScanner` to describe what should be scanned. This prevents irrelevant classpath entries from being unecessarily scanned, which can be time-consuming. (Note that calling the constructor does not start the scan, you must separately call `FastClasspathScanner#scan()` to perform the actual scan.)

```java
// Constructor for FastClasspathScanner
public FastClasspathScanner(String... scanSpec)
```

The constructor accepts a list of whitelisted package prefixes / jar names to scan, as well as blacklisted packages/jars not to scan, where blacklisted entries are prefixed with the `'-'` character. For example:

**Default constructor**

* `new FastClasspathScanner()`: If you don't specify any whitelisted package prefixes, all jarfiles and all directories on the classpath will be scanned, with the exception of the JRE system jars and the `java` and `sun` packages, which are blacklisted by default for efficiency (i.e. `java.lang`, `java.util` etc. are never scanned). See below for how to override these default blacklists.

**Whitelisting packages**

* `new FastClasspathScanner("com.x")` limits scanning to the package `com.x` and its sub-packages in all jarfiles and all directory entries on the classpath.
  * **Semantics of whitelisting:** Superclasses, subclasses etc. that are in a package that is not whitelisted (or that is blacklisted) will not be returned by a query, but can be used to query. For example, consider a class `com.external.X` that is a superclass of `com.xyz.X`, with a whitelist scanSpec of `com.xyz`. Then `ScanResult#getNamesOfSuperclassesOf("com.xyz.X")` will return an empty result, but `ScanResult#getNamesOfSubclassesOf("com.external.X")` will return `["com.xyz.X"]`.

**Blacklisting packages**

* `new FastClasspathScanner("com.x", "-com.x.y")` limits scanning to `com.x` and all sub-packages *except* `com.x.y` in all jars and directories on the classpath.

**Whitelisting or blacklisting specific classes**

* `new FastClasspathScanner("com.x", "javax.persistence.Entity")` limits scanning to `com.x` but also whitelists a specific external class `javax.persistence.Entity`. This makes it possible to search for classes annotated with the otherwise-non-whitelisted annotation class `javax.persistence.Entity` -- [see below](#detecting-annotations-superclasses-and-implemented-interfaces-outside-of-whitelisted-packages) for more info.
* `new FastClasspathScanner("com.x", "-com.x.BadClass")` scans within `com.x`, but blacklists the class `com.x.BadClass`. Note that a capital letter after the final '.' indicates a whitelisted or blacklisted class, as opposed to a package.

**Limiting scanning to specific jars**

* `new FastClasspathScanner("com.x", "-com.x.y", "jar:deploy.jar", "jar:library-*.jar", "jar:otherlibrary-*")` limits scanning to `com.x` and all its sub-packages except `com.x.y`, but only looks in jars named `deploy.jar`, `library-*.jar` and `otherlibrary-*` on the classpath (globs containing `*` are supported, and the `.jar` extension will be matched by `*` if not specified, along with other extensions such as `.zip`). Note:
  1. Whitelisting one or more jar entries prevents non-jar entries (directories) on the classpath from being scanned.
  2. Only the leafname of a jarfile can be specified in a `jar:` or `-jar:` entry, so if there is a chance of conflict, make sure the jarfile's leaf name is unique.
* `new FastClasspathScanner("com.x", "jar:")` limits scanning to `com.x` and all sub-packages, but only looks in jarfiles on the classpath -- directories are not scanned. (i.e. `"jar:"` is a wildcard to indicate that all jars are whitelisted, and as in the example above, whitelisting jarfiles prevents non-jars (directories) from being scanned.)
  
**Blacklisting specific jars**
  
* `new FastClasspathScanner("com.x", "-jar:irrelevant.jar")` limits scanning to `com.x` and all sub-packages in all directories on the classpath, and in all jars except `irrelevant.jar`. (i.e. blacklisting a jarfile only excludes the specified jarfile, it doesn't prevent all directories from being scanned, as with whitelisting a jarfile.)
* `new FastClasspathScanner("com.x", "-jar:")` limits scanning to `com.x` and all sub-packages, but only looks in directories on the classpath -- jarfiles are not scanned. (i.e. `"-jar:"` is a wildcard to indicate that all jars are blacklisted.)

**Matching system classes / scanning system jars**

* `new FastClasspathScanner("!", "com.x")`: Adding `"!"` to the scanning specification overrides the blacklisting of the system packages (`java.*` and `sun.*`), meaning classes in those packages can be used as match criteria. You will need this option if, for example, you are trying to find all classes that implement `java.lang.Comparable`, and you get the error `java.lang.IllegalArgumentException: Can't scan for java.lang.Comparable, it is in a blacklisted system package`. Note that if you disable system package blacklisting, you can scan for non-system classes that refer to system classes even if system jars are still blacklisted (e.g. if you add `"!"` to the spec, you can search for classes that implement `java.lang.Comparable` even though `java.lang.Comparable` is in a system jar, so won't itself be scanned). Adding `"!"` to the spec may increase the time and memory required to scan, since there are many references to system classes by non-system classes.
  * In particular, if you want to match all subclasses of `java.lang.Object`, you will need to add `"!"` to the scan spec, because `java.lang` is blacklisted by deafault. If you do not add `"!"`, you will get no matches.
* `new FastClasspathScanner("!!", "com.x")`: Adding `"!!"` to the spec overrides the blacklisting of the JRE system jars (`rt.jar` etc.), meaning those jars will be scanned, and also overrides the blacklisting of system packages (`java.*` and `sun.*`). You will need this option if you want to look for system classes that match a given criterion. Adding `"!!"` to the spec will increase the time and memory required to scan, since the system jars are large.
  * `"!!"` also implies `"!"`.
  * Note that without `"!!'` for disabling system jar blacklisting, if you put custom classes into the `lib/ext` directory in your JRE folder (which is a valid but rare way of adding jarfiles to the classpath), those classes will not be scanned, by association with the JRE.

## Detecting annotations, superclasses and implemented interfaces outside of whitelisted packages

In general, FashClasspathScanner cannot find relationships between classes, interfaces and annotations unless the entire path of references between them falls within a whitelisted (and non-blacklisted) package. This is intentional, to avoid calling the classloader on classes that fall outside the whitelisted path (class loading is time consuming, and triggers a class' static initializer code to run, which may have unintended consequences).

However, as shown below, it is possible to match classes based on references to other "external" classes, defined as superclasses, implemented interfaces, superinterfaces and annotations/meta-annotations that are defined outside of the whitelisted packages but that are *directly* referred to by a class defined within a whitelisted package: an external class is a class that is *exactly one reference link away* from a class in a whitelisted package.

External classes are not whitelisted by default, so are not returned by `ScanResult#getNamesOf...()` methods. However, you may whitelist external class names (in addition to package names) in the scan spec passed to the constructor. The FastClasspathScanner constructor determines that a passed string is a class name and not a package name if the letter after the last `'.'` is in upper case, as per standard Java conventions for package and class names. This will cause the external class to be returned by `ScanResult#getNamesOf...()` methods.

```java
// Given a class com.xyz.MyEntity that is annotated with javax.persistence.Entity:

// Result: ["com.xyz.MyEntity"], because com.xyz.MyEntity is in the whitelisted path com.xyz
List<String> matches1 = new FastClasspathScanner("com.xyz").scan()
    .getNamesOfClassesWithAnnotation("javax.persistence.Entity");

// Result: [], because javax.persistence.Entity is not explicitly whitelisted, and is not defined
// in a whitelisted package
List<String> matches2 = new FastClasspathScanner("com.xyz").scan()
    .getNamesOfAllAnnotationClasses();

// Result: ["javax.persistence.Entity"], because javax.persistence.Entity is explicitly whitelisted
List<String> matches3 = new FastClasspathScanner("com.xyz", "javax.persistence.Entity").scan()
    .getNamesOfAllAnnotationClasses();
```   
