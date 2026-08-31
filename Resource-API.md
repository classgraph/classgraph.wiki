See also the [ClassGraph API overview](https://github.com/classgraph/classgraph/wiki/ClassGraph-API).

### Contents

* [`Resource` usage pattern](#resource-usage-pattern)
* [`Resource`](#resource)
* [`CloseableByteBuffer`](#closeablebytebuffer)
* [`ResourceList`](#resourcelist)

## `Resource` usage pattern

💡 If you just need the content of the resource as a `String`, call `Resource#loadAsString()`, which loads the content and closes the resource for you.

A `Resource` can be opened as an `InputStream` or a `ByteBuffer`, or loaded as a `byte[]` array. After calling `open()` or `read()`, you must close either the `Resource` or the `InputStream` / `CloseableByteBuffer` you were handed, so that the stream is closed or the buffer is released. All three implement `AutoCloseable`, so try-with-resources does this for you, and closing both the `Resource` and what it handed you is safe:

```java
ResourceList matchingResources = scanResult.getResourcesWithPath("config/cfg.xml");
for (Resource resource : matchingResources) {
    try (resource; InputStream inputStream = resource.open()) {
        // ... Use inputStream ...
    }
}
```

`ResourceList` also implements `AutoCloseable`, and closing the list closes every `Resource` in it, so a single try-with-resources block can cover the whole list:

```java
try (ResourceList matchingResources = scanResult.getResourcesWithPath("config/cfg.xml")) {
    for (Resource resource : matchingResources) {
        InputStream inputStream = resource.open();
        // ... Use inputStream ...
    }
}
```

Alternatively you can use the `ResourceList#forEach*()` methods, which open the resource, hand its content to your consumer, and then close the resource for you:

```java
scanResult.getResourcesWithPath("config/cfg.xml").forEachInputStream((resource, inputStream) -> {
    // ... Use inputStream ...
});
```

## `Resource`

A reference to a file found within a classpath directory or jarfile, or within a module. Obtained by calling `ScanResult#getAllResources()` and related methods.

In addition to optionally scanning classes on the classpath, ClassGraph always records the names of all resources (files) encountered in accepted packages during the scan (including classfiles and non-class files). The content of any resource file, or of resource files with paths matching a certain pattern, can be read after the scan.

Behind the scenes, ClassGraph reads resources through the [virtual filesystem](https://github.com/classgraph/classgraph/wiki/Vfs-API), which reads a file through an NIO `FileChannel`, memory-mapping it on Windows and using positioned channel reads everywhere else. It translates transparently from the fastest available API for accessing any given resource to whichever API you want to use to read it, so that you can access the resource as an `InputStream`, a `ByteBuffer` or a `byte[]` array, in the fastest way possible.

* **Reading resource content:**
  > 💡 The simplest way to read from resources is by filtering a [`ResourceList`](#resourcelist) down to the resources with paths of interest, then calling one of the `.forEach*()` methods on the list, since those all close each `Resource` after the consumer has read from it.

  > 💡 If you read the content of a `Resource` yourself, using one of the following methods, don't forget to call `Resource#close()` when you have finished reading from it (or open the `Resource` in a try-with-resources block).

  > 🛑 **Important:** `Resource` is not threadsafe -- any given `Resource` should only be open in one thread at a time. Opening a `Resource` that is already open, or opening any `Resource` after the `ScanResult` has been closed, throws `IllegalStateException`.
  * **`.open()`** opens the resource as an `InputStream`.
  * **`.read()`** reads the resource as a `ByteBuffer`, wrapped in a [`CloseableByteBuffer`](#closeablebytebuffer). Where the resource is stored uncompressed in a file that is memory-mapped, the buffer is a slice of the mapping, with no copy; otherwise the content is read into a buffer of its own. Call `.getByteBuffer()` on the returned instance to reach the `ByteBuffer`. Close the `CloseableByteBuffer` when you are finished with it, to release the storage the buffer holds; closing the `Resource` does this for you. Where the buffer is a slice of a mapping, it must not be read after the `ScanResult` is closed, even while the `CloseableByteBuffer` is still open. What such a read does depends on the JDK: on JDK 22 and later the file has been unmapped by then and the read throws `IllegalStateException`, while below JDK 22 the open `CloseableByteBuffer` is what holds the file mapped, so the read quietly returns the file content. Either way it is a read of storage the `ScanResult` no longer owns, and below JDK 22 it also keeps the file locked on Windows until you close the buffer.
  * **`.load()`** loads the entire content of the resource as a `byte[]` array. (This calls `.close()` on the `Resource` once all the content has been loaded.)
  * **`.loadAsString()`** is a convenience method that calls `.load()` to get the resource content, then decodes and returns it as a `String`, assuming UTF-8 encoding. (This also calls `.close()` for you.)
  * **`.close()`** closes the underlying `InputStream`, or releases/unmaps the underlying `ByteBuffer`.
* **Reading resource metadata:**
  * A resource has three paths, all `String`, which differ only when the resource is stored below a package root such as `BOOT-INF/classes/`, below a multi-release version prefix such as `META-INF/versions/11/`, or both.
    * **`.getPath()`** is the *logical* path: relative to the package root, with the version prefix resolved away. This is the name the resource is addressed by, it corresponds to the resource's package, and it is the one to pass to `ClassLoader#getResource(String)` or to match against.
    * **`.getPathRelativeToClasspathElement()`** is where the resource is stored within its classpath element.
    * **`.getPathRelativeToContainer()`** is where it is stored within the jarfile or directory that contains the classpath element -- exactly the name the entry is stored under.
    * **`.getPackageRootPrefix()`** names the directory the classpath element starts at within its container, ending in `/`, or the empty string if the classpath element is not a package root, which is the usual case.

    Each of the three paths names a real entry of the thing it is relative to: `.getPathRelativeToContainer()` is the stored name, and the other two are that name with one or both prefixes taken off the front. These four rows cover every combination of the two prefixes, for a jarfile scanned on JDK 11 or above:

    | Stored under | `.getPackageRootPrefix()` | `.getPath()` | `.getPathRelativeToClasspathElement()` | `.getPathRelativeToContainer()` |
    | --- | --- | --- | --- | --- |
    | `com/xyz/resource.xml` | `""` | `com/xyz/resource.xml` | `com/xyz/resource.xml` | `com/xyz/resource.xml` |
    | `META-INF/versions/11/com/xyz/resource.xml` | `""` | `com/xyz/resource.xml` | `META-INF/versions/11/com/xyz/resource.xml` | `META-INF/versions/11/com/xyz/resource.xml` |
    | `BOOT-INF/classes/com/xyz/resource.xml` | `BOOT-INF/classes/` | `com/xyz/resource.xml` | `com/xyz/resource.xml` | `BOOT-INF/classes/com/xyz/resource.xml` |
    | `META-INF/versions/11/BOOT-INF/classes/com/xyz/resource.xml` | `BOOT-INF/classes/` | `com/xyz/resource.xml` | `com/xyz/resource.xml` | `META-INF/versions/11/BOOT-INF/classes/com/xyz/resource.xml` |

    > 💡 A version prefix is stored *outside* the package root, because a versioned copy of a package root is a whole copy of that subtree of the jarfile. So the version prefix reaches `.getPathRelativeToClasspathElement()` only when the classpath element is not a package root. Where it is one, the version prefix is not within the classpath element at all, and only `.getPathRelativeToContainer()` reports it -- a path such as `META-INF/versions/11/com/xyz/resource.xml` for the last row would name nothing, since no entry of the jarfile has that name.
  * **`.getLength()`** returns the length of the resource in bytes, or `-1` if unknown. This only reliably returns a valid value after calling `.read()` or `.load()` -- and after `.open()`, only if the underlying jarfile records the length in the zip entry, which not all jarfiles do.
  * **`.getLastModifiedMillis()`** returns the last modified time of the resource, in milliseconds since the epoch, taken from the directory entry for a file on disk, or from the zipfile central directory for a jarfile entry. Returns `0L` if unknown (e.g. for system module resources or jlink'd resources).
    > 💡 The ZIP format has no notion of timezone, so ClassGraph assumes that zipfile timestamps are UTC. If you know the timezone the zipfile was created in, and it was not UTC, you will need to apply the corresponding correction yourself.
  * **`.getPosixFilePermissions()`** returns the POSIX file permissions of the resource as an unmodifiable `Set<PosixFilePermission>` that iterates in `PosixFilePermission` declaration order (owner, then group, then others; read, then write, then execute within each), taken from the directory entry for a file on disk, or from the zipfile central directory for a jarfile entry. Returns null if unknown (e.g. for system module resources or jlink'd resources, or on filesystems or operating systems that are not POSIX-compliant).
  * **`.getURI()`** returns a `URI` for the resource.
  * **`.getURL()`** returns a `URL` for the resource, including a `jrt:` URL for a system module or jlink'd runtime image on JDK 9+.
  * **`.getClasspathElementURI()`** returns a `URI` for the classpath element or module containing the resource.
  * **`.getClasspathElementURL()`** returns a `URL` for the classpath element or module containing the resource, including a `jrt:` URL on JDK 9+.
  * **`.getClasspathElementFile()`** returns a `File` for the package root directory or jarfile containing the resource, or null if there is no such file -- which is the case for resources in system modules or jlink'd runtime images (whose location is a `jrt:` URI), for modules with an unknown location, and for jars downloaded from an `http://` or `https://` classpath entry straight into RAM rather than to a temporary file.
  * **`.getModuleReference()`** returns the `java.lang.module.ModuleReference` for the module containing the resource, or null if the resource was found in a directory or jarfile on the traditional classpath.
* **Reaching the virtual filesystem:**
  * **`.getVfsEntry()`** returns the [`VfsEntry`](https://github.com/classgraph/classgraph/wiki/Vfs-API#vfsentry) that the resource is read from, giving you the rest of the [`Vfs` API](https://github.com/classgraph/classgraph/wiki/Vfs-API) for it: reading it as a `ReadableByteChannel`, addressing it as a `java.nio.file.Path` of a read-only virtual filesystem, or asking for its compressed size.
    > 🛑 The returned `VfsEntry` stops working once the [`ScanResult`](https://github.com/classgraph/classgraph/wiki/ScanResult-API#scanresult) that the `Resource` came from is closed, since closing the `ScanResult` closes the `Vfs` that the entry is read through.

## `CloseableByteBuffer`

Returned by `Resource#read()` and by `VfsEntry#read()`. Wraps a `ByteBuffer` in an `AutoCloseable`, so that whatever storage the buffer holds is handed back when the `CloseableByteBuffer` is closed. Some of these buffers own nothing of their own -- an entry read from inside a jarfile is a slice of the jarfile, which is released when the `ScanResult` or `Vfs` is closed -- so closing one can do nothing at all, but the wrapper is the same either way, so the calling code does not have to know which kind it has.

* **`.getByteBuffer()`** returns the wrapped `ByteBuffer`, or null once the `CloseableByteBuffer` has been closed.
* **`.close()`** releases the wrapped `ByteBuffer`. For a buffer returned by `Resource#read()`, this closes the `Resource` it came from. Closing twice has no effect, so the buffer is only released once, however many times it is closed.

```java
try (CloseableByteBuffer buf = resource.read()) {
    ByteBuffer byteBuffer = buf.getByteBuffer();
    // ... Use byteBuffer ...
}
```

## `ResourceList`

Extends `ArrayList<Resource>`, and implements `AutoCloseable`, with the following convenience methods.

> 💡 `ResourceList` instances returned by the ClassGraph API are unmodifiable: any attempt to add, remove, replace or sort their elements throws `UnsupportedOperationException`. Copy the list if you need a modifiable version of it, e.g. `new ArrayList<>(resourceList)`.

* **Closing:**
  * **`.close()`** closes every [`Resource`](#resource) in the list, releasing any open file handles or memory mappings. This makes a `ResourceList` usable as the resource of a try-with-resources block.
* **Converting to `Map`:**
  * **`.asMap()`** returns the `ResourceList` as a `Map<String, ResourceList>` that maps each path to a `ResourceList` of the resources with that path, sorted by path. Each map value lists the resources with that path in the order they appear in the `ResourceList`.
    > 💡 If a resource path is duplicated across different classpath elements, the `ResourceList` in the map value will contain more than one element. See also `.findDuplicatePaths()`.
  * **`.findDuplicatePaths()`** returns the [`Resource`](#resource) elements in this list that have a non-unique path, as a `List<Entry<String, ResourceList>>`, with the path as the key and a `ResourceList` of two or more [`Resource`](#resource) objects with that path as the value. The list is sorted in lexicographic order of path.
* **Reading resource metadata for each [`Resource`](#resource) in the list:**
  * **`.getPaths()`** returns the paths of the resources in this list relative to the package root, by calling `.getPath()` on each [`Resource`](#resource) in the list. Returns a `List<String>`.
  * **`.getPathsRelativeToClasspathElement()`** returns the paths of the resources in this list relative to the classpath element, by calling `.getPathRelativeToClasspathElement()` on each [`Resource`](#resource) in the list. Returns a `List<String>`.
  * **`.getURIs()`** returns the URIs of the resources in this list, as a `List<URI>`.
  * **`.getURLs()`** returns the URLs of the resources in this list, as a `List<URL>`, including `jrt:` URLs on JDK 9+.
* **Selecting [`Resource`](#resource) elements:**
  * **`.get(String resourcePath)`** returns a `ResourceList` of the resources in this list with the given path, or the empty list if there are none. (This returns a list rather than a single [`Resource`](#resource), because the same path may occur in more than one classpath element or module.)
  * **`.filter(Predicate<Resource> filter)`** returns a `ResourceList` that is the subset of the original list for which the given predicate returns true.
  * **`.classFilesOnly()`** returns a `ResourceList` that is the subset of the original list whose paths end with `.class`.
  * **`.nonClassFilesOnly()`** returns a `ResourceList` that is the subset of the original list whose paths do not end with `.class`.
* **Reading the content of each [`Resource`](#resource) in the list:**
  > 💡 These methods all have distinct names, rather than being overloads of a single name, so that a lambda passed as the consumer is never ambiguous.

  > 💡 Each of the three content types comes in two forms: the plain form propagates any `IOException` thrown while opening or reading a resource (or thrown by the consumer itself) to the caller, and the `IgnoringIOException` form silently skips that resource and continues with the rest of the list.

  > 💡 All six methods call `Resource#close()` after the consumer returns, and return `this`, for method chaining.
  * **`.forEachByteArray(ByteArrayConsumer consumer)`** / **`.forEachByteArrayIgnoringIOException(ByteArrayConsumer consumer)`** loads the complete content of each resource in the list, and calls the consumer with the content.
    * **`ByteArrayConsumer`** is a `FunctionalInterface` with the single abstract method `void accept(Resource resource, byte[] byteArray) throws IOException`.
  * **`.forEachInputStream(InputStreamConsumer consumer)`** / **`.forEachInputStreamIgnoringIOException(InputStreamConsumer consumer)`** opens each resource in the list as an `InputStream`, and calls the consumer with the stream.
    * **`InputStreamConsumer`** is a `FunctionalInterface` with the single abstract method `void accept(Resource resource, InputStream inputStream) throws IOException`.
  * **`.forEachByteBuffer(ByteBufferConsumer consumer)`** / **`.forEachByteBufferIgnoringIOException(ByteBufferConsumer consumer)`** reads each resource in the list as a `ByteBuffer`, and calls the consumer with the buffer.
    * **`ByteBufferConsumer`** is a `FunctionalInterface` with the single abstract method `void accept(Resource resource, ByteBuffer byteBuffer) throws IOException`.
