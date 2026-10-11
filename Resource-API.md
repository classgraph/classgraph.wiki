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

Alternatively you can use the `ResourceList#forEach*()` methods, which open the resource, hand its content to your consumer, and close the resource for you:

```java
scanResult.getResourcesWithPath("config/cfg.xml").forEachInputStream((resource, inputStream) -> {
    // ... Use inputStream ...
});
```

## `Resource`

A reference to a file found within a classpath directory or jarfile, or within a module. Obtained by calling `ScanResult#getAllResources()` and related methods.

Whether or not class scanning is enabled, ClassGraph records the path of every resource it finds in the accepted packages, classfiles included. The content of any of these resources can be read after the scan.

Behind the scenes, ClassGraph reads resources through the [virtual filesystem](https://github.com/classgraph/classgraph/wiki/Vfs-API), which reads a file through an NIO `FileChannel`, memory-mapping a jarfile on Windows and using positioned channel reads everywhere else. Whichever of these is used, you can read the resource as an `InputStream`, a `ByteBuffer` or a `byte[]` array.

* **Reading resource content:**
  > 💡 The simplest way to read resources is to filter a [`ResourceList`](#resourcelist) down to the paths you want, then call one of the `.forEach*()` methods on the list, which close each `Resource` for you. A `.forEach*()` method that reaches a resource you already have open throws `IllegalStateException` and leaves your stream or buffer open.

  > 💡 If you read a `Resource` yourself with one of the following methods, call `Resource#close()` when you have finished reading it, or open it in a try-with-resources block.

  > 🛑 **Important:** `Resource` is not thread-safe -- a `Resource` should only be open in one thread at a time. Opening a `Resource` that is already open, or opening any `Resource` after the `ScanResult` has been closed, throws `IllegalStateException`.
  * **`.open()`** opens the resource as an `InputStream`.
  * **`.read()`** reads the resource as a `ByteBuffer`, wrapped in a [`CloseableByteBuffer`](#closeablebytebuffer). Where the resource is stored uncompressed in a file that is memory-mapped, the buffer is a slice of the mapping, with no copy; otherwise the content is read into a buffer of its own. Call `.getByteBuffer()` on the returned instance to reach the `ByteBuffer`. Close the `CloseableByteBuffer` when you are finished with it, to release the storage the buffer holds; closing the `Resource` does this for you. Closing the `ScanResult` closes the `CloseableByteBuffer` too, whether or not you have, so that no file is left mapped past that close; `getByteBuffer()` returns null from then on. The close cannot revoke a `ByteBuffer` reference you took out of the wrapper before the close. Reading through such a reference after the close is a bug: if the buffer is a memory mapping, the read throws `IllegalStateException`. Files are only memory-mapped on Windows, so the exception can only happen there, but the read is a bug on every platform. Read the buffer inside the try-with-resources block that holds the wrapper.
  * **`.load()`** loads the entire content of the resource as a `byte[]` array. (This calls `.close()` on the `Resource` once all the content has been loaded.)
  * **`.loadAsString()`** is a convenience method that calls `.load()` to get the resource content, then decodes and returns it as a `String`, assuming UTF-8 encoding. (This also calls `.close()` for you.) **`.loadAsString(Charset charset)`** does the same, decoding with the given charset.
  * **`.close()`** closes the underlying `InputStream`, or releases/unmaps the underlying `ByteBuffer`.
* **Reading resource metadata:**
  * A resource has two paths, both `String`, which differ only when the resource is stored below a package root such as `BOOT-INF/classes/`, below a multi-release version prefix such as `META-INF/versions/11/`, or both.
    * **`.getPath()`** is the *logical* path: relative to the package root, with the version prefix resolved away. This is the name the resource is addressed by, it corresponds to the resource's package, and it is the one to pass to `ClassLoader#getResource(String)` or to match against.
    * **`.getPathRelativeToContainer()`** is where it is stored within the jarfile or directory that contains the classpath element -- exactly the name the entry is stored under.
    * **`.getPackageRootPrefix()`** names the directory the classpath element starts at within its container, ending in `/`, or the empty string if the classpath element is not a package root, which is the usual case.

    Both paths name a real entry of the thing they are relative to: `.getPathRelativeToContainer()` is the stored name, and `.getPath()` is that name with both prefixes taken off the front. These four rows cover every combination of the two prefixes, for a jarfile scanned on JDK 11 or above:

    | Stored under | `.getPackageRootPrefix()` | `.getPath()` | `.getPathRelativeToContainer()` |
    | --- | --- | --- | --- |
    | `com/xyz/resource.xml` | `""` | `com/xyz/resource.xml` | `com/xyz/resource.xml` |
    | `META-INF/versions/11/com/xyz/resource.xml` | `""` | `com/xyz/resource.xml` | `META-INF/versions/11/com/xyz/resource.xml` |
    | `BOOT-INF/classes/com/xyz/resource.xml` | `BOOT-INF/classes/` | `com/xyz/resource.xml` | `BOOT-INF/classes/com/xyz/resource.xml` |
    | `META-INF/versions/11/BOOT-INF/classes/com/xyz/resource.xml` | `BOOT-INF/classes/` | `com/xyz/resource.xml` | `META-INF/versions/11/BOOT-INF/classes/com/xyz/resource.xml` |
  * **`.getLength()`** returns the length of the resource in bytes, or `-1` if unknown. This only reliably returns a valid value after calling `.read()` or `.load()` -- and after `.open()`, only if the underlying jarfile records the length in the zip entry, which not all jarfiles do.
  * **`.getLastModifiedMillis()`** returns the last modified time of the resource, in milliseconds since the epoch, taken from the directory entry for a file on disk, or from the zipfile central directory for a jarfile entry. Returns `0L` if unknown (e.g. for system module resources or jlink'd resources).
    > 💡 The MS-DOS timestamp of a zip entry is a local date and time, and does not record which time zone it is in. ClassGraph assumes that it is in UTC, so if the zipfile was written in another time zone, you will need to correct for the offset yourself. (`java.util.zip.ZipFile` assumes instead that it is in the default time zone of the JVM reading it.) An entry that also has an extended timestamp or Info-ZIP Unix extra field, which is in UTC, gets its time from that field, and needs no correction.
  * **`.getPosixFilePermissions()`** returns the POSIX file permissions of the resource as an unmodifiable `Set<PosixFilePermission>` that iterates in `PosixFilePermission` declaration order (owner, then group, then others; read, then write, then execute within each), taken from the directory entry for a file on disk, or from the zipfile central directory for a jarfile entry. Returns null if unknown (e.g. for system module resources or jlink'd resources, or on filesystems or operating systems that are not POSIX-compliant).
  * **`.getURI()`** returns a `URI` for the resource.
  * **`.getURL()`** returns a `URL` for the resource, including a `jrt:` URL for a system module or jlink'd runtime image on JDK 9+.
  * **`.getClasspathElementURI()`** returns a `URI` for the classpath element or module containing the resource.
  * **`.getClasspathElementURL()`** returns a `URL` for the classpath element or module containing the resource, including a `jrt:` URL on JDK 9+.
  * **`.getClasspathElementFile()`** returns a `File` for the package root directory or jarfile containing the resource, or null if there is no such file -- which is the case for resources in system modules or jlink'd runtime images (whose location is a `jrt:` URI), for modules whose location is unknown or is not an existing file, and for a directory or jarfile in a filesystem that supports the `Path` API but not the `File` API, such as jimfs or a mounted zipfile. A jar downloaded from a URL, such as an `http://` or `https://` classpath entry, is held in RAM, and this returns null for it, unless it is larger than `ClassGraph#setMaxBufferedJarRAMSize(int)` allows: it is then written to a temporary file, and this returns that file, which is deleted when the `ScanResult` is closed.
  * **`.getModuleReference()`** returns the `java.lang.module.ModuleReference` for the module containing the resource, or null if the resource was found in a directory or jarfile on the traditional classpath.
* **Reaching the virtual filesystem:**
  * **`.getVfsEntry()`** returns the [`VfsEntry`](https://github.com/classgraph/classgraph/wiki/Vfs-API#vfsentry) that the resource is read from, giving you the rest of the [`Vfs` API](https://github.com/classgraph/classgraph/wiki/Vfs-API) for it: reading it as a `ReadableByteChannel`, addressing it as a `java.nio.file.Path` of a read-only virtual filesystem, or asking for its compressed size.
    > 🛑 The returned `VfsEntry` stops working once the [`ScanResult`](https://github.com/classgraph/classgraph/wiki/ScanResult-API#scanresult) that the `Resource` came from is closed, since closing the `ScanResult` closes the `Vfs` that the entry is read through.

## `CloseableByteBuffer`

Returned by `Resource#read()` and by `VfsEntry#read()`. Wraps a `ByteBuffer` in an `AutoCloseable`, so that whatever storage the buffer holds is handed back when the `CloseableByteBuffer` is closed. What that storage is depends on the entry: a file read from a directory is copied into a buffer of its own, which holds the file open until it is closed; a module resource owns a buffer that the module reader lends out; and an entry read from inside a jarfile is read from the jarfile, which stays open (and, on Windows, mapped) until the `ScanResult` or `Vfs` that opened it is closed, so closing the buffer of a jarfile entry releases nothing of its own. The wrapper is the same either way, so the calling code does not have to know which kind it has.

* **`.getByteBuffer()`** returns the wrapped `ByteBuffer`, or null once the `CloseableByteBuffer` has been closed.
* **`.close()`** releases the wrapped `ByteBuffer`. For a buffer returned by `Resource#read()`, this closes the `Resource` it came from. Closing twice has no effect, so the buffer is only released once, however many times it is closed. Closing the `Resource` closes its buffer, so closing a buffer from `Resource#read()` after the `Resource` has been closed does nothing, and cannot close a later `open()` or `read()` of the same `Resource`.
* **`new CloseableByteBuffer(ByteBuffer byteBuffer, Runnable onClose)`** wraps a `ByteBuffer`, and runs `onClose` the first time the wrapper is closed.
* **`new CloseableByteBuffer(CloseableByteBuffer inner, Runnable onClose)`** wraps the buffer of another open `CloseableByteBuffer`, and runs `onClose` the first time the new wrapper is closed. Closing `inner`, including by closing the `ScanResult` or `Vfs` it was read through, makes `.getByteBuffer()` of the new wrapper return null too. Closing the new wrapper does not close `inner` unless `onClose` does. Throws `IllegalArgumentException` if `inner` has already been closed.

```java
try (CloseableByteBuffer buf = resource.read()) {
    ByteBuffer byteBuffer = buf.getByteBuffer();
    // ... Use byteBuffer ...
}
```

## `ResourceList`

An [unmodifiable](https://github.com/classgraph/classgraph/wiki/ClassGraph-API#what-all-the-info-lists-have-in-common) `List<Resource>`, whether returned by ClassGraph or constructed from a completed collection, that also implements `AutoCloseable`, with the following convenience methods.

> 💡 `ResourceList` instances returned by the ClassGraph API are unmodifiable: any attempt to add, remove, replace or sort their elements throws `UnsupportedOperationException`. Copy the list if you need a modifiable version of it, e.g. `new ArrayList<>(resourceList)`.

* **Closing:**
  * **`.close()`** closes every [`Resource`](#resource) in the list, releasing any open file handles or memory mappings. This makes a `ResourceList` usable as the resource of a try-with-resources block.
* **Converting to `Map`:**
  * **`.asMap()`** returns the `ResourceList` as a `Map<String, ResourceList>` that maps each path to a `ResourceList` of the resources with that path, sorted by path. Each map value lists the resources with that path in the order they appear in the `ResourceList`. The keys are exactly the strings returned by `Resource#getPath()`, and `Map#get()` does not normalize the path you pass it, so use `.get(String)` to look up a path written in another form.
    > 💡 If a resource path is duplicated across different classpath elements, the `ResourceList` in the map value will contain more than one element. See also `.findDuplicatePaths()`.
  * **`.findDuplicatePaths()`** returns the [`Resource`](#resource) elements in this list that have a non-unique path, as a `List<Entry<String, ResourceList>>`, with the path as the key and a `ResourceList` of two or more [`Resource`](#resource) objects with that path as the value. The list is sorted in lexicographic order of path.
* **Reading resource metadata for each [`Resource`](#resource) in the list:**
  * **`.getPaths()`** returns the paths of the resources in this list relative to the package root, by calling `.getPath()` on each [`Resource`](#resource) in the list. Returns a `List<String>`.
  * **`.getPathsRelativeToContainer()`** returns the paths of the resources in this list relative to the jarfile or directory that contains their classpath element, by calling `.getPathRelativeToContainer()` on each [`Resource`](#resource) in the list. Returns a `List<String>`.
  * **`.getURIs()`** returns the URIs of the resources in this list, as a `List<URI>`.
  * **`.getURLs()`** returns the URLs of the resources in this list, as a `List<URL>`, including `jrt:` URLs on JDK 9+.
* **Selecting [`Resource`](#resource) elements:**
  * **`.get(String resourcePath)`** returns a `ResourceList` of the resources in this list with the given path, or the empty list if there are none. (This returns a list rather than a single [`Resource`](#resource), because the same path may occur in more than one classpath element or module.) The path is normalized before it is matched, as by `ScanResult#getResourcesWithPath()`: any leading or trailing `/` is removed, empty and `.` segments are removed, and each `..` segment removes the segment before it, without going above the package root. So `"/a/b.txt"`, `"a//b.txt"` and `"a/./b.txt"` all match a resource whose path is `"a/b.txt"`. Letter case is matched exactly.
  * **`.filter(Predicate<Resource> filter)`** returns a `ResourceList` that is the subset of the original list for which the given predicate returns true.
  * **`.classFilesOnly()`** returns a `ResourceList` that is the subset of the original list whose paths end with `.class`, ignoring case.
  * **`.nonClassFilesOnly()`** returns a `ResourceList` that is the subset of the original list that `.classFilesOnly()` leaves out.
* **Reading the content of each [`Resource`](#resource) in the list:**
  > 💡 These methods all have distinct names, rather than being overloads of a single name, so that a lambda passed as the consumer is never ambiguous.

  > 💡 Each of the three content types comes in two forms: the plain form propagates any `IOException` thrown while opening or reading a resource (or thrown by the consumer itself) to the caller, and the `IgnoringIOException` form silently skips that resource and continues with the rest of the list.

  > 💡 The `forEachInputStream` and `forEachByteBuffer` methods call `Resource#close()` after the consumer returns. The `forEachByteArray` methods load each resource with `Resource#load()`, which closes it before the consumer is called. All six return `this`, for method chaining.

  > 🛑 A resource that is already open cannot be opened again, so these methods throw `IllegalStateException` when they reach one, and leave that resource open, so that whatever opened it can still use it.
  * **`.forEachByteArray(ByteArrayConsumer consumer)`** / **`.forEachByteArrayIgnoringIOException(ByteArrayConsumer consumer)`** loads the complete content of each resource in the list, and calls the consumer with the content.
    * **`ByteArrayConsumer`** is a `FunctionalInterface` with the single abstract method `void accept(Resource resource, byte[] byteArray) throws IOException`.
  * **`.forEachInputStream(InputStreamConsumer consumer)`** / **`.forEachInputStreamIgnoringIOException(InputStreamConsumer consumer)`** opens each resource in the list as an `InputStream`, and calls the consumer with the stream.
    * **`InputStreamConsumer`** is a `FunctionalInterface` with the single abstract method `void accept(Resource resource, InputStream inputStream) throws IOException`.
  * **`.forEachByteBuffer(ByteBufferConsumer consumer)`** / **`.forEachByteBufferIgnoringIOException(ByteBufferConsumer consumer)`** reads each resource in the list as a `ByteBuffer`, and calls the consumer with the buffer.
    * **`ByteBufferConsumer`** is a `FunctionalInterface` with the single abstract method `void accept(Resource resource, ByteBuffer byteBuffer) throws IOException`.
