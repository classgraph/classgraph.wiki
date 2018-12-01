ClassGraph handles the following classpath and module path specification mechanisms:

* The **JDK 9+ module path (Project Jigsaw)**. ClassGraph uses [this mechanism](https://stackoverflow.com/questions/41932635/scanning-classpath-modulepath-in-runtime-in-java-9/45612376#45612376) to scan all visible modules, however it is entirely implemented with reflection, so that ClassGraph can be compiled with JDK 7 for backwards compatibility.
  * ClassGraph also supports including multi-release jars on the traditional classpath in JDK 9+, and emulates the [JPMS semantics](http://mail.openjdk.java.net/pipermail/jigsaw-dev/2018-September/013935.html) for overriding the "base section" using "versioned sections" contained in paths of the form `META-INF/versions/X`, where `X` is an integer greater than or equal to 9, and less than or equal to the running JVM version. N.B. This requires the manifest file to contain the attribute [`Multi-Release: true`](http://mail.openjdk.java.net/pipermail/jigsaw-dev/2018-October/013952.html).
* The **standard (now legacy) Java `URLClassLoader`** and subclasses.
* The **`java.class.path`** system property, supporting specification of the classpath using the `-cp` JRE commandline switch.
* Classes added to **`lib/`** or **`ext/`** directories in the JDK or JRE (this is a rare but valid way to add classes to the classpath), or any other extension directories found in the **`java.ext.dirs`** system property.
  * Note however that if you use this method to add jars to the classpath, and you want ClassGraph to scan your jars, you'll have to un-blacklist the scanning of system jars, or specifically whitelist the lib/ext jars you want to scan (see the documentation for info).
* OS-specific site-wide `lib/` or `ext/` directories (i.e. directories where jarfiles may be installed such that they are accessible to all installed JREs and JDKs):
  * `/usr/java/packages` on Linux
  * `%SystemRoot%\Sun\Java\lib`, `%SystemRoot%\Sun\Java\lib\ext`, `%SystemRoot%\OracleJava\lib`, or `%SystemRoot%\Oracle\Java\lib\ext` on Windows
  * `/System/Library/Java/Libraries` and `/System/Library/Java/Extensions` on Mac OS X
  * `/usr/jdk/packages` on Solaris
* **Jarfiles specified using `http://` or `https://` URLs**. (Some ClassLoaders allow this: if present, these remote jars are downloaded to local temporary files. Note that if your classpath contains remote jars, they will be downloaded every time the classpath is scanned. Also note that both ClassGraph and the ClassLoader may separately download the same jarfiles.)
* **ZipSFX (self-extracting) jarfiles**, i.e. zipfiles with a Bash script or `.exe` section prepended before the `PK` zipfile marker. (These can be created by Spring-Boot.)
* **Wildcarded classpath entries**, e.g. `lib/*` (which includes all jars and directories in `lib/` as separate classpath entries), which is allowed as of JDK 6. (Only whole-directory globs are currently supported, so `lib/proj*` doesn't work, but this should match the JRE's behavior.)
* **[Class-Path references](https://docs.oracle.com/javase/tutorial/deployment/jar/downman.html) in a jarfile's `META-INF/MANIFEST.MF`**, whereby jarfiles may add other external jarfiles to their own classpaths. ClassGraph is able to determine the transitive closure of these references, breaking cycles if necessary.
* **Jarfiles within jarfiles** (to unlimited nesting depth), e.g.  
    `project.jar!/BOOT-INF/lib/dependency.jar`, and classpath roots within jarfiles, e.g.  
    `project.jar!/BOOT-INF/classes`, as required by The Spring, JBoss, and Felix classloaders, and probably others.
  * To accomplish this, ClassGraph implements its own highly-optimized zipfile central directory parser, which is capable of handling zipfile "slices" (zipfiles nested within zipfiles, when the inner zipfile is stored rather than deflated), to arbitrary nesting depth. This allows ClassGraph to scan nested jarfiles (jarfiles within jarfiles, e.g. Spring Boot lib jars in `BOOT-INF/lib/`) without first extracting the inner jars to temporary files. If nested jarfiles are deflated rather than stored (which is rare), they are automatically inflated to RAM (or to temporary files on disk for nested jars over 32MB in uncompressed size) before the central directory is read.
  * ClassGraph's nested jarfile reader also has seamless support for jarfiles over 2GB in size, by mmap'ing large jarfiles in 2GB chunks.
* The **Spring** and **Spring-Boot** classloaders, including properly handling nested classpaths (jars within jars) in an optimal way.
  * Also works with Spring Boot Dev Tools' `RestartClassLoader` for hot reload (though you will have to run a new scan on each restart).
  * Handles a special case, where you want to scan a Spring-Boot jar (or WAR), but the scanner is [not itself running within that jar](https://github.com/classgraph/classgraph/issues/209). In this case, there is no classloader accessible to the scanner that knows how to load classes from the jar, since Spring-Boot has its own classloader contained in the jar. The package root is at `BOOT-INF/classes` or `WEB-INF/classes`, not at the root of the jarfile, meaning that `URLClassLoader` cannot load classes from that jar (`URLClassLoader` requires the package root to be the root directory of the jar). If the environment ClassLoader cannot load a class for this reason, ClassGraph's own ClassLoader will load the classfile content and instantiate the class.
* **lib jars within jars**, at the jar paths `lib`, `BOOT-INF/lib`, `WEB-INF/lib`, or `WEB-INF/lib-provided`. ClassGraph can locate lib jars to scan within these common paths, even when these jars are not explicitly listed on the classpath in the form `file:/path/to/my-spring-project.jar!/BOOT-INF/lib/libjar.jar`. This is needed if you are trying to scan a Spring-Boot jar (or WAR), but the scanner is not running within that jar, and you need to scan the lib dependencies within the jar, or load classes from a package root (`BOOT-INF/classes`) that depend upon classes in a lib directory (`BOOT-INF/lib`). These lib dependencies are implicitly added by the Spring-Boot classloader, so if you're not running within that classloader, ClassGraph automatically constructs a classloader that simulates the Spring-Boot classloader, but can run outside the Spring-Boot jar.
* The **JBoss WildFly** classloader, including JARs and WARs nested inside EARs.
* The **WebLogic** classloader.
* The **OSGi Eclipse** DefaultClassLoader.
* The **OSGi Equinox** classloader (e.g. for Eclipse PDE).
* The **Apache Felix** (OSGi reimplementation) classloader.
* The **[traditional Websphere](http://www-01.ibm.com/support/docview.wss?uid=swg27023549&aid=1)** classloader.
* The **Websphere Liberty** classloader.
* The **Ant** classloader.
* Any unknown classloader with a predictable method such as `getClasspath()`, `getClassPath()`, `getURLs()` etc. (a number of method and field names are tried).
* ClassGraph handles both **`PARENT_FIRST` and `PARENT_LAST` classloader delegation modes** (primarily used by Websphere), in order to resolve classpath elements in the correct order. (Standard Java classloaders use `PARENT_FIRST` delegation.)
