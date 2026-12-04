The `classgraph-vfs` library is a read-only virtual filesystem. It reads directories, jarfiles and modules through one interface, however they are named, and lets you read what you find as a stream, a channel, a byte array, a string, a `ByteBuffer`, or a `java.nio.file.Path`. It is the storage layer that ClassGraph itself scans through, and it can be used on its own, with no scanning involved. Replace `X.Y.Z` with the latest [release number](https://github.com/classgraph/classgraph/releases):

```xml
<dependency>
    <groupId>io.github.classgraph</groupId>
    <artifactId>classgraph-vfs</artifactId>
    <version>X.Y.Z</version>
</dependency>
```

If you already depend on `classgraph`, you have this library too: `classgraph` depends on `classgraph-classpath`, which depends on `classgraph-vfs`, which depends on `classgraph-base`.

Three classes carry the API: **`Vfs`** opens things, a **`VfsRoot`** is one opened directory, jarfile or module, and a **`VfsEntry`** is one file within it. Three more turn up as you use them: **`VfsSpec`** holds the settings a `Vfs` is constructed with, **`CloseableByteBuffer`** wraps a buffer you have to close, and **`VfsVisitor`** is the callback that `VfsRoot#walk()` takes. Those six types are the API you call. Two more are public only because `java.nio.file` needs them to be: **`VfsFileSystemProvider`**, which `ServiceLoader` instantiates to serve the [`cgvfs:` URL scheme](#the-cgvfs-url-scheme), and **`VfsPath`**, the `Path` of a filesystem view, whose one addition to `Path` is `toCgvfsUri()`.

```java
import io.github.classgraph.vfs.*;

try (Vfs vfs = new Vfs()) {
    VfsRoot root = vfs.open("outer.jar!/lib/inner.jar");
    for (VfsEntry entry : root) {
        System.out.println(entry.getPathFromRoot() + " (" + entry.getLength() + " bytes)");
    }
}
```

## Contents

* [One interface over every kind of storage](#one-interface-over-every-kind-of-storage)
* [Reading through java.nio.file](#reading-through-javaniofile)
* [The cgvfs: URL scheme](#the-cgvfs-url-scheme)
* [Nested jarfiles, package roots and multi-release jarfiles](#nested-jarfiles-package-roots-and-multi-release-jarfiles)
* [Matching entry names](#matching-entry-names)
* [Vfs](#vfs)
* [Custom URL schemes](#custom-url-schemes)
* [VfsRoot](#vfsroot)
* [VfsEntry](#vfsentry)
* [VfsVisitor](#vfsvisitor)
* [Readers](#readers)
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
| A jarfile at an HTTPS address | `vfs.open("https://.../lib.jar")` |
| A jarfile inside another jarfile, to any depth | `vfs.open("outer.jar!/lib/inner.jar")` |
| A package root inside a jarfile | `vfs.open("app.jar!/BOOT-INF/classes")` |
| A module | `vfs.open(moduleReference)` |
| A module, by name | `vfs.openModule("java.logging")` |
| A jarfile arriving on a stream | `vfs.open(inputStream, "name.jar")` |
| A jarfile already in memory | `vfs.open(bytes, "name.jar")` |

Every one of those returns a `VfsRoot`, and every `VfsRoot` lists `VfsEntry` objects: it is `Iterable<VfsEntry>`, so a for-each loop over the root visits them all, and `getEntries()`, `getEntries(prefix)` and `walk()` are there for the cases a for-each loop does not cover. `VfsRoot` is sealed, and the root you get is a `DirRoot`, an `ArchiveRoot` or a `ModuleRoot`, so `instanceof` tells you which one if you care; most code does not need to.

Once you have a `VfsEntry`, there are seven ways to read it, so that you can hand its content to whatever the next piece of code expects without a copy in between:

| Read it as | Method | Notes |
| --- | --- | --- |
| `InputStream` | `entry.open()` | Decompressed on the fly. You own it, and must close it; closing the root or the `Vfs` also closes it. |
| `ReadableByteChannel` | `entry.openChannel()` | Likewise. |
| `ByteBuffer` | `entry.read()` | Returns a `CloseableByteBuffer`, which you must close. Where the entry is stored uncompressed in a file that is memory-mapped, this *is* a slice of the mapping, with no copy; otherwise the content is read into a buffer of its own. |
| `byte[]` | `entry.load()` | Your own copy, so it stays valid after the root and the `Vfs` are closed. |
| `String` | `entry.loadAsString()` | Decoded as UTF-8. |
| `Path` | `entry.asPath()` | A path in the read-only filesystem view of the root, for code that reads through `java.nio.file.Files`. |
| `Path` in the real filesystem | `entry.getNioPath()` | Null unless the entry really is a file this JVM has mounted, i.e. only for a directory root. |

For example, this reads one file out of a jarfile nested inside another jarfile, decodes it, and never writes anything to disk:

```java
try (Vfs vfs = new Vfs()) {
    VfsRoot root = vfs.open("/path/to/outer.jar!/BOOT-INF/lib/inner.jar");
    VfsEntry entry = root.getEntry("META-INF/MANIFEST.MF");
    if (entry != null) {
        System.out.println(entry.loadAsString());
    }
}
```

To read a file whose name you know, without needing its entry, `root.load(name)` gives the same result as `getEntry(name)` followed by `load()`, and returns null where `getEntry` would. It is faster for a directory root, which opens the file without first reading its metadata. For the same reason, it opens a named pipe, and so waits for a writer, as `Files.readAllBytes` does, rather than returning null:

```java
byte[] classfile = root.load("com/xyz/Widget.class");
```

## Reading through java.nio.file

`root.asFileSystem()` returns a read-only `java.nio.file.FileSystem` over any root, so anything that takes a `Path` can read a directory, a jarfile, a nested jarfile, a package root, a module, or a jarfile that exists only in RAM, without knowing which it has:

```java
try (Vfs vfs = new Vfs()) {
    VfsRoot root = vfs.open("/path/to/outer.jar!/BOOT-INF/lib/inner.jar");
    FileSystem fs = root.asFileSystem();
    byte[] classfile = Files.readAllBytes(fs.getPath("/com/xyz/Widget.class"));
    try (Stream<Path> paths = Files.walk(fs.getPath("/"))) {
        paths.filter(Files::isRegularFile).forEach(System.out::println);
    }
}
```

The separator is `/` and the root directory is `/`, whichever kind of root it is a view of. Files are read with `Files.newInputStream`, `Files.newByteChannel`, `FileChannel.open`, `Files.readAllBytes` and `Files.readString`; directories are listed with `Files.newDirectoryStream`, `Files.list` and `Files.walk`. Native directory roots expose live directories, including empty ones, and preserve native link and attribute semantics. Archive and module directories are synthesized from entry names, since their storage need not record every directory. Individual file lookups do not enumerate the whole root. `getPathMatcher` supports both `glob:` and `regex:`; `basic` is the only attribute view.

A module may not record resource lengths. In that case `BasicFileAttributes.size()` counts the content through a bounded stream and caches the successful result on that attribute snapshot; later calls on the same snapshot do not reread it. A new snapshot can require another count. Read failures throw `UncheckedIOException`, as does `Files.size(path)`. `Files.readAttributes(path, String)` reads content only when `size` or `*` is requested, and propagates the `IOException` itself.

Everything that would write -- `Files.delete`, `Files.write`, `Files.copy`, `Files.move`, `Files.createDirectory`, `Files.newOutputStream`, `setTimes`, and `newByteChannel` with a write option -- throws `ReadOnlyFileSystemException`. `READ` is the only open option the filesystem accepts; any other, including `LinkOption.NOFOLLOW_LINKS`, throws `UnsupportedOperationException`, as does passing a `FileAttribute` to `newByteChannel`. `NOFOLLOW_LINKS` is rejected rather than ignored because a directory root resolves symlinks as it walks, so the option cannot be honored, and silently accepting it would follow a link the caller asked not to follow. The JDK's own zipfs rejects it the same way. A `FileChannel` from `FileChannel.open` is read-only in the same sense, and its `map()` and file locking methods throw `UnsupportedOperationException`: an entry of an archive has no region of a file of its own that could be mapped or locked, since it is usually stored compressed.

`root.asFileSystem()` returns the same view every time, until that view is closed. `fs.close()` closes the view and its own open streams, channels and directory streams, leaving the borrowed root and the `Vfs` open and readable. The next `root.asFileSystem()` hands out a fresh view. Closing the root, or the `Vfs` that opened it, also closes every view and its handles: `isOpen()` returns false, access through the filesystem throws `ClosedFileSystemException`, and `asFileSystem()` and `entry.asPath()` cannot supply another view. Closing a borrowed view does not release the root's shared backing storage, mappings or temporary files; close the root or its `Vfs` to release those. A filesystem created by `FileSystems.newFileSystem`, for a `cgvfs:` URI or for a directory, instead owns the `Vfs` behind it, and closes that `Vfs` too -- see [the cgvfs: URL scheme](#the-cgvfs-url-scheme).

A view can itself be a source filesystem: `wrapper.open(root.asFileSystem().getPath("/"))` wraps its root directory, and the resulting view can be wrapped again. The source view is borrowed and must stay open while the wrapper is used. Closing the wrapper does not close the source. Separate filesystem instances have separate cache identities even when their paths have equal URIs; repeated opens of the same path within one instance still reuse a root.

The JDK ships a zip filesystem provider, and it is the right tool when you have a jarfile you can name as a `Path`. It cannot open a module, and it cannot open a jarfile that was never written to disk. It also cannot name a nested jarfile: given `jar:file:/path/to/outer.jar!/BOOT-INF/lib/inner.jar` it keeps only the part before the first `!/`, and silently opens `outer.jar` instead, so the entries of `inner.jar` are not there. There is a [benchmark against zipfs](https://github.com/classgraph/classgraph/blob/main/classgraph-vfs/README.md#benchmark-against-zipfs) in the README, over two 5120-entry archives, one stored (5.0GB) and one deflated (2.6GB).

## The cgvfs: URL scheme

`classgraph-vfs` registers a `java.nio.file.spi.FileSystemProvider` for the `cgvfs:` scheme, so anything that can name a filesystem by URI can name one of these. Registration happens through `ServiceLoader`, so putting the jar on the classpath or the module path is all that is needed:

```java
try (FileSystem fs = FileSystems.newFileSystem(
        URI.create("cgvfs:/path/to/outer.jar!/BOOT-INF/lib/inner.jar"), Map.of())) {
    byte[] classfile = Files.readAllBytes(fs.getPath("/com/xyz/Widget.class"));
}
```

Everything after `cgvfs:` is a path in the syntax `Vfs.open(String)` takes, so all of these work:

| URI | Names |
| --- | --- |
| `cgvfs:/path/to/app.jar` | a jarfile |
| `cgvfs:file:/path/to/app.jar` | the same jarfile -- the inner scheme is optional |
| `cgvfs:/path/to/classes` | a directory |
| `cgvfs:/path/to/outer.jar!/lib/inner.jar` | a jarfile nested inside another jarfile |
| `cgvfs:/path/to/app.jar!/BOOT-INF/classes` | a package root within a jarfile |
| `cgvfs:jrt:/java.logging` | a module of the boot layer |
| `cgvfs:https://example.com/app.jar` | a jarfile at a URL |

The percent encoding of a `cgvfs:` URI is never decoded more than once. The path of the root is decoded by a rule that leaves `%2F` and `%5C` as they are written, so that decoding never adds a separator that was not in the path; a path written with a `file:` or `jar:` scheme is decoded by the same rule. A URL with any other scheme, such as `https:`, is kept exactly as it is written up to its first `!/`, since that is the URL that is fetched, and only the rest is decoded. In a path within the filesystem, `%5C` is decoded to a backslash, which is an ordinary character of a name there, and `%2F` is kept as it is written.

Which of `newFileSystem` and `getPath` you call decides whether the last `!/` section is opened as a filesystem of its own or read as a path within the enclosing one, the same way a `jar:` URI works for zipfs. `FileSystems.newFileSystem(uri, env)` opens the whole path as a filesystem; `Paths.get(uri)` reads the last `!/` section against the longest prefix that already has a filesystem open, so with the filesystem above open, `cgvfs:/path/to/outer.jar!/lib/inner.jar!/com/xyz/Widget.class` is a path *inside* `inner.jar`, not inside `outer.jar`.

One filesystem created from a URI is open at a path at a time: a second `newFileSystem(uri, env)` at the same path throws `FileSystemAlreadyExistsException`, without opening anything, until the first is closed, and `FileSystems.getFileSystem(uri)` finds the open one or throws `FileSystemNotFoundException`. A filesystem created this way owns the `Vfs` behind it, so closing it releases everything that `Vfs` took.

Installing the scheme changes one thing outside it. `FileSystems.newFileSystem(path)` tries each installed provider in turn and takes the first that does not decline the path, in an order that is not defined: with `classgraph-vfs` on the module path, this provider is tried before the JDK's zipfs. So this provider accepts only a *directory*, which no built-in provider reads as a filesystem, and declines every other path with `UnsupportedOperationException` so that the search carries on. A jarfile still goes to zipfs, and so does a path where `Map.of("create", "true")` asks zipfs to create a zipfile. A directory gets a `cgvfs:` filesystem where that call would otherwise throw `ProviderNotFoundException`. That filesystem owns the `Vfs` it created, so closing it releases what reading through it took. Each such call returns a new filesystem, independent of any other open at the same directory, and `FileSystems.getFileSystem(uri)` and `Paths.get(uri)` do not find it, just as they do not find a filesystem that zipfs creates from a `Path`. To open an archive through this provider, call `vfs.open(path).asFileSystem()`, or name it with a `cgvfs:` URI.

Two options can be passed in the `env` map: `"vfsSpec"`, a `VfsSpec` configuring the `Vfs` that will be created, which copies it when the filesystem is created, and `"layer"`, a `ModuleLayer` to resolve a `cgvfs:jrt:/...` module name against instead of the boot layer. Only one module of a given name can be open through `newFileSystem` at a time, whatever its layer; to read two at once, open each with `vfs.openModule(name, layer).asFileSystem()`.

`VfsPath.toCgvfsUri()` writes a path back out as a `cgvfs:` URI, and throws `FileSystemNotFoundException` if the scheme is not installed in this JVM, rather than handing back a URI that nothing could resolve. `Paths.get` gives back an equal path from that URI only while the filesystem is open, and only if it was created by `FileSystems.newFileSystem(uri, env)`, since no other filesystem is registered under its path. `ServiceLoader` only finds the provider if `classgraph-vfs` is loaded by the system class loader, so the scheme is silently absent inside a servlet container, a Spring Boot fat jar or an OSGi bundle, which load it in a child loader. `Path.toUri()` is unchanged, and still returns the `file:`, `jar:` or `jrt:` URI of the underlying storage, which names the same bytes to code that has never heard of ClassGraph.

## Nested jarfiles, package roots and multi-release jarfiles

A jarfile inside another jarfile is named by separating the two with `!/`, to any depth:

```java
VfsRoot inner = vfs.open("outer.jar!/lib/inner.jar!/lib/innermost.jar");
```

A nested jarfile that is stored uncompressed is read in place, with no copy. One that is stored deflated is inflated into RAM, or spilled to a temporary file if it exceeds the maximum buffered jar RAM size (64MB by default); any such file is deleted when the root that extracted it is closed, and no later than when the `Vfs` is closed. If that delete fails, as can happen on Windows while something still has the file mapped, deleting it is tried again when the JVM exits. All the deflated jarfiles nested within one jarfile, at any depth, may inflate to at most 100 times the length of that outermost jarfile together, or 256MB if that is more, so that a small crafted jarfile cannot fill the heap or the temporary directory; opening a nested jarfile that would inflate past that limit throws `IOException`, and closing a nested jarfile's root gives its share back. A real nested jarfile holds content that is already compressed, and inflates to far less. Construct the `Vfs` with nested jars disabled if `!/` should only ever mean a package root.

A `jar:` or `jar:file:` prefix is accepted, but is not needed and changes nothing: `/path/outer.jar!/lib/inner.jar`, `file:/path/outer.jar!/lib/inner.jar` and `jar:file:/path/outer.jar!/lib/inner.jar` all open the same nested jarfile. Which `!` separates the levels is not decided by the prefix, because it cannot be: `!` is a legal filename character on every platform, `JarURLConnection` splits a `jar:` URL at its first `!/`, and a plain path has no way to escape a literal one (in a URL, `%21` stands for `!`, which is how the `jar:` URLs and URIs that ClassGraph returns spell a directory name that ends in `!`), so `/dir!/x.jar` is genuinely ambiguous between a jarfile `x.jar` in a directory named `dir!` and an entry `x.jar` inside a jarfile named `dir`. It is decided by looking at the storage instead: each `!` is tried in turn, and the first one whose preceding path names an existing file is the separator, since the outermost jarfile has to exist to be read at all. A jarfile that is not on the local filesystem cannot be checked that way, since the check stats the local filesystem. The storage is therefore asked first, and only if no `!` is preceded by an existing file, and nothing local answers to the whole path either, is a path that still has a URL scheme once `jar:` and `file:` have been stripped -- a network scheme, or a custom one -- read as a URL, with the first `!` taken to be the separator.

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

For a **multi-release** jarfile, only the newest version of each entry that the running JVM can use is reported, and the `META-INF/versions/<version>/` prefix is stripped from the name -- so `getEntry("com/xyz/Widget.class")` returns the right version of the class for this JVM, and `META-INF/versions/` never appears in an entry name. Construct the `Vfs` with `new VfsSpec().disableMultiReleaseVersions()` to see every version, under the name it is stored under, instead.

## Matching entry names

A jarfile or a module image matches the name passed to `getEntry(name)` and `load(name)` exactly, including the case of every character, on every operating system, since each carries its own namespace.

A directory root, and a module exploded into a directory, find a file the way the filesystem does. Linux matches case, so there the name must match exactly too. Windows and macOS (by default) ignore case, so asking for `com/xyz/widget.txt` finds a file stored as `Com/Xyz/Widget.txt`. Such a filesystem cannot hold two names in one directory that differ only in case, so the name can only find that one file. The entry is named by the name you asked for, so its `getPathFromRoot()` is `com/xyz/widget.txt`, which differs in case from the name the file is stored under, and from the name that a walk or `getEntries()` reports for the same file.

When the case should be ignored instead, ask for that:

```java
// Finds "Com/Xyz/Widget.txt" too
VfsEntry entry = root.getEntryCaseInsensitive("com/xyz/widget.txt");

// Every entry whose name matches when case is ignored
List<VfsEntry> entries = root.getEntriesCaseInsensitive("com/xyz/widget.txt");
```

A root can hold more than one entry whose names differ only in case -- a zipfile is free to store both `META-INF/MANIFEST.MF` and `meta-inf/manifest.mf`, and a case-sensitive filesystem is free to hold both as files -- which is why the second one exists. `getEntryCaseInsensitive` returns the entry that `getEntry` finds if there is one, and otherwise the first of them in the order `getEntries()` reports. Both find an entry whose name differs in case in every kind of root. `getEntriesCaseInsensitive` returns entries named the way they are stored, and so does `getEntryCaseInsensitive` when it falls back to ignoring case. Only the directories on the way to the name are listed, so neither costs much more than an exact lookup does.

## Vfs

A `Vfs` opens things, and owns every root it opens; each root owns the file handles, memory mappings and temporary files that back it. Closing the `Vfs` closes every root, so it is `AutoCloseable`, and belongs in a try-with-resources block.

A directory or jarfile is opened once however it is named, so the same `VfsRoot` comes back for a plain path, for the `file:` or `jar:` URL of the same thing, for a path that reaches it through a symlink, and, on Windows, for a path written with backslashes rather than forward slashes, or one that names a directory by its 8.3 short name. A root names itself at the canonical path, so `getPath()` is not always the path you opened it by. A directory is not listed when it is opened, only checked to be a directory: one that the process may not list still opens, and its files can be read by name, while `getEntries()` and `walk()` throw `IOException`. A relative path is resolved against the current directory. A `..` segment in the part of a path that names a file on disk is resolved by the filesystem, as it is when the JVM opens the same path, so it can climb out of the current directory, and after a symlinked directory it names the parent of the directory the symlink points at.

| Method | Effect |
| --- | --- |
| `VfsRoot open(String path)` | Open a directory or jarfile named by a path, which may contain `!/` sections and may be a URL. Throws `IOException` if it could not be opened or read. |
| `VfsRoot open(File file)` | Open a directory or jarfile named by a `File`. |
| `VfsRoot open(Path path)` | Open a directory or jarfile named by a `Path`, in any filesystem provider, not only the default one. |
| `VfsRoot openRealPath(Path realPath)` | Open a directory or jarfile at a path you have already resolved with `Path#toRealPath()`, so that the `Vfs` does not resolve it again. Otherwise the same as `open(Path)`: a path that reaches an open directory or jarfile by another route still returns the root that is open. The root reports itself at the path as given, so pass a path that is not real only if that is the path you want reported. |
| `VfsRoot open(URI uri)`<br>`VfsRoot open(URL url)` | Open a directory or jarfile named by a `URI` or `URL`. Any scheme the JVM has a handler for works, unless it was denied with [`denyURLScheme()`](#options). |
| `VfsRoot open(ModuleReference ref)` | Open a module. |
| `VfsRoot openModule(String name)`<br>`VfsRoot openModule(String name, ModuleLayer layer)` | Open a module by name, in the boot layer or in a given `ModuleLayer`. The layer's own modules are searched first, then the modules of its parent layers depth-first, as `Configuration#findModule` searches them, so the module found is the one the JVM resolves that name to in that layer. Throws `NoSuchFileException` if no reachable layer has a module with that name. |
| `VfsRoot open(InputStream in, String name)` | Read a jarfile from a stream. The stream is read in full, into RAM or a temporary file. |
| `VfsRoot open(byte[] bytes, String name)` | Read a jarfile you already hold in memory. |
| `Iterator<VfsRoot> iterator()` | The roots this `Vfs` has cached, sorted by path. A snapshot, so a root opened or evicted by another thread afterward does not change what it reports. |
| `void evict(VfsRoot root)` | Drop a root from this `Vfs`'s lookup cache, so the next `open()` of the same path builds a new root. The evicted root remains owned by the `Vfs` and readable until closed; eviction does not release its resources or ownership registration. Close the root to release those. Evicting a root that is not cached does nothing. |
| `void close()` | Close every root this `Vfs` opened, releasing every file handle and memory mapping and deleting every temporary file. Every root stops working at that moment. Throws no exception: a resource that cannot be released is logged instead. An `Error`, such as `OutOfMemoryError`, is not caught. |
| `boolean isClosed()` | Whether this `Vfs` has been closed. |
| `VfsSpec getVfsSpec()` | The settings this `Vfs` reads storage with: the [`VfsSpec`](#options) it was constructed with, or the default settings if it was constructed without one. This is the copy the constructor took, not the object that was passed in, and its settings cannot be changed: each setter throws `IllegalStateException`. |

### Options

How storage is read is set by a `VfsSpec`, which the `Vfs` constructor takes. Each setting is changed by a method that returns the same `VfsSpec`, so the ones that differ from the default can be chained onto the constructor call and the rest left alone. `new Vfs()` uses the default of every setting.

```java
try (Vfs vfs = new Vfs(new VfsSpec().denyURLScheme("https").setMaxBufferedJarRAMSize(65536))) {
    // ...
}
```

| Setting | Getter | Default | Effect |
| --- | --- | --- | --- |
| `VfsSpec enableNestedJars()`<br>`VfsSpec disableNestedJars()` | `boolean isNestedJarsEnabled()` | enabled | Whether `!/` in a path may name a jarfile within a jarfile, rather than only a package root within a jarfile. |
| `VfsSpec enableMultiReleaseVersions()`<br>`VfsSpec disableMultiReleaseVersions()` | `boolean isMultiReleaseVersionsEnabled()` | enabled | Whether to resolve the `META-INF/versions/<N>/` entries of a multi-release jarfile, serving each entry under its unversioned path, using the highest version that is less than or equal to the version of the running JVM -- the same choice the JVM itself makes. Disable this to see the jarfile's entries exactly as they are stored, with every version reported separately under its own `META-INF/versions/<N>/` path. |
| `VfsSpec denyURLScheme(String scheme)`<br>`VfsSpec allowURLScheme(String scheme)` | `Set<String> getDeniedURLSchemes()`, sorted by scheme name | none denied | A URL scheme a jarfile or directory may **not** be opened from, e.g. `"https"`. Every scheme the JVM has a handler for is opened unless it is named here -- see [custom URL schemes](#custom-url-schemes). Call `denyURLScheme()` once per scheme; `allowURLScheme()` takes one back off the list. A `Path` is checked by the scheme of its URI. A jarfile read from a URL is downloaded in full first, since a zipfile's central directory is at the end of the file. A scheme must be at least two characters, so that it cannot be confused with a Windows drive letter. |
| `VfsSpec setMaxBufferedJarRAMSize(int size)` | `int getMaxBufferedJarRAMSize()` | 64MB | The number of bytes of a jarfile that may be held in RAM before it is spilled to a temporary file. Only applies to jarfiles that cannot be read in place: a nested jarfile stored deflated, a jarfile downloaded from a URL, and a jarfile read from a stream. A value above `Integer.MAX_VALUE - 8`, the largest array some JVMs can allocate, has the same effect as `Integer.MAX_VALUE - 8`, though the getter still returns the value that was set. |
| `VfsSpec setMaxEntryDecompressionSize(long size)` | `long getMaxEntryDecompressionSize()` | 64 MiB | The maximum number of decompressed bytes that may be read from a single compressed (deflated) archive entry; pass `Long.MAX_VALUE` to disable the limit. Reading a deflated entry that decompresses past this limit throws `IOException`. Applies to compressed entries inside jarfiles and zipfiles (including entries inside nested jarfiles), based on actual decompressed bytes rather than the zip header's declared size. Does not apply to uncompressed (stored) entries, to nested jarfiles opened as archives (which have their own cumulative inflation budget), or to manifest parsing. |
| `VfsSpec setOpenWaitTimeout(Duration timeout)` | `Duration getOpenWaitTimeout()` | zero (wait indefinitely) | How long a thread waits for another thread that is already opening the same directory or jarfile, counting only time in which no thread reading through the `Vfs` made progress. Progress is bytes read while a jarfile is downloaded from a URL or a deflated nested jarfile is read into memory, bytes written while either is written to a temporary file, and each entry listed in a directory; reading a local jarfile reports no progress. A pause of the whole JVM, for example at a breakpoint that suspends all threads, counts as at most one tenth of the timeout or one second, whichever is shorter. When the time runs out, the waiting `open` throws `IOException`; the other thread is not stopped, and if it finishes, a later open of the same path gets its root. Zero, a negative value, or a value too long to express in nanoseconds waits indefinitely. A ClassGraph scan sets this to its worker timeout. |

`VfsSpec.DEFAULT_ENABLE_NESTED_JARS`, `VfsSpec.DEFAULT_ENABLE_MULTI_RELEASE_VERSIONS`, `VfsSpec.DEFAULT_MAX_BUFFERED_JAR_RAM_SIZE` and `VfsSpec.DEFAULT_MAX_ENTRY_DECOMPRESSION_SIZE` name the defaults. An invalid URL scheme, a negative `maxBufferedJarRAMSize`, or a non-positive `maxEntryDecompressionSize` throws `IllegalArgumentException`.

The `Vfs` constructor copies the `VfsSpec` it is given, so that everything the `Vfs` opens is read with the same settings. A setting changed afterward applies only to a `Vfs` constructed afterward. The copy, which `getVfsSpec()` returns, cannot be changed: each setter on it throws `IllegalStateException`, including `allowURLScheme()` for a scheme that is not denied. `VfsSpec copy()` returns a copy that can be changed, even when it is called on the copy a `Vfs` holds, so `new Vfs(vfs.getVfsSpec().copy().disableNestedJars())` constructs a `Vfs` that differs from another in one setting. Changing a setting is safe from any thread, since every setting is held in a volatile field, but a `Vfs` constructed while another thread is changing settings may copy some of the changes and not others.

| Diagnostics | Effect |
| --- | --- |
| `Vfs verbose()` | Log what is read to the `io.github.classgraph.ClassGraph` logger, at `INFO` level, when the `Vfs` is closed. For diagnosis only; not a stable output format. Returns `this`, so it can be chained onto the constructor: `try (Vfs vfs = new Vfs().verbose())`. Throws `IllegalStateException` after the `Vfs` has been closed. |
| `VfsRoot open(String path, LogNode log)`<br>`void close(LogNode log)`<br>`void VfsRoot#walk(VfsVisitor visitor, LogNode log)` | The same operations, logging into a log tree of your own rather than into the one `verbose()` turns on. `LogNode` is in `io.github.classgraph.base`; create a tree with `new LogNode()`, or with `new LogNode(true)` to also write out each entry as soon as it is added, add a child node with `log.log(String)`, and print the tree with `flush()`. Pass null to log nothing. |

A `Vfs` caches every root it opens, so opening the same path twice returns the same `VfsRoot`, and a jarfile that encloses several nested jarfiles is only read once. A `Vfs` is `Iterable<VfsRoot>`, just as a `VfsRoot` is `Iterable<VfsEntry>`, so a for-each loop over it visits the roots that are currently open:

```java
for (VfsRoot root : vfs) {
    System.out.println(root.getPath());
}
```

Each root is reported once, however many paths it was opened by, and a root that was read from a stream or a byte array rather than opened from a path is not among them, since it is not cached. `vfs.evict(root)` takes a root out of the cache, so that it is no longer among them either.

## Custom URL schemes

A path handed to `vfs.open(String)` that starts with a URL scheme is opened as a URL, and a `Vfs` opens whatever the JVM can open. A scheme cannot be told from a filename by syntax alone -- `:` is a legal filename character on every platform but Windows, and a relative path need not begin with a `/`, so the relative path `foo:bar` is spelled exactly like a URL whose scheme is `foo` -- so the filesystem is asked first: if something local answers to the outermost element of the path, the path names that file or directory, and only if nothing does is it read as a URL. There is nothing to register with ClassGraph: a scheme is openable because the JDK ships a handler for it, or because the application registered one through one of the two JDK service provider interfaces below.

| Registered as | Registered by | How the `Vfs` reads it |
| --- | --- | --- |
| `java.net.URLStreamHandler` | `URL.setURLStreamHandlerFactory(factory)`, a `java.net.spi.URLStreamHandlerProvider` on the module path or in `META-INF/services`, or the `java.protocol.handler.pkgs` system property | The jarfile is downloaded in full through the handler's `URLConnection`, into RAM or a temporary file |
| `java.nio.file.spi.FileSystemProvider` | A provider on the module path or in `META-INF/services` | `Path.of(uri)` resolves through the provider; a directory is opened as a directory, and a jarfile is read in place, with no copy |

A `FileSystemProvider` wins where both are registered for a scheme: reading in place beats downloading. It is tried first, and a `FileSystemNotFoundException` from it is what falls back to the download. The two exceptions are `http` and `https`, which are always downloaded, since a URL at either is remote by definition. This is why a classpath URL on a custom filesystem such as [Jimfs](https://github.com/google/jimfs) is read with a `FileChannel` rather than fetched.

A URL at any other scheme that is not denied (see below) is first looked up with `Path.of(uri)`. If that names a directory, the URL is opened as a directory. If it names anything else, or throws `FileSystemNotFoundException` or `IllegalArgumentException`, the URL is opened as a jarfile, as described above.

The JDK ships handlers for `file`, `jar`, `http`, `https`, `ftp`, `mailto`, `jrt` and `jmod` (measured on JDK 17 and JDK 26), and installed `FileSystemProvider`s for `file`, `jar` and `jrt`. So opening `s3://bucket/lib.jar` works exactly when something in the application has registered an `s3` handler or filesystem provider, and fails with the JVM's own report otherwise:

```
java.io.IOException: Could not open s3://bucket/lib.jar :
    java.io.IOException: Could not parse URL (java.net.MalformedURLException: unknown protocol: s3): s3://bucket/lib.jar
```

To keep a jarfile or directory from being opened over a scheme, name it:

```java
new Vfs(new VfsSpec().denyURLScheme("https"))
```

A `Vfs` denies nothing by default. [`ClassGraph`](https://github.com/classgraph/classgraph/wiki/ClassGraph-Constructor-API) and [`ClasspathFinder`](https://github.com/classgraph/classgraph/wiki/Classpath-API) construct theirs with `http`, `https`, `ftp` and `mailto` denied, because a classpath is not always something the caller wrote, and the handlers for those four connect over a network on any JVM (`mailto` connects to a mail server, though it cannot fetch a jarfile). `allowURLScheme(String)` takes a scheme back off that list.

An `http` or `https` redirect is followed, including one from `http` to `https`, up to 20 times. A redirect to any other scheme, from `https` to `http`, or to a denied scheme is refused, so allowing `http` alone does not let a server redirect the download to `https`.

The list is a deny list rather than an allow list because there is no way to build the allow list: the JDK offers no way to enumerate the registered schemes. `URL`'s handler table is private, and `setAccessible` on it throws `InaccessibleObjectException`, since `java.base` does not open `java.net`; `ServiceLoader<URLStreamHandlerProvider>` sees only the providers declared in service files, so it misses every handler installed by `URL.setURLStreamHandlerFactory`; and the `URLConnection` a handler returns does not say who registered it, because a custom handler that delegates to `file:` returns the JDK's own `sun.net.www.protocol.file.FileURLConnection`. Requiring each scheme to be allowed would therefore have meant every application that installs a handler also naming it here, to no benefit -- installing the handler is already the statement that those URLs are meant to be read.

A `Path` is checked too, by the scheme of its URI, so a `Path` in a filesystem whose provider serves a denied scheme is refused. A `Path` in a zipfile mounted as a filesystem has a `jar:` URI, so what is checked for it is the scheme of the filesystem that holds the zipfile; a zipfile on the local disk is never refused.

To sidestep URL handlers, open a `Path` instead: `vfs.open(Path)` reads through whatever filesystem the `Path` belongs to, rather than through a `URLStreamHandler`.

```java
try (FileSystem fs = FileSystems.newFileSystem(URI.create("s3://bucket"), Map.of());
        Vfs vfs = new Vfs()) {
    VfsRoot root = vfs.open(fs.getPath("/lib/library.jar"));
    System.out.println(root.getEntries().size() + " entries");
}
```

## VfsRoot

One opened directory, jarfile or module: a `DirRoot`, an `ArchiveRoot` or a `ModuleRoot`, which are the only three subclasses `VfsRoot` permits, so `instanceof` is how code that cares tells them apart. A root is `AutoCloseable`, but rarely needs closing by hand, since closing the `Vfs` closes every root it opened; close one early when a long-lived `Vfs` is done with that root and wants what it holds released now -- see [Lifetime and closing](#lifetime-and-closing).

| Method | Returns |
| --- | --- |
| `String getPath()` | The directory path, or the path of the jarfile with `!/` separating each nested jarfile from the one enclosing it, or the module name. Does not include the package root. A directory or jarfile is named by its canonical path, so this is not always the path the root was opened by. |
| `String getLastSegment()` | The last segment of `getPath()`: the jarfile's filename, the directory's name, or the module name. This is the shortest name that identifies the root to a person, and it is not unique. For a jarfile nested within another jarfile it is the *innermost* jarfile, so the last segment of `/a/outer.jar!/BOOT-INF/lib/inner.jar` is `inner.jar`, not `outer.jar`. This is deliberately not the rule that accept and reject criteria are matched under, which name a path inside a jarfile by the jarfile itself. For a root opened at a package root it names the jarfile or directory that contains the package root, since the package root is not part of `getPath()`. |
| `URI getURI()`<br>`URL getURL()` | The location of the root. Throws `IllegalStateException` if one cannot be formed, which includes a module that does not know its own location. |
| `URI resolveURI(String pathWithinRoot)` | The location of a path within the root: a `file:` URI in a directory, a `jar:` URI in a jarfile, and whatever the module names it as for a module, which is a `jrt:` URI for a module of the running JDK. The path is percent-encoded here, so pass it in unencoded, exactly as `VfsEntry#getRawPathFromRoot()` reports it. This is what `VfsEntry#getURI()` is built on, and is offered separately from it so that a path can be named by URI without an entry first being looked up: a directory, a package root, or a name that may not be there at all. For a directory or a jarfile the URI is formed from the path alone and names it whether or not anything is stored there; a module is the exception, since only the module itself can say how it names something, and it will only name a resource it really contains. Throws `IllegalStateException` if a URI could not be formed. |
| `File getFile()`<br>`Path getNioPath()` | The directory, jarfile or module in the filesystem. For a jarfile nested within another jarfile, the outermost jarfile. For a jarfile read from a stream or downloaded from a URL, the temporary file it was spilled to if it was too large for RAM, which is deleted when the root is closed. Null for a module of the running JDK, and for a stream or URL jarfile held in RAM. `getFile()` is also null for a path in a filesystem other than the default one. |
| `ModuleReference getModuleReference()` | The module, or null if this root is not a module. |
| `String getPackageRoot()` | The package root within the root, without a trailing `/`, or the empty string if the whole root is the package root. |
| `VfsRoot getContainerRoot()` | This root with its package root removed, so that the rest of the container it was opened within can be reached. For a Spring Boot application's `app.jar!/BOOT-INF/classes` that is the whole of `app.jar`, including the `BOOT-INF/lib/` directory of jarfiles the application depends on, which lies outside the package root and is therefore invisible from this root. Returns this root itself if it was not opened at a package root, which is always the case for a directory and for a module. `ArchiveRoot` overrides it to return an `ArchiveRoot`; for a package root within a jarfile that is itself nested within another jarfile, that is the root of the nested jarfile, not of the jarfile that encloses it. Throws `IOException` if this root, or the `Vfs` that opened it, has been closed. |
| `String getModuleName()` | The module's name for a module, or the `Automatic-Module-Name` manifest entry for a jarfile or a directory, or null if there is none. A directory is read the same way a jarfile is, so a jarfile exploded into a directory declares the module name that the jarfile it was exploded from declares. No name is derived from the name of the jarfile or the directory: that derivation is the module system's, and applies only to a jarfile placed on the module path. |
| `Map<String, String> getManifest()` | The main section of the root's `META-INF/MANIFEST.MF`, keyed case-insensitively by attribute name, or null if the root has no manifest file. Unmodifiable, read on first use and cached. A manifest is really only meaningful for a jarfile, but it is read the same way for a directory and for a module, so an exploded jarfile is described by its manifest just as the jarfile it was exploded from is. A root opened at a package root reports the manifest of the container it was opened within, since that is the one that describes the jarfile as a whole. A jarfile written by a tool that lower-cased its entry names still has a manifest, and it is found: the canonical name is looked for first, and then the same name with the case of both ignored. A module is the one exception, because searching one that way means listing the whole module, and a module of the running JDK carries no manifest at all. |
| `String getManifestEntry(String key)` | The value of one manifest attribute, e.g. `"Class-Path"`, or null if the root has no manifest file or its manifest does not declare that attribute. Attribute names are case insensitive. |
| `List<VfsEntry> getEntries()` | Every file under the package root, named relative to it, which is what iterating the root itself gives. Unmodifiable, and in a deterministic order: a jarfile's entries come back in the order its central directory holds them, which is the order they were written in, and of two entries with the same name only the one `getEntry` would return is listed; a module's sorted by name; and a directory tree's from the top down, each directory's own files before its subdirectories, with the children of a directory sorted by name. Does not include directories. |
| `List<VfsEntry> getEntries(String pathPrefix)` | The entries whose name starts with the prefix, in the same order and leaving out the same entries as `getEntries()`. A prefix ending in `/` names a directory, and everything beneath it is returned, however deeply nested; the empty string matches every entry. For a directory tree only the directories that could hold a match are listed, so listing `"BOOT-INF/lib/"` costs far less than listing the whole tree. |
| `boolean hasEntries(String pathPrefix)` | Whether the root holds any entry whose name starts with the prefix, which is what `!getEntries(pathPrefix).isEmpty()` asks, but stopping at the first match rather than listing them all. A directory is not itself an entry, so a prefix that names an empty directory is not found; the empty string reports whether the root holds any entry at all. |
| `VfsEntry getEntry(String name)` | The entry with that name, relative to the package root, or null if there is no entry with that name. A file the process cannot read is still returned, and reading it throws `IOException`. A directory root remembers the entries it has listed or looked up, so an entry it returns may name a file deleted since, and reading that throws `IOException` too. A jarfile or module image [matches the name exactly](#matching-entry-names), including the case of every character; a directory root matches it as the filesystem does, so on Windows and macOS a name of any case finds the file, and the entry is named as asked. If a jarfile holds more than one entry with the same name, the last one in its central directory that is stored under exactly that name is returned, which is the one a classloader would find. An entry whose name only becomes that name once it is cleaned up, as with `./a.txt` or `/a.txt`, or that takes the name from its Unicode path extra field, is returned only if no entry is stored under the name exactly. Null does not say which reason applies: for a directory, the name may not exist, may name a directory rather than a file, or may point outside the root once `..` sections are resolved; for a jarfile or module, it may not exist, or may be one of the entries [that are not reported](#what-is-not-reported). Test for the file directly if the difference matters. |
| `byte[] load(String name)` | The content of the entry `getEntry(name)` would return, or null where it returns null. Faster for a directory root, which opens the file without first reading its metadata, so a named pipe is opened, and waits for a writer, rather than giving null. Throws `IOException` if the file cannot be read. |
| `VfsEntry getEntryCaseInsensitive(String name)` | The entry `getEntry(name)` returns if there is one, and otherwise the first entry whose name matches when the case of both is ignored, in the order `getEntries()` reports them, or null for the same reasons `getEntry()` returns null. Ignores the case on every operating system and for every kind of root. |
| `List<VfsEntry> getEntriesCaseInsensitive(String name)` | Every entry whose name matches when the case of both is ignored, in the order `getEntries()` reports them. Unmodifiable. A root can hold several: a zipfile is free to store both `META-INF/MANIFEST.MF` and `meta-inf/manifest.mf`, and a case-sensitive filesystem is free to hold both as files. |
| `void walk(VfsVisitor visitor)` | Offer every directory and entry to the visitor, which can skip what it does not want. See [VfsVisitor](#vfsvisitor). |
| `FileSystem asFileSystem()` | A read-only `java.nio.file.FileSystem` view of this root. The same view every time, until it is closed. The view and the root do not close each other: closing the view leaves the root open, and closing the root makes every view of it report itself closed. Throws `ClosedFileSystemException` once this root, or the `Vfs` that opened it, has been closed. See [Reading through java.nio.file](#reading-through-javaniofile). |
| `Vfs getVfs()` | The `Vfs` this root was opened by. |
| `void close()` | Close this root: release what it owns -- its file handle, memory mapping and temporary file, if it has them -- and take it out of the `Vfs`'s cache, so that opening the same path again opens a fresh root. Every root opened within this one, i.e. the root of a jarfile nested within its jarfile or a package root view of it, is closed with it, innermost first. The `Vfs` and every other root stay open. Reading through a closed root, or through a `VfsEntry` or `FileSystem` view of it, throws `IOException` or `ClosedFileSystemException`. Closing a closed root does nothing, and this throws no exception: a resource that cannot be released is logged instead. An `Error`, such as `OutOfMemoryError`, is not caught. |
| `boolean isClosed()` | Whether this root has been closed, by its own `close()` or by the `Vfs`'s. |

## VfsEntry

One file within a root. `VfsEntry` is sealed, and its subclasses are not public, so it cannot be subclassed, and an entry is read only through the methods below, whatever kind of root it is in.

| Method | Returns |
| --- | --- |
| `String getPathFromRoot()` | The path of the entry relative to the package root, with `/` as the separator and no leading `/`, e.g. `"com/xyz/Widget.class"`. For a multi-release entry the `META-INF/versions/<version>/` prefix is stripped, so the same entry has the same path whichever version was selected. This is a whole path rather than a leafname, which is why it is not called `getName()`: `File#getName()` returns only the last segment, and `getLastSegment()` is the method that corresponds to that. |
| `String getLastSegment()` | The part of `getPathFromRoot()` after the last `/`, e.g. `"Widget.class"` for `"com/xyz/Widget.class"`. What `File#getName()` would return for the same path. Empty for a path that ends in `/`. |
| `String getRawPathFromRoot()` | The raw, unprocessed path the entry is stored under within its root: the path as it physically appears in the root, before the package root prefix was stripped and before any multi-release version prefix was resolved. Use `getPathFromRoot()` to look an entry up or to match it against a path, and this to report where the entry physically lies within its root. The two differ only for a jarfile entry: in a root opened at a package root this path still carries the package root prefix, and for an entry that a multi-release jarfile only holds for some JDK versions, this is the versioned path. |
| `String getPath()` | The full path, which locates the entry on the machine rather than within its root: a filesystem path for a file in a directory, the jarfile path then `!/` then the entry's path from the root for a jarfile entry, and the module name then `:` then the entry's path from the root for a module resource. |
| `URI getURI()`<br>`URL getURL()` | The location of the entry: a `file:` URI in a directory, a `jar:` URI in a jarfile, and whatever the module names it as for a module resource, which is a `jrt:` URI for a module of the running JDK. |
| `VfsRoot getRoot()` | The root this entry is in. |
| `long getLength()` | The size of the content once decompressed, or -1 if that is not known without reading the entry, which is the case for a module resource. |
| `long getCompressedSize()` | The number of bytes the entry occupies in its root, i.e. its size after compression, cut short at the end of the jarfile if the central directory declares more, or -1 if that is not known. The same as `getLength()` for an entry that is not stored compressed. |
| `long getLastModifiedMillis()` | The last modified time in milliseconds since the epoch, or 0 if the root does not record one, which is the case for a module resource. The MS-DOS timestamp of a zip entry does not record its time zone, and is read as UTC (`java.util.zip.ZipFile` reads it in the JVM's default time zone); an extended timestamp or Info-ZIP Unix extra field, which is in UTC, takes precedence over it. |
| `Set<PosixFilePermission> getPosixFilePermissions()` | The permissions, as an unmodifiable set that iterates in `PosixFilePermission` declaration order, or null if the root does not record them -- which is the case for a module resource, a jarfile written without them, and a filesystem that does not support them. |
| `InputStream open()` | The content, as a stream, decompressed on the fly. You own it and must close it. Closing the root it came from, or the `Vfs`, closes it too, whether or not you have. |
| `ReadableByteChannel openChannel()` | The content, as a channel. You own it and must close it. Closing the root it came from, or the `Vfs`, closes the stream the channel reads, so every further read throws `IOException`, but `isOpen()` still returns true until you close the channel. |
| `CloseableByteBuffer read()` | The whole content, as a read-only `ByteBuffer`. You own it and must close it: it may be a memory mapping, may belong to the module reader that produced it, or, for an entry read from inside a jarfile, may be a view of the jarfile's own mapping, which is held open until the buffer is closed so that the jarfile cannot be unmapped underneath a reader. Closing the root it came from, or the `Vfs`, closes the wrapper too, whether or not you have, so that no mapping is held open past that close; `getByteBuffer()` returns null from then on. A `ByteBuffer` reference you took before that close is not revoked, and reading through one afterward is a bug -- if the buffer is a memory mapping it throws `IllegalStateException`, which can only happen on Windows, since that is the only platform where a file is mapped. Throws `OutOfMemoryError` if the entry is larger than 2GB, which is the largest a `ByteBuffer` can be. |
| `byte[] load()` | The whole content, as your own copy, which stays valid after the root and the `Vfs` are closed. |
| `String loadAsString()`<br>`String loadAsString(Charset)` | The whole content, decoded as UTF-8, or as the given charset. |
| `Path asPath()` | This entry as a `Path` in the root's `asFileSystem()` view. Never null, whatever kind of storage the entry is held in. Asks the root for that view, so it throws `ClosedFileSystemException` once the root, or the `Vfs`, has been closed. |
| `Path getNioPath()` | The entry's `Path` in the filesystem, or null if it is not a file this JVM has mounted, which is the case for a jarfile entry and a module resource. |

Two entries are equal if they are in the same `VfsRoot` and have the same `getPathFromRoot()`. Two entries whose `getPath()` is spelled the same are not equal if they come from different roots, e.g. two jarfiles opened from memory under the same name, a package root and the whole jarfile it is a view of, or a root that was closed and the root opened at the same path after it.

`CloseableByteBuffer` is `AutoCloseable`, and `getByteBuffer()` returns the buffer:

```java
try (Vfs vfs = new Vfs()) {
    VfsRoot root = vfs.open("/path/to/library.jar");
    VfsEntry entry = root.getEntry("com/xyz/Widget.class");
    try (CloseableByteBuffer buf = entry.read()) {
        ByteBuffer byteBuffer = buf.getByteBuffer();
        // ...
    }
}
```

Two public constructors build one of your own. `new CloseableByteBuffer(ByteBuffer buffer, Runnable onClose)` wraps a buffer and runs `onClose` when it is closed. `new CloseableByteBuffer(CloseableByteBuffer inner, Runnable onClose)` wraps the buffer of another wrapper, for code that hands a buffer on and needs to run its own action when it is closed: closing `inner`, including by closing the root or the `Vfs` it was read from, makes `getByteBuffer()` on the new wrapper return null too, while closing the new wrapper runs only `onClose`, and does not close `inner` unless `onClose` does. It throws `IllegalArgumentException` if `inner` has already been closed. Closing a wrapper more than once runs its close action once.

## VfsVisitor

Iterating a root, or calling `getEntries()`, builds a list of every file in it. When only some of them are wanted, `walk()` is cheaper: it offers each directory before the entries in it, so an unwanted one can be skipped, and for a directory tree a skipped directory is never even listed. When the wanted entries all sit under one path, `getEntries(prefix)` does exactly this for you.

```java
try (Vfs vfs = new Vfs()) {
    VfsRoot root = vfs.open("/path/to/classes");
    root.walk(new VfsVisitor() {
        @Override
        public boolean enterDirectory(String dirName) {
            // Return false to skip this directory
            return !dirName.startsWith("com/xyz/test/");
        }

        @Override
        public boolean visitEntry(VfsEntry entry) {
            System.out.println(entry.getPathFromRoot());
            // Return false to stop the walk early
            return true;
        }
    });
}
```

How much a skipped directory skips differs by root, and the difference matters: a directory tree skips the whole subtree, because not listing it is the entire saving, whereas a jarfile or a module already has its entry list in hand, so only that directory's own entries are skipped and the directories below it are still offered. That is deliberate -- a caller that strips a package root prefix such as `BOOT-INF/classes/` from the names before judging them would otherwise prune `BOOT-INF/` and lose everything under it.

## Readers

`io.github.classgraph.vfs.reader` holds the readers that the virtual filesystem reads its own content through. They are exported because they are useful on their own: any content that has to be read a value at a time, in a fixed byte order, and either at an offset or from front to back, can be read through them.

* **`RandomAccessReader`** reads a value of a fixed width at any offset of the content: `readByte`, `readUnsignedByte`, `readShort`, `readUnsignedShort`, `readInt`, `readUnsignedInt`, `readLong`, each taking the offset to read at; `readString(offset, numBytes)`, in UTF-8 or a given `Charset`, and `readStringModifiedUtf8(offset, numBytes)` for the modified UTF-8 that a classfile's constant pool holds; `length()`; and two bulk `read` methods that fill a `byte[]` or a `ByteBuffer`.
* **`SequentialReader`** reads the same values from the current position, advancing it by the width of each, and adds `skip(int)` and `position()`.

The byte order is a property of the content, not of the machine: the zipfile format is little endian and the classfile format big endian, on every platform. Every reader therefore fixes its byte order when it is constructed and reports it from `byteOrder()`; none of them follows the byte order of the machine unless `ByteOrder.nativeOrder()` is passed in. Each has a default byte order -- the one the content it was written for is defined in -- and a constructor that takes a `ByteOrder` for content in the other order.

| Implementation | Reads from | Default byte order |
| --- | --- | --- |
| `RandomAccessArrayReader(byte[] arr, int start, int length)` | a slice of a byte array | little endian |
| `RandomAccessByteBufferReader(ByteBuffer buf, long start, long length)`<br>`RandomAccessByteBufferReader(ByteBuffer buf, long start, long length, ByteOrder byteOrder, BooleanSupplier isReleased)` | a slice of a `ByteBuffer`, which may be a memory mapping. The reader takes a read-only duplicate, so it has its own position, limit and byte order. The `BooleanSupplier` says when the file the buffer is a view of has been released: it is asked before each read, so that a read after that point throws `IOException` rather than reading freed memory. Pass null if the file cannot be released while the reader is in use | little endian |
| `RandomAccessFileChannelReader(FileChannel channel, long start, long length)`<br>`RandomAccessFileChannelReader(FileChannelSource source, long start, long length)` | a slice of a `FileChannel`, read with `read(ByteBuffer, long)`, which takes no lock on the channel's position. A read on a thread that is interrupted closes a `FileChannel` for every thread that reads it, so a channel that several threads share can be given as a `FileChannelSource`, which the reader asks for the channel before every read. The owner of the channel can then reopen it, and a read that another thread's interruption stopped asks the source again and carries on from where it stopped | little endian |
| `RandomAccessOrSequentialReader(VfsEntry entry)`<br>`RandomAccessOrSequentialReader(VfsEntry entry, ByteOrder byteOrder, int maxLength)`<br>`RandomAccessOrSequentialReader(InputStream in)` | a stream, buffered up to the point it has been read to, so that it is both a `RandomAccessReader` and a `SequentialReader`: the content can be read front to back and then indexed back into, which is what parsing a classfile's constant pool needs. `position(int)` moves the sequential read position, back to content already read or forward past content not yet read; a negative position throws `IllegalArgumentException`, and a position past the end of the content throws `IOException` and leaves the position where it was. It is `AutoCloseable`, and closes the stream it opened. `length()` reads the whole of the content, since the end of a stream is where it is found, so do not ask for it unless you need it. The buffer is a `byte[]`, so content past 2GB cannot be reached, nor content past `maxLength` bytes if a lower limit is given; a read that would go past that point throws `IOException` rather than truncating silently. A `maxLength` of zero or less throws `IllegalArgumentException` | big endian |

Two rules the bulk `read` methods follow. They stop at the end of the content and report how far they got, the way `InputStream.read(byte[], int, int)` does, since a caller copying content out does not necessarily know how long it is: **-1 means the end of the content was reached, and 0 means the end of the destination was reached**, so a copy loop has to break on 0 as well as on -1. And the `ByteBuffer` overload writes at the index it is given, without changing the destination's position or limit -- an absolute transfer, like `ByteBuffer.put(int, byte[], int, int)` -- and writes no further than the destination's limit.

No reader ever reports content that is not there: one whose length is overstated, by a zip entry that declares an uncompressed size larger than its deflate stream really holds, stops at the last byte that could be read rather than padding with zeroes.

A read of a single value or a string that is not wholly within the content throws `IOException`, and so does `readStringModifiedUtf8` when the bytes are not valid modified UTF-8: it throws `java.io.UTFDataFormatException`, as `DataInputStream.readUTF()` does.

## Lifetime and closing

Ownership is a tree. A `Vfs` owns every root it opens. A root owns the storage behind it: the open file handle, the memory mapping, and the temporary file that a nested jarfile has to be spilled to when it cannot be read in place. A root also owns the roots opened within it -- the roots of jarfiles nested within its jarfile, and package root views of it -- since they read through what it owns. Closing anything closes everything below it, innermost first, and never anything beside or above it.

Closing the `Vfs` therefore releases all of it, so a `Vfs` belongs in a try-with-resources block, and no `VfsRoot`, `VfsEntry`, `InputStream` or `ByteBuffer` obtained from it should be allowed to escape that block. The one exception is `entry.load()`, which returns your own copy of the content and stays valid after the close.

Nothing you were handed outlasts that close. As the last thing a root does before releasing what it owns, it closes every `CloseableByteBuffer` it handed out, every stream from `entry.open()`, and every stream and channel opened over its entries through a `FileSystem` view, whether or not you closed them -- so nothing you left open can hold a memory mapping or a file handle open, and every file the root mapped is unmapped, and every temporary file it created deleted, before the close returns. The exception is a file whose mapping is still in use by an I/O operation in another thread as the close runs, such as a channel write from a `ByteBuffer` taken out of a `CloseableByteBuffer`: the JDK does not unmap a file while such an operation is in progress, so that file stays mapped until the JVM exits, and if it is a temporary file, it is left behind. That matters because Windows refuses to overwrite a file while it is mapped, and some versions of Windows refuse to delete one. What the close cannot revoke is a raw `ByteBuffer` reference you took out of a `CloseableByteBuffer` beforehand: reading through one after the close is undefined, as described under [`read()`](#vfsentry). A channel from `entry.openChannel()` reads one of those streams, so its reads throw `IOException` after the close, although its `isOpen()` returns true until you close it.

A `VfsRoot` is `AutoCloseable` too, but there is rarely a reason to close one by hand, since closing the `Vfs` closes every root it opened. Closing one early is for a long-lived `Vfs` that is done reading one root and wants what it holds released now: `root.close()` releases the root's storage, deletes its temporary file if it has one, closes the roots opened within it, and takes it out of the `Vfs`'s cache, so that the next `vfs.open()` of the same path opens a fresh root. The `Vfs` and every other root stay open. A root is shared: a `Vfs` hands out the same root to everything that opens the same path, so two parts of a program that open the same jarfile share one root, and closing it in one place closes it for the other too. Closing a root that is already closed does nothing. `close()` throws no exception: a resource that cannot be released is reported to the `Vfs` log instead, since the close releases everything else the root owns either way. An `Error`, such as `OutOfMemoryError`, is not caught.

A directory root also holds open handles on the directories it has looked files up or read files in, except where the JDK has no such handles: on Windows, and on macOS below JDK 24 (which only ClassGraph 5.x runs on). Looking a file up or opening it through a handle on its directory resolves only the file's own name, rather than every directory on its path, which makes each lookup and read faster. A handle is held on a directory, not on a file, so a directory of any size takes one. The directory roots of the whole process hold at most 256 handles between them, so that they stay well inside the process's limit on open files however many roots are open: when another handle is needed, the one opened first is closed, and a directory whose handle was closed gets a new one the next time a file in it is read. Closing a root closes its handles. A file that cannot be found through a handle is looked up again by its full path, so a directory that was deleted and made again is read from its new contents. A directory that was renamed and replaced by another of the same name is different: a file that exists in both is read from the renamed directory until its handle is closed.

A `java.nio.file.FileSystem` view of a root is `AutoCloseable` as well. Closing it closes the view and all streams, channels and directory streams opened through that view: the borrowed root and the `Vfs` stay open, and the next `asFileSystem()` hands out a fresh view. Closing the root, or the `Vfs`, closes every view of it. The one exception is a filesystem that `FileSystems.newFileSystem` created, for a `cgvfs:` URI or for a directory, which owns the `Vfs` it created, and closes it.

A `Vfs` tracks every root it has opened until that root or the `Vfs` is closed. `vfs.evict(root)` drops one from the lookup cache without closing it, so the next `vfs.open()` of the same path builds a new root. Eviction does not release memory or resources: the `Vfs` still owns the root, and anything holding it can continue reading. Closing the root removes its ownership registration and releases its resources; `vfs.close()` closes evicted roots too. Evicting a root that is not cached -- because it was already evicted, or was opened from a stream or a byte array -- does nothing.

Asking a closed root, or a closed `Vfs`, for anything it holds throws `IOException` rather than returning wrong bytes, a closed object, or a stale answer out of a cache that was filled while it was still open. A read that was in flight in another thread when the close happened fails the same way.

## Thread safety

A `Vfs` and everything it hands out is safe to use from many threads at once. Two threads that open the same path get the same `VfsRoot`, and only one of them does the work of reading it; the other waits for it, until no thread reading through the `Vfs` has made progress for as long as the `VfsSpec`'s [`getOpenWaitTimeout()`](#options) allows, and its `open` then throws `IOException`. This is what lets ClassGraph scan a jarfile in parallel.

That matters more than it might sound, because `java.util.zip.ZipFile` serializes on the instance monitor: every public method takes `synchronized (this)`, and so does every `read` call on the streams it hands out. `classgraph-vfs` never has a cursor to protect. Every read names the absolute offset it wants: a file is read either through a memory-mapped `ByteBuffer`, which is indexed absolutely, or through `FileChannel#read(ByteBuffer, long)`, which takes the position as an argument rather than carrying one, and which reaches `pread` without taking the channel's position lock. The central directory is parsed once into an immutable index. So entry lookup and entry reads take no locks at all. Entry lookup under `ZipFile` does not merely fail to speed up with more threads, it gets slower; see the measurements in [the classgraph-vfs README](https://github.com/classgraph/classgraph/blob/main/classgraph-vfs/README.md#concurrency).

[Read from many threads at once](https://github.com/classgraph/classgraph/wiki/Recipes#read-from-many-threads-at-once) in the recipes shows the shape of it: one `Callable` per entry or per root, one `Vfs` shared by all of them, and a join before the `Vfs` is closed -- the one rule to get right, since closing the `Vfs` releases the storage that a task still running is reading through.

## What is not reported

Iterating a root, `getEntries()` and `walk()` report files, not directories, and skip anything that cannot be read as a file:

* **Directory entries**, i.e. zip entries whose name ends in `/`.
* **Encrypted entries.**
* **Entries stored with a compression method other than stored or deflated**, which are the two the JDK's inflater supports.
* **Entries whose central directory record is inconsistent** -- a negative compressed or uncompressed size, or an offset or a local header position that falls outside the file. An entry whose compressed size runs past the end of the file is still reported: reading it throws `IOException` if it is stored, and a deflated one is read to the end of its deflate stream.
* **Module resources whose name has a leading `/`, a repeated separator, or a `.` or `..` section**, since a module reader can only open a resource by the name it is stored under, and no lookup can use such a name. A jarfile entry with such a name is reported under a cleaned-up name instead.

Open the `Vfs` with `verbose()` to see which entries were skipped and why.

One thing a **directory** root does still report is a file the process has no permission to read. Telling the files from the subdirectories uses the metadata the walk already reads, and a permission check would cost a second syscall per file, so the walk does not make one. The lookups `getEntry()`, `getEntryCaseInsensitive()` and `getEntriesCaseInsensitive()` return it too, for the same reason, and reading it throws an `IOException`. Through the [filesystem view](#reading-through-javaniofile), `Files.exists()` is true for such a file and `Files.isReadable()` is false, as they are through the default filesystem.

A directory root follows symbolic links, and walks each directory once, however many paths lead to it. The links are walked after every directory that is not a link, so a directory within the root is reported under its own path rather than under a link to it, and a directory outside the root is reported under the first link the walk reaches it through. A link to a directory that encloses it is therefore not followed, which is what stops a cycle. A directory the visitor skips is not counted as walked, so the visitor is still offered it under another path that leads to it.
