Classpath and module path finding is implemented by the `classgraph-classpath` library, which can also be used on its own, without scanning anything -- see the [Classpath API](https://github.com/classgraph/classgraph/wiki/Classpath-API). The following mechanisms are handled:

* The **module path (Project Jigsaw)**, using [this mechanism](https://stackoverflow.com/questions/41932635/scanning-classpath-modulepath-in-runtime-in-java-9/45612376#45612376) to find all visible modules.
  * Can find all modules visible from the calling code's module layer: modules in the module path, system modules, and modules in jlink'd images.
  * Includes support for **automatic modules**, non-modular jars on the module path whose module name is derived from the `Automatic-Module-Name` entry in the manifest file, or [from the filename of the jar](https://docs.oracle.com/javase/9/docs/api/java/lang/module/ModuleFinder.html#of-java.nio.file.Path...-). (The module name is found by ClassGraph whether these jars are added to the module path or the traditional classpath.)
* **Multi-release jars on the traditional classpath**, emulating the [JPMS semantics](http://mail.openjdk.java.net/pipermail/jigsaw-dev/2018-September/013935.html) for overriding the "base section" using "versioned sections" contained in paths of the form `META-INF/versions/X`, where `X` is an integer greater than or equal to 9, and less than or equal to the running JVM version. (N.B. This requires the manifest file to contain the attribute [`Multi-Release: true`](http://mail.openjdk.java.net/pipermail/jigsaw-dev/2018-October/013952.html).)
* The **standard (now legacy) Java `URLClassLoader`** and subclasses.
* The **`java.class.path`** system property, supporting specification of the classpath using the `-cp` JRE commandline switch.
* ClassGraph includes reflection code to extract path entries from specific **classloaders from a wide range of common runtime environments**:
  * The **Spring**, **Spring-Boot**, and **Spring-Boot executable jar** classloaders, including properly handling nested classpaths (jars within jars) in an optimal way, by "slicing" the jarfile to extract entries directly from nested jars (which is what Spring Boot also does for speed).
    * Also works with **Spring Boot Dev Tools'** `RestartClassLoader` for hot reload (though you will have to run a new scan on each restart).
    * Understands the `nested:` URL protocol that Spring Boot 3.2 and later use to address entries within an executable jar or war, e.g. `jar:nested:/path/to/app.jar/!BOOT-INF/lib/dependency.jar!/`.
  * The **JBoss WildFly** classloader, including JARs and WARs nested inside EARs.
  * The **WebLogic** classloader.
  * The **OSGi Eclipse** `DefaultClassLoader`.
  * The **OSGi Equinox** classloader (e.g. for Eclipse PDE).
  * The **Apache Felix** (OSGi reimplementation) classloader.
  * The **[traditional Websphere](http://www-01.ibm.com/support/docview.wss?uid=swg27023549&aid=1)** classloader.
  * The **Websphere Liberty / Open Liberty** classloader, in both `war` and overlay mode.
  * The **Tomcat 8+ / Catalina** `WebappClassLoaderBase` classloader and its subclasses.
  * The **TomEE** classloaders for servlets and JAX-RS endpoints (`TomEEWebappClassLoader` and `CxfContainerClassLoader`).
  * The **Ant** classloader.
  * The **Plexus ClassWorlds** `ClassRealm` classloader.
  * The **Quarkus** `RuntimeClassLoader`.
  * The [**Uno-Jar**](https://github.com/nsoft/uno-jar) `JarClassLoader`, and the (older, unmaintained) [**One-Jar**](http://one-jar.sourceforge.net/) `JarClassLoader`.
  * Any unknown classloader with a predictable method such as `getClasspath()`, `getClassPath()`, `getURLs()` etc. (a number of method and field names are tried).
  * Any other classloader, by writing a `ClassLoaderHandler` for it and registering it with `.registerClassLoaderHandler(handler)` before scanning -- see [the `ClassGraph` constructor API](https://github.com/classgraph/classgraph/wiki/ClassGraph-Constructor-API#configuring-the-classgraph-instance). (If you write a handler for a classloader that others are likely to hit, please consider contributing it.)
* **Remotely-hosted jarfiles, specified using `http://` or `https://` URLs**. (Some ClassLoaders allow this.) This is disabled by default [for security reasons](https://www.oracle.com/technical-resources/articles/javase/classloaders.html). If `.enableRemoteJarScanning()` is called before `.scan()`, any remote jars are downloaded to a `ByteBuffer` in RAM, or if the jar is too large, the jar is spilled over to a temporary file on disk. (Note that if your classpath contains remote jars, they will be downloaded every time the classpath is scanned. Both ClassGraph and the context ClassLoader may separately download the same jarfiles.)
* **Jarfiles specified using [custom URL schemes](https://stackoverflow.com/a/26409796/3950982)**. This requires the custom URL scheme for the filesystem to be enabled in ClassGraph via `.enableURLScheme("jimfs")` or similar. If a custom URI scheme is not backed by an underlying `FileSystem` implementation, then `URL.openConnection()` is used to open the URL. If the data fetched over the connection is large, it will automatically spill to a temporary file on disk.
* **Classpath elements hosted on custom filesystems such as [`Jimfs`](https://github.com/google/jimfs)**. Supports scanning a classpath URL of custom scheme (e.g. `jimfs://`) via the NIO `Files` and `Path` APIs. This works for URLs that point to either a jarfile or to a directory (ClassGraph figures out which of these the URL points to). If you specify the URL path to a jarfile on a custom filesystem, it will be opened using `FileChannel` for speed, rather than calling `URL.openConnection()`.
* **Wildcarded classpath entries**, e.g. `lib/*` (which includes all jars and directories in `lib/` as separate classpath entries), which is allowed as of JDK 6. (Only whole-directory globs are currently supported, so `lib/proj*` doesn't work, but this should match the JRE's behavior.)
* **[`Class-Path` entries](https://docs.oracle.com/javase/tutorial/deployment/jar/downman.html) in a jarfile's manifest file**, whereby jarfiles may add other external jarfiles to their own classpaths, with paths resolved relative to the parent directory or parent jarfile of the manifest's jarfile. ClassGraph is able to determine the transitive closure of these references, breaking cycles if necessary.
* **`Bundle-ClassPath` entries in an OSGi bundle jarfile's manifest file**, which allows a bundle to add nested jars to the bundle classpath, with paths resolved relative to the root of the bundle jarfile.
* **Jarfiles within jarfiles** (to unlimited nesting depth), e.g.  
    `project.jar!/BOOT-INF/lib/dependency.jar`, as required by Spring-Boot, JBoss, and Felix classloaders, and probably others.
  * To accomplish this, ClassGraph implements a **custom highly-optimized zipfile central directory parser**, which is capable of handling zipfile "slices" (zipfiles nested within zipfiles, when the inner zipfile is stored rather than deflated), to arbitrary nesting depth. This allows ClassGraph to scan nested jarfiles (jarfiles within jarfiles, e.g. Spring Boot lib jars in `BOOT-INF/lib/`) without first extracting the inner jars to temporary files (the Java `ZipFile` API is not capable of this).
  * If nested jarfiles are deflated rather than stored (which is rare), they cannot be read as a slice since they are compressed, so these jarfiles are automatically inflated to RAM (with failover to a temporary file on disk if the nested jar is over 32MB in uncompressed size).
* **Zip64-format jarfiles**
  * ClassGraph's custom jarfile reader has full support for Zip64. This extension of the zip file format is triggered if a jarfile contains more than 65536 entries, or any entry is over 4GB in uncompressed size, or the entire jar is over 4GB in size.
  * ClassGraph's jarfile reader contains workarounds for the Java `ByteBuffer` and array size limit of 2GB, by reading or mmap'ing large jarfiles in 2GB chunks, and seamlessly swapping in new chunks as needed.
* The package hierarchy being rooted at a non-root path within a jarfile, e.g. `BOOT-INF/classes/` (Spring-Boot), `WEB-INF/classes/` (Tomcat), and `classes/` (Ant). (Note that the standard Java classloaders do not support this.)
* **Nested lib and ext jars** at the following relative paths, which are implicitly part of the classpath in some runtime environments:
  * `lib/`
  * `lib/ext/`
  * `main/`
  * `BOOT-INF/lib/`
  * `WEB-INF/lib/`
  * `WEB-INF/lib-provided/`
  * `META-INF/lib/`
* **Auto-detects nested package roots** at the following relative paths, which are implicitly part of the classpath in some runtime environments:
  * `BOOT-INF/classes/` and `WEB-INF/classes/`, which are looked for in every classpath element, since neither `BOOT-INF` nor `WEB-INF` can be a real package name (a hyphen is not a legal character in a Java identifier).
  * `classes/` and `test-classes/`, which are only looked for in classpath elements obtained from a general-purpose classloader. These are both legal package names, so treating them as package roots is a heuristic rather than a certainty.
* Handles both **`PARENT_FIRST` and `PARENT_LAST` classloader delegation modes** (used by Websphere and Spring Boot), in order to resolve classpath elements in the correct order, mirroring the delegation order of the classloaders that the classpath elements were obtained from. (Standard Java classloaders use `PARENT_FIRST` delegation.)