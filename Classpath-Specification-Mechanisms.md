ClassGraph handles the following classpath and module path specification mechanisms:

* The **JDK 9+ module path (Project Jigsaw)**. ClassGraph uses [this mechanism](https://stackoverflow.com/questions/41932635/scanning-classpath-modulepath-in-runtime-in-java-9/45612376#45612376) to scan all visible modules, however it is entirely implemented with reflection, so that ClassGraph can be compiled with JDK 7 for backwards compatibility.
  * Includes support for **automatic modules**, non-modular jars on the module path whose module name is derived from the `Automatic-Module-Name` entry in the manifest file, or [from the filename of the jar](https://docs.oracle.com/javase/9/docs/api/java/lang/module/ModuleFinder.html#of-java.nio.file.Path...-). (The module name is found by ClassGraph whether these jars are added to the module path or the traditional classpath.)
* **Multi-release jars on the traditional classpath** in JDK 9+, emulating the [JPMS semantics](http://mail.openjdk.java.net/pipermail/jigsaw-dev/2018-September/013935.html) for overriding the "base section" using "versioned sections" contained in paths of the form `META-INF/versions/X`, where `X` is an integer greater than or equal to 9, and less than or equal to the running JVM version. (N.B. This requires the manifest file to contain the attribute [`Multi-Release: true`](http://mail.openjdk.java.net/pipermail/jigsaw-dev/2018-October/013952.html).)
* The **standard (now legacy) Java `URLClassLoader`** and subclasses.
* The **`java.class.path`** system property, supporting specification of the classpath using the `-cp` JRE commandline switch.
* Classes added to **`lib/`** or **`ext/`** directories in the JDK or JRE (this is a rare but valid way to add classes to the classpath), or any other extension directories found in the **`java.ext.dirs`** system property.
  * Note however that if you use this method to add jars to the classpath, and you want ClassGraph to scan your jars, you'll have to un-blacklist the scanning of system jars, or specifically whitelist the lib/ext jars you want to scan (see the documentation for info).
* **OS-specific site-wide `lib/` or `ext/` directories** (i.e. directories where jarfiles may be installed such that they are accessible to all installed JREs and JDKs):
  * `/usr/java/packages` on Linux
  * `%SystemRoot%\Sun\Java\lib`, `%SystemRoot%\Sun\Java\lib\ext`, `%SystemRoot%\OracleJava\lib`, or `%SystemRoot%\Oracle\Java\lib\ext` on Windows
  * `/System/Library/Java/Libraries` and `/System/Library/Java/Extensions` on Mac OS X
  * `/usr/jdk/packages` on Solaris
* **Jarfiles specified using `http://` or `https://` URLs**. (Some ClassLoaders allow this.) If present, and `.enableRemoteJarScanning()` is called before `.scan()`, these remote jars are downloaded to local temporary files. (Note that if your classpath contains remote jars, they will be downloaded every time the classpath is scanned. Both ClassGraph and the ClassLoader may separately download the same jarfiles.)
* **Wildcarded classpath entries**, e.g. `lib/*` (which includes all jars and directories in `lib/` as separate classpath entries), which is allowed as of JDK 6. (Only whole-directory globs are currently supported, so `lib/proj*` doesn't work, but this should match the JRE's behavior.)
* **[Class-Path references](https://docs.oracle.com/javase/tutorial/deployment/jar/downman.html) in a jarfile's `META-INF/MANIFEST.MF`**, whereby jarfiles may add other external jarfiles to their own classpaths. ClassGraph is able to determine the transitive closure of these references, breaking cycles if necessary.
* **Jarfiles within jarfiles** (to unlimited nesting depth), e.g.  
    `project.jar!/BOOT-INF/lib/dependency.jar`, as required by Spring-Boot, JBoss, and Felix classloaders, and probably others.
  * To accomplish this, ClassGraph implements a **custom highly-optimized zipfile central directory parser**, which is capable of handling zipfile "slices" (zipfiles nested within zipfiles, when the inner zipfile is stored rather than deflated), to arbitrary nesting depth. This allows ClassGraph to scan nested jarfiles (jarfiles within jarfiles, e.g. Spring Boot lib jars in `BOOT-INF/lib/`) without first extracting the inner jars to temporary files (the Java `ZipFile` API is not capable of this).
  * If nested jarfiles are deflated rather than stored (which is rare), they cannot be read as a slice since they are compressed, so these jarfiles are automatically inflated to RAM (with failover to a temporary file on disk if the nested jar is over 32MB in uncompressed size).
* **Zip64-format jarfiles**
  * ClassGraph's custom jarfile reader has full support for Zip64 extensions, which are triggered if a jarfile contains more than 65536 entries, or any entry is over 4GB in uncompressed size, or the entire jar is over 2GB in size.
  * ClassGraph's jarfile reader contains workarounds for the Java `ByteBuffer` and array limit of 2GB, by mmap'ing large jarfiles in 2GB chunks, and seamlessly swapping in new chunks as needed.
* The package hierarchy being rooted at a non-root path within a jarfile, e.g. `BOOT-INF/classes/` (Spring-Boot), `WEB-INF/classes/` (Tomcat), and `classes/` (Ant). (Note that the standard Java classloaders do not support this.)
* The **Spring** and **Spring-Boot** classloaders, including properly handling nested classpaths (jars within jars) in an optimal way.
  * Also works with **Spring Boot Dev Tools' `RestartClassLoader`** for hot reload (though you will have to run a new scan on each restart).
  * Handles a special case, where you want to scan a Spring-Boot jar (or WAR), but the scanner is [not itself running within that jar](https://github.com/classgraph/classgraph/issues/209). In this case, there is no classloader accessible to the scanner that knows how to load classes from the jar, since Spring-Boot has its own classloader contained in the jar. The package root is at `BOOT-INF/classes` or `WEB-INF/classes`, not at the root of the jarfile, meaning that `URLClassLoader` cannot load classes from that jar (`URLClassLoader` requires the package root to be the root directory of the jar). If the environment ClassLoader cannot load a class for this reason, ClassGraph's own ClassLoader will load the classfile content and instantiate the class.
* **lib jars within jars**, at the jar paths `lib`, `BOOT-INF/lib`, `WEB-INF/lib`, or `WEB-INF/lib-provided`. ClassGraph can locate lib jars to scan within these common paths, even when these jars are not explicitly listed on the classpath in the form `file:/path/to/my-spring-project.jar!/BOOT-INF/lib/libjar.jar`. This is needed if you are trying to scan a Spring-Boot jar (or WAR), but the scanner is not running within that jar, and you need to scan the lib dependencies within the jar, or load classes from a package root (`BOOT-INF/classes`) that depend upon classes in a lib directory (`BOOT-INF/lib`). These lib dependencies are implicitly added by the Spring-Boot classloader, so if you're not running within that classloader, ClassGraph automatically constructs a classloader that simulates the Spring-Boot classloader, but can run outside the Spring-Boot jar.
* The **JBoss WildFly** classloader, including JARs and WARs nested inside EARs.
* The **WebLogic** classloader.
* The **OSGi Eclipse** DefaultClassLoader.
* The **OSGi Equinox** classloader (e.g. for Eclipse PDE).
* The **Apache Felix** (OSGi reimplementation) classloader.
* The **[traditional Websphere](http://www-01.ibm.com/support/docview.wss?uid=swg27023549&aid=1)** classloader.
* The **Websphere Liberty** classloader.
* The **Tomcat 8+ / Catalina** `WebappClassLoaderBaseHandler` classloader.
* The **Ant** classloader.
* The **Plexus ClassWorlds `ClassRealm`** classloader.
* Any unknown classloader with a predictable method such as `getClasspath()`, `getClassPath()`, `getURLs()` etc. (a number of method and field names are tried).
* ClassGraph handles both **`PARENT_FIRST` and `PARENT_LAST` classloader delegation modes** (primarily used by Websphere), in order to resolve classpath elements in the correct order. (Standard Java classloaders use `PARENT_FIRST` delegation.)
