The `classgraph-vfs` library reads jarfiles, including jarfiles nested inside other jarfiles to any depth, without extracting anything to disk. It is the archive reader that ClassGraph itself scans with, and it can be used on its own, with no scanning involved.

```xml
<dependency>
    <groupId>io.github.classgraph</groupId>
    <artifactId>classgraph-vfs</artifactId>
    <version>LATEST</version>
</dependency>
```

If you already depend on `classgraph`, you have this library too -- it is one of the four artifacts that `classgraph` brings in.

## Contents

* [Reading a jarfile](#reading-a-jarfile)
* [Nested jarfiles and package roots](#nested-jarfiles-and-package-roots)
* [ArchiveReader](#archivereader)
* [Archive](#archive)
* [ArchiveEntry](#archiveentry)
* [Lifetime of an Archive](#lifetime-of-an-archive)

## Reading a jarfile

```java
import io.github.classgraph.vfs.*;
import java.io.*;

try (ArchiveReader reader = new ArchiveReader()) {
    Archive archive = reader.open("/path/to/library.jar");
    for (ArchiveEntry entry : archive.getEntries()) {
        System.out.println(entry.getName() + " (" + entry.getUncompressedSize() + " bytes)");
    }
    ArchiveEntry manifest = archive.getEntry("META-INF/MANIFEST.MF");
    if (manifest != null) {
        System.out.println(new String(manifest.readAllBytes(), java.nio.charset.StandardCharsets.UTF_8));
    }
}
```

Directory entries, encrypted entries, and entries stored with a compression method that the JDK does not support, are not reported. For a multi-release jarfile, only the newest version of each entry that the running JVM can use is reported, unless `ArchiveReader#enableMultiReleaseVersions()` was called -- so `getEntry("com/xyz/Widget.class")` returns the right version of the class for this JVM, and `META-INF/versions/` never appears in an entry name.

## Nested jarfiles and package roots

A jarfile inside another jarfile is named by separating the two with `!/`, to any depth:

```java
Archive inner = reader.open("outer.jar!/lib/inner.jar");
```

A nested jarfile is read in place. It is only spilled to a temporary file if it is stored deflated rather than uncompressed *and* is too large to inflate into RAM (see `maxBufferedJarRAMSize` below), and any such file is deleted when the reader is closed.

If the last `!/` section names a directory rather than a jarfile, it is treated as a **package root**: only the entries below it are reported, and the root is stripped from their names. This is how a Spring Boot jarfile's classes are read:

```java
Archive classes = reader.open("spring-boot-app.jar!/BOOT-INF/classes");
// An entry named "BOOT-INF/classes/com/xyz/Widget.class" in the jarfile
// is reported as "com/xyz/Widget.class"
```

`Archive#getPath()` returns the jarfile's path without the package root; `Archive#getPackageRoot()` returns the package root, or the empty string if the whole jarfile is the root.

## ArchiveReader

An `ArchiveReader` opens jarfiles, and owns the file handles, memory mappings and temporary files that back them.

| Method | Effect |
| --- | --- |
| `Archive open(String path)` | Open a jarfile, and return it. Throws `IOException` if it could not be opened or read. |
| `void close()` | Close every jarfile this reader opened, and delete any temporary files it created. |
| `ArchiveReader verbose()` | Log what is read to the `io.github.classgraph.ClassGraph` logger, at `INFO` level, when the reader is closed. For diagnosis only; not a stable output format. |
| `ArchiveReader disableNestedJars()` | Do not open jarfiles nested within other jarfiles, so a `!/` section can only name a package root. |
| `ArchiveReader enableMultiReleaseVersions()` | Report every version of a multi-release jarfile's entries, rather than only the newest version this JVM can use. |
| `ArchiveReader enableURLScheme(String scheme)` | Allow jarfiles to be opened from URLs with the given scheme, e.g. `"https"`. `file:` and `jar:` are always allowed. A jarfile read from a URL is downloaded in full first, since a zipfile's central directory is at the end of the file. |
| `ArchiveReader maxBufferedJarRAMSize(int bytes)` | The number of bytes of a jarfile that may be held in RAM before it is spilled to a temporary file. Default 64MB. Only applies to jarfiles that cannot be read in place. |

The configuration methods return `this`, so they can be chained, and are intended to be called before the first call to `open`.

A reader caches every jarfile it opens, so opening the same path twice returns the same `Archive`, and a jarfile that encloses several nested jarfiles is only read once. `open` is safe to call from several threads at once: two threads that ask for the same path get the same `Archive`, and only one of them does the work of reading it.

## Archive

| Method | Returns |
| --- | --- |
| `String getPath()` | The path of the jarfile, with `!/` separating each nested jarfile from the one enclosing it. Does not include the package root. |
| `String getPackageRoot()` | The package root within the jarfile, without a trailing `/`, or the empty string. |
| `List<ArchiveEntry> getEntries()` | The entries under the package root, in the order they appear in the jarfile's central directory. Unmodifiable. |
| `ArchiveEntry getEntry(String name)` | The entry with that name (relative to the package root), or null. If the jarfile has more than one entry with the same name, the first is returned, which is the one a classloader would find. |
| `String getAutomaticModuleName()` | The value of the `Automatic-Module-Name` manifest entry, or null if there is none. |

## ArchiveEntry

| Method | Returns |
| --- | --- |
| `String getName()` | The name of the entry, relative to the package root, with `/` as the separator and no leading `/`, e.g. `"com/xyz/Widget.class"`. For a multi-release entry, the `META-INF/versions/<version>/` prefix is stripped, so the same entry has the same name whichever version was selected. |
| `Archive getArchive()` | The jarfile this entry is in. |
| `String getPath()` | The jarfile's path, then `!/`, then the entry's name *as stored in the jarfile* -- including the package root and any multi-release version prefix. |
| `long getCompressedSize()` | The number of bytes the entry occupies in the jarfile, i.e. its size after compression. |
| `long getUncompressedSize()` | The size of the entry's content once decompressed, or -1 if the jarfile does not record it. |
| `long getLastModifiedTimeMillis()` | The last modified time, in milliseconds since the epoch, or 0 if the jarfile does not record one. |
| `InputStream open()` | Opens the entry for reading. Throws `IOException`. Close the stream when done. |
| `byte[] readAllBytes()` | Reads the whole entry into a byte array. Throws `IOException`. |

## Lifetime of an Archive

`ArchiveReader#close()` invalidates every `Archive` and `ArchiveEntry` the reader handed out, and closes any `InputStream` still being read from one of them. Hold the reader open for as long as you are reading from its entries -- the try-with-resources statement in the example above does exactly that.
