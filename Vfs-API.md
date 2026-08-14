The `classgraph-vfs` library is a read-only virtual filesystem. It reads directories, jarfiles and modules through one interface, however they are named, and lets you read what you find as a stream, a channel, a byte array, a string, a `ByteBuffer`, or a `java.nio.file.Path`. It is the storage layer that ClassGraph itself scans through, and it can be used on its own, with no scanning involved.

```xml
<dependency>
    <groupId>io.github.classgraph</groupId>
    <artifactId>classgraph-vfs</artifactId>
    <version>LATEST</version>
</dependency>
```

If you already depend on `classgraph`, you have this library too: `classgraph` depends on `classgraph-classpath`, which depends on `classgraph-vfs`, which depends on `classgraph-base`.

Three classes carry the API: **`Vfs`** opens things, a **`VfsRoot`** is one opened directory, jarfile or module, and a **`VfsEntry`** is one file within it. Two more turn up as you use them: **`CloseableByteBuffer`** wraps a buffer you have to close, and **`VfsVisitor`** is the callback that `VfsRoot#walk()` takes. That is the entire public API.

```java
import io.github.classgraph.vfs.*;

try (Vfs vfs = new Vfs()) {
    for (VfsEntry entry : vfs.open("outer.jar!/lib/inner.jar").getEntries()) {
        System.out.println(entry.getName() + " (" + entry.getLength() + " bytes)");
    }
}
```

## Contents

* [One interface over every kind of storage](#one-interface-over-every-kind-of-storage)
* [Reading through java.nio.file](#reading-through-javaniofile)
* [Nested jarfiles, package roots and multi-release jarfiles](#nested-jarfiles-package-roots-and-multi-release-jarfiles)
* [Vfs](#vfs)
* [VfsRoot](#vfsroot)
* [VfsEntry](#vfsentry)
* [VfsVisitor](#vfsvisitor)
* [Lifetime and closing](#lifetime-and-closing)
* [Thread safety](#thread-safety)
* [What is not reported](#what-is-not-reported)

## One interface over every kind of storage

The point of the library is that the same three lines of code read all of these, and nothing in them says which kind of storage is being read:

| The thing you have | How to open it |
| --- | --- |
| A path, as a string | `vfs.open("/path/to/classes")` |
| A `File` | `vfs.open(file)` |
| A `Path`, in any filesystem provider | `vfs.open(path)` |
| A `URI` or a `URL` | `vfs.open(uri)`, `vfs.open(url)` |
| A jarfile at an HTTPS address | `new Vfs().enableURLScheme("https")`, then `vfs.open("https://.../lib.jar")` |
| A jarfile inside another jarfile, to any depth | `vfs.open("outer.jar!/lib/inner.jar")` |
| A package root inside a jarfile | `vfs.open("app.jar!/BOOT-INF/classes")` |
| A module | `vfs.open(moduleReference)` |
| A jarfile arriving on a stream | `vfs.open(inputStream, "name.jar")` |
| A jarfile already in memory | `vfs.open(bytes, "name.jar")` |

Every one of those returns a `VfsRoot`, and every `VfsRoot` lists `VfsEntry` objects with `getEntries()` or `walk()`. `root.getKind()` tells you which of `DIRECTORY`, `ARCHIVE` or `MODULE` you got, if you care; most code does not need to.

Once you have a `VfsEntry`, there are seven ways to read it, so that you can hand its content to whatever the next piece of code expects without a copy in between:

| Read it as | Method | Notes |
| --- | --- | --- |
| `InputStream` | `entry.open()` | Decompressed on the fly. You own it, and must close it. |
| `ReadableByteChannel` | `entry.openChannel()` | Likewise. |
| `ByteBuffer` | `entry.read()` | Returns a `CloseableByteBuffer`, which you must close. Where the entry is stored uncompressed in a file that can be mapped, this *is* the memory mapping, with no copy. |
| `byte[]` | `entry.load()` | Your own copy, so it stays valid after the `Vfs` is closed. |
| `String` | `entry.loadAsString()` | Decoded as UTF-8. |
| `Path` | `entry.asPath()` | A path in the read-only filesystem view of the root, for code that reads through `java.nio.file.Files`. |
| `Path` in the real filesystem | `entry.getNioPath()` | Null unless the entry really is a file this JVM has mounted, i.e. only for a directory root. |

For example, this reads one file out of a jarfile nested inside another jarfile, decodes it, and never writes anything to disk:

```java
try (Vfs vfs = new Vfs()) {
    VfsEntry entry = vfs.open("/path/to/outer.jar!/BOOT-INF/lib/inner.jar")
            .getEntry("META-INF/MANIFEST.MF");
    if (entry != null) {
        System.out.println(entry.loadAsString());
    }
}
```

## Reading through java.nio.file

`root.asFileSystem()` returns a read-only `java.nio.file.FileSystem` over any root, so anything that takes a `Path` can read a directory, a jarfile, a nested jarfile, a package root, a module, or a jarfile that exists only in RAM, without knowing which it has:

```java
try (Vfs vfs = new Vfs()) {
    FileSystem fs = vfs.open("/path/to/outer.jar!/BOOT-INF/lib/inner.jar").asFileSystem();
    byte[] classfile = Files.readAllBytes(fs.getPath("/com/xyz/Widget.class"));
    try (Stream<Path> paths = Files.walk(fs.getPath("/"))) {
        paths.filter(Files::isRegularFile).forEach(System.out::println);
    }
}
```

The separator is `/` and the root directory is `/`, whichever kind of root it is a view of. Files are read with `Files.newInputStream`, `Files.newByteChannel`, `Files.readAllBytes` and `Files.readString`; directories are listed with `Files.newDirectoryStream`, `Files.list` and `Files.walk`, and are synthesized from the names of the entries below them, since a jarfile need not contain an entry for every directory whose contents it holds. `getPathMatcher` supports both `glob:` and `regex:`. `basic` is the only attribute view.

Everything that would write -- `Files.delete`, `Files.write`, `Files.copy`, `Files.move`, `Files.createDirectory`, `Files.newOutputStream`, `setTimes`, and `newByteChannel` with a write option -- throws `ReadOnlyFileSystemException`. `FileSystem#close()` throws `UnsupportedOperationException`, because the `Vfs` owns the file handles, memory mappings and temporary files behind it: close the `VfsRoot` to drop this view of it, or the `Vfs` to release the storage. Either one makes `isOpen()` return false.

The JDK ships a zip filesystem provider, and it is the right tool when you have a jarfile you can name as a `Path`. It cannot open a module, and it cannot open a jarfile that was never written to disk. It also cannot name a nested jarfile: given `jar:file:/path/to/outer.jar!/BOOT-INF/lib/inner.jar` it keeps only the part before the first `!/`, and silently opens `outer.jar` instead, so the entries of `inner.jar` are not there.

## Nested jarfiles, package roots and multi-release jarfiles

A jarfile inside another jarfile is named by separating the two with `!/`, to any depth:

```java
VfsRoot inner = vfs.open("outer.jar!/lib/inner.jar!/lib/innermost.jar");
```

A nested jarfile that is stored uncompressed is read in place, with no copy. One that is stored deflated is inflated into RAM, or spilled to a temporary file if it exceeds `maxBufferedJarRAMSize` (64MB by default); any such file is deleted when the `Vfs` is closed. Call `disableNestedJars()` if `!/` should only ever mean a package root.

If the last `!/` section names a directory rather than a jarfile, it is a **package root**: only the entries below it are reported, and the root is stripped from their names. This is how a Spring Boot jarfile's classes are read:

```java
try (Vfs vfs = new Vfs()) {
    VfsRoot classes = vfs.open("/path/to/app.jar!/BOOT-INF/classes");
    // An entry stored as "BOOT-INF/classes/com/xyz/Widget.class"
    // is reported as "com/xyz/Widget.class"
    VfsEntry widget = classes.getEntry("com/xyz/Widget.class");
    System.out.println("package root: " + classes.getPackageRoot());
}
```

`VfsRoot#getPath()` returns the jarfile's path without the package root; `VfsRoot#getPackageRoot()` returns the package root, or the empty string if the whole jarfile is the root.

For a **multi-release** jarfile, only the newest version of each entry that the running JVM can use is reported, and the `META-INF/versions/<version>/` prefix is stripped from the name -- so `getEntry("com/xyz/Widget.class")` returns the right version of the class for this JVM, and `META-INF/versions/` never appears in an entry name. Call `enableMultiReleaseVersions()` to see every version instead.

## Vfs

A `Vfs` opens things, and owns the file handles, memory mappings and temporary files that back them. It is `AutoCloseable`, and belongs in a try-with-resources block.

| Method | Effect |
| --- | --- |
| `VfsRoot open(String path)` | Open a directory or jarfile named by a path, which may contain `!/` sections and may be a URL. Throws `IOException` if it could not be opened or read. |
| `VfsRoot open(File file)` | Open a directory or jarfile named by a `File`. |
| `VfsRoot open(Path path)` | Open a directory or jarfile named by a `Path`, in any filesystem provider, not only the default one. |
| `VfsRoot open(URI uri)`<br>`VfsRoot open(URL url)` | Open a directory or jarfile named by a `URI` or `URL`. `file:` and `jar:` always work; any other scheme has to be enabled first. |
| `VfsRoot open(ModuleReference ref)` | Open a module. |
| `VfsRoot open(InputStream in, String name)` | Read a jarfile from a stream. The stream is read in full, into RAM or a temporary file. |
| `VfsRoot open(byte[] bytes, String name)` | Read a jarfile you already hold in memory. |
| `void close()` | Close every root this `Vfs` opened, release every file handle and memory mapping, and delete every temporary file. |

| Configuration | Effect |
| --- | --- |
| `Vfs verbose()` | Log what is read to the `io.github.classgraph.ClassGraph` logger, at `INFO` level, when the `Vfs` is closed. For diagnosis only; not a stable output format. |
| `Vfs disableNestedJars()` | Do not open jarfiles nested within other jarfiles, so a `!/` section can only name a package root. |
| `Vfs enableMultiReleaseVersions()` | Report every version of a multi-release jarfile's entries, rather than only the newest version this JVM can use. |
| `Vfs enableURLScheme(String scheme)` | Allow jarfiles to be opened from URLs with the given scheme, e.g. `"https"`. `file:` and `jar:` are always allowed. A jarfile read from a URL is downloaded in full first, since a zipfile's central directory is at the end of the file. The scheme must be at least two characters, so that it cannot be confused with a Windows drive letter. |
| `Vfs maxBufferedJarRAMSize(int bytes)` | The number of bytes of a jarfile that may be held in RAM before it is spilled to a temporary file. Default 64MB. Only applies to jarfiles that cannot be read in place: a nested jarfile stored deflated, a jarfile downloaded from a URL, and a jarfile read from a stream. |

The configuration methods return `this`, so they can be chained, and are intended to be called before the first call to `open`.

A `Vfs` caches every root it opens, so opening the same path twice returns the same `VfsRoot`, and a jarfile that encloses several nested jarfiles is only read once.

## VfsRoot

One opened directory, jarfile or module. `AutoCloseable`.

| Method | Returns |
| --- | --- |
| `Kind getKind()` | `DIRECTORY`, `ARCHIVE` or `MODULE`. |
| `String getPath()` | The directory path, or the path of the jarfile with `!/` separating each nested jarfile from the one enclosing it, or the module name. Does not include the package root. |
| `URI getURI()`<br>`URL getURL()` | The location of the root. Throws `IllegalStateException` if one cannot be formed, which includes a module that does not know its own location. |
| `File getFile()`<br>`Path getNioPath()` | The directory or jarfile in the filesystem, or null if this root is a module, or a jarfile that was read from a stream or downloaded into RAM rather than to a temporary file. |
| `ModuleReference getModuleReference()` | The module, or null if this root is not a module. |
| `String getPackageRoot()` | The package root within the root, without a trailing `/`, or the empty string if the whole root is the package root. |
| `String getModuleName()` | The module's name for a module, or the `Automatic-Module-Name` manifest entry for a jarfile, or null if there is none. |
| `List<VfsEntry> getEntries()` | Every file under the package root, named relative to it. Unmodifiable, and in a deterministic order: central directory order for a jarfile, and sorted for a directory or a module, neither of which specifies an order of its own. Does not include directories. |
| `VfsEntry getEntry(String name)` | The entry with that name, relative to the package root, or null if there is none. If a jarfile holds more than one entry with the same name, the first is returned, which is the one a classloader would find. |
| `void walk(VfsVisitor visitor)` | Offer every directory and entry to the visitor, which can skip what it does not want. See [VfsVisitor](#vfsvisitor). |
| `FileSystem asFileSystem()` | A read-only `java.nio.file.FileSystem` view of this root. |
| `Vfs getVfs()` | The `Vfs` this root was opened by. |
| `void close()` | Drop this root. Its entries and its `FileSystem` view stop working. |

## VfsEntry

One file within a root.

| Method | Returns |
| --- | --- |
| `String getName()` | The name of the entry relative to the package root, with `/` as the separator and no leading `/`, e.g. `"com/xyz/Widget.class"`. For a multi-release entry the `META-INF/versions/<version>/` prefix is stripped, so the same entry has the same name whichever version was selected. |
| `String getPath()` | The full path, which locates the entry on the machine rather than within its root: a filesystem path for a file in a directory, the jarfile path then `!/` then the entry's name for a jarfile entry, and the module name then `:` then the entry's name for a module resource. |
| `URI getURI()`<br>`URL getURL()` | The location of the entry: a `file:` URI in a directory, a `jar:` URI in a jarfile, and whatever the module names it as for a module resource, which is a `jrt:` URI for a module of the running JDK. |
| `VfsRoot getRoot()` | The root this entry is in. |
| `long getLength()` | The size of the content once decompressed, or -1 if that is not known without reading the entry, which is the case for a module resource. |
| `long getCompressedSize()` | The number of bytes the entry occupies in its root, i.e. its size after compression, or -1 if that is not known. The same as `getLength()` for an entry that is not stored compressed. |
| `long getLastModifiedTimeMillis()` | The last modified time in milliseconds since the epoch, or 0 if the root does not record one, which is the case for a module resource. |
| `Set<PosixFilePermission> getPosixFilePermissions()` | The permissions, or null if the root does not record them -- which is the case for a module resource, a jarfile written without them, and a filesystem that does not support them. |
| `InputStream open()` | The content, as a stream, decompressed on the fly. You own it and must close it. |
| `ReadableByteChannel openChannel()` | The content, as a channel. You own it and must close it. |
| `CloseableByteBuffer read()` | The whole content, as a read-only `ByteBuffer`. You own it and must close it: it may be a memory mapping, or may belong to the module reader that produced it. Throws `OutOfMemoryError` if the entry is larger than 2GB, which is the largest a `ByteBuffer` can be. |
| `byte[] load()` | The whole content, as your own copy, which stays valid after the `Vfs` is closed. |
| `String loadAsString()` | The whole content, decoded as UTF-8. |
| `Path asPath()` | This entry as a `Path` in the root's `asFileSystem()` view. Never null, whatever kind of storage the entry is held in. |
| `Path getNioPath()` | The entry's `Path` in the filesystem, or null if it is not a file this JVM has mounted, which is the case for a jarfile entry and a module resource. |

`VfsEntry` has two further public methods, `getZipEntry()` and `openClassfileReader()`, which return types from the library's internal packages. Those packages are exported only to ClassGraph's own modules, so the methods cannot be called from a module of your own, and they are not covered by the API compatibility guarantees.

`CloseableByteBuffer` is `AutoCloseable`, and `getByteBuffer()` returns the buffer:

```java
try (Vfs vfs = new Vfs()) {
    VfsEntry entry = vfs.open("/path/to/library.jar").getEntry("com/xyz/Widget.class");
    try (CloseableByteBuffer buf = entry.read()) {
        ByteBuffer byteBuffer = buf.getByteBuffer();
        // ...
    }
}
```

## VfsVisitor

`getEntries()` builds a list of every file in the root. When only some of them are wanted, `walk()` is cheaper: it offers each directory before the entries in it, so an unwanted one can be skipped, and for a directory tree a skipped directory is never even listed.

```java
try (Vfs vfs = new Vfs()) {
    vfs.open("/path/to/classes").walk(new VfsVisitor() {
        @Override
        public boolean enterDirectory(String dirName) {
            // Return false to skip this directory
            return !dirName.startsWith("com/xyz/test/");
        }

        @Override
        public boolean visitEntry(VfsEntry entry) {
            System.out.println(entry.getName());
            // Return false to stop the walk early
            return true;
        }
    });
}
```

How much a skipped directory skips differs by root, and the difference matters: a directory tree skips the whole subtree, because not listing it is the entire saving, whereas a jarfile or a module already has its entry list in hand, so only that directory's own entries are skipped and the directories below it are still offered. That is deliberate -- a caller that strips a package root prefix such as `BOOT-INF/classes/` from the names before judging them would otherwise prune `BOOT-INF/` and lose everything under it.

## Lifetime and closing

A `Vfs` owns storage: the open file handles, the memory mappings, and the temporary files that a nested jarfile has to be spilled to when it cannot be read in place. Closing the `Vfs` releases all of them and closes every root it handed out, so a `Vfs` belongs in a try-with-resources block, and no `VfsRoot`, `VfsEntry`, `InputStream` or `ByteBuffer` obtained from it should be allowed to escape that block. The one exception is `entry.load()`, which returns your own copy of the content and stays valid afterwards.

A `VfsRoot` is `AutoCloseable` too, but closing one only drops that root: its entries and its `FileSystem` view stop working, and opening the same path again builds a fresh root. The jarfile behind it stays open, because other roots may be reading the same jarfile. Only the `Vfs` releases storage.

Reading anything after the `Vfs` has been closed throws `IOException` rather than returning wrong bytes.

## Thread safety

A `Vfs` and everything it hands out is safe to use from many threads at once. Two threads that open the same path get the same `VfsRoot`, and only one of them does the work of reading it. This is what lets ClassGraph scan a jarfile in parallel.

That matters more than it might sound, because `java.util.zip.ZipFile` serializes on the instance monitor: every public method takes `synchronized (this)`, and so does every `read` call on the streams it hands out. `classgraph-vfs` never has a cursor to protect -- entries are read through memory-mapped `ByteBuffer` slices with absolute indexing, and the central directory is parsed once into an immutable index -- so entry lookup and entry reads take no locks at all. Entry lookup under `ZipFile` does not merely fail to speed up with more threads, it gets slower; see the measurements in [the classgraph-vfs README](https://github.com/classgraph/classgraph/blob/main/classgraph-vfs/README.md#concurrency).

## What is not reported

`getEntries()` and `walk()` report files, not directories, and skip anything that cannot be read as a file:

* **Directory entries**, i.e. zip entries whose name ends in `/`.
* **Encrypted entries.**
* **Entries stored with a compression method other than stored or deflated**, which are the two the JDK's inflater supports.
* **Entries whose central directory record is inconsistent** -- a compressed or uncompressed size, an offset, or a local header position that falls outside the file.

Open the `Vfs` with `verbose()` to see which entries were skipped and why.
