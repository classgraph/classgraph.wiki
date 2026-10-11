### Shading with maven-shade-plugin

Everything in ClassGraph lives under `io.github.classgraph.`, including the internals, so a single relocation covers the classes of all five libraries.

Include in `<artifactSet>` every ClassGraph artifact your project depends on. `classgraph` pulls in `classgraph-classpath`, `classgraph-vfs` and `classgraph-base`, and all four have to be shaded together, otherwise the shaded classes and the unshaded ones will not be able to see each other, and you may get a `ClassCastException` or a `NoClassDefFoundError` when ClassGraph starts up.

```xml
<plugin>
  <artifactId>maven-shade-plugin</artifactId>
  <executions>
    <execution>
      <phase>package</phase>
      <goals>
        <goal>shade</goal>
      </goals>
      <configuration>
        <artifactSet>
          <includes>
            <include>io.github.classgraph:classgraph</include>
            <include>io.github.classgraph:classgraph-classpath</include>
            <include>io.github.classgraph:classgraph-vfs</include>
            <include>io.github.classgraph:classgraph-base</include>
            <!-- Add this one too, if you use the GraphViz library: -->
            <!-- <include>io.github.classgraph:classgraph-viz</include> -->
          </includes>
        </artifactSet>
        <relocations>
          <relocation>
            <pattern>io.github.classgraph.</pattern>
            <shadedPattern>some.prefix.shaded.io.github.classgraph.</shadedPattern>
          </relocation>
        </relocations>
        <transformers>
          <transformer implementation="org.apache.maven.plugins.shade.resource.ServicesResourceTransformer"/>
        </transformers>
      </configuration>
    </execution>
  </executions>
</plugin>
```

The `ServicesResourceTransformer` is required. `classgraph-vfs` registers its `java.nio.file` filesystem provider in `META-INF/services/java.nio.file.spi.FileSystemProvider`, and a relocation alone does not change the class name written in that file. The shaded jar would then name a provider class that does not exist, and the first time any code in the JVM lists the installed filesystem providers, it fails with `ServiceConfigurationError: ... Provider io.github.classgraph.vfs.VfsFileSystemProvider not found`.

### Shading and the module system

Each ClassGraph jarfile contains a `module-info.class` naming its own module, and the modules `export` and `require` each other by name. Shading and the module system do not mix well in general, so if your project is modular, add ClassGraph to the module path unshaded rather than shading it.
