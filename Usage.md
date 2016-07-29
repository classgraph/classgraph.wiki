### Usage

There are three different mechanisms for using FastClasspathScanner (these mechanisms can be used together if necessary):

1. Add `MatchProcessors` to a new `FastClasspathScanner` instance, then call `FastClasspathScanner#scan()` to start the scan. If matching classes or files are found, the method `MatchProcessor#processMatch()` will be called.
2. Call `FastClasspathScanner#scan()` to create a `ScanResult` instance, then query this instance for classes matching certain criteria.
3. Call `FastClasspathScanner#scan()` to create a `ScanResult` instance, then call `ScanResult#getClassNameToClassInfo()` to get a mapping from class name to an object describing the class' relationship to other classes. This map can be queried for specific classes, or you can iterate through the values of the map to get info about all whitelisted classes encountered during the scan, e.g. using Java 8 streams, and filter for classes that match specific criteria.

**Mechanism 1:**

1. Create a FastClasspathScanner instance, [passing the constructor](#constructor) a whitelist of package prefixes to scan within (and/or a blacklist of package prefixes to ignore, prefixed with `'-'`);
2. Add one or more [`MatchProcessor`](https://github.com/lukehutch/fast-classpath-scanner/tree/master/src/main/java/io/github/lukehutch/fastclasspathscanner/matchprocessor) instances to the FastClasspathScanner by 3alling a `#match...()` method on the `FastClasspathScanner` instance;
4. Optionally call 'FastClasspathScanner#verbose()` to give verbose output for debugging purposes; and
5. Call `FastClasspathScanner#scan()` to start the scan.
 
```java
// Java 7 version:
new FastClasspathScanner("com.xyz.widget")  
    .matchSubclassesOf(Widget.class, new SubclassMatchProcessor<Widget>() {
        @Override
        public void processMatch(Class<? extends Widget> matchingClass) {
            System.out.println("Subclass of Widget: " + matchingClass))
        }
    })
    // Optional, in case you want to debug any issues with scanning
    .verbose()
    // Actually perform the scan -- don't forget this call, or nothing will happen
    .scan();

// Java 8 version:
new FastClasspathScanner("com.xyz.widget")  
    .matchSubclassesOf(Widget.class, 
            c -> System.out.println("Subclass of Widget: " + c))
    .scan();
    
// Alternative Java 8 version using a method reference:
List<Class<? extends Widget>> widgetSubclasses = new ArrayList<>();
new FastClasspathScanner("com.xyz.widget")
    .matchSubclassesOf(Widget.class, widgetSubclasses::add)
    .scan();
```

Many of the methods of `FastClasspathScanner` return `this`, so that you can use the [method chaining](http://en.wikipedia.org/wiki/Method_chaining) / "fluent" calling style, as shown in the example above.

**Mechanism 2:**

1. Construct a `FastClasspathScanner` instance.
2. Call `FastClasspathScanner#scan()` to scan the classpath and obtain a `ScanResult`.
3. Call `ScanResult#getNamesOf...()` methods to query for classes, interfaces and annotations of interest.

This method does not call the classloader on any matching classes, which avoids the overhead of classfile loading, and means that static initializer blocks are not run for matching classes during the scan. (The `ScanResult#getNamesOf...()` methods return class name strings rather than `Class<?>` references, and FastClasspathScanner reads the classfile binary headers directly, which is why the classloader does not need to be run to return results using this mechanism.)

```java
// No need to add any MatchProcessors, just create a new scanner and then call
// .scan() to parse the class hierarchy of all classfiles on the classpath.
// This will return an object of type ScanResult, which can be queried.
ScanResult scanResult = new FastClasspathScanner("com.xyz.widget").scan();

// Get the names of all subclasses of Widget on the classpath from the
// ScanResult (without calling the classloader on any matching classes):
List<String> subclassesOfWidget =
    scanResult.getNamesOfSubclassesOf(Widget.class.getName());
```

**Mechanism 3:**

1. Construct a `FastClasspathScanner` instance.
2. Call `FastClasspathScanner#scan()` to scan the classpath and obtain a `ScanResult`.
3. Call `Map<String, ClassInfo> classNameToClassInfo = ScanResult#getClassNameToClassInfo()` to get a map from class name to a `ClassInfo` object describing the class.
4. Use the `classNameToClassInfo` map to get information about a specific class, by calling `ClassInfo classInfo = classNameToClassInfo.get(className)`. (Note that the result will be null if the named class was not found during the scan, e.g. if the class exists, but did not match the whitelist criteria for the scan.) Then call `ClassInfo` methods such as `classInfo.getNamesOfSubinterfaces()` or `classInfo.getClassesImplementing()` to obtain information about how the named class is related to other classes.
5. Alternatively, if using Java 8, call `ScanResult#classNameToClassInfo()#values()#stream()` to create a stream of ClassInfo instances that may be filtered for specific criteria using `ClassInfo` predicate functions, e.g. `.filter(ci -> ci.implementsInterface(Runnable.class.getName()))`.

```java
// Java 7 / Java 8: manually query classNameToClassInfo
ScanResult scanResult = new FastClasspathScanner("com.xyz.widget").scan();
Map<String, ClassInfo> classNameToClassInfo = scanResult.getClassNameToClassInfo();
ClassInfo widgetClassInfo = classNameToClassInfo.get("com.xyz.widget.Widget");
List<String> widgetSubClasses = widgetClassInfo == null ? Collections.emptyList()
        : widgetClassInfo.getNamesOfSubclasses();

// Alternatively, in Java 8: filter ClassInfo objects for all whitelisted classes
// using Java 8 stream processing. Note that multiple filter() stages can be added
// to specify multiple matching criteria (only one filter stage is shown below):
List<String> widgetSubClasses = new FastClasspathScanner("com.xyz.widget").scan()
        .getClassNameToClassInfo().values().stream()
                .filter(ci -> ci.hasSuperclass(Widget.class.getName()))
                .map(ci -> ci.getClassName())
                .collect(Collectors.toList());
```
