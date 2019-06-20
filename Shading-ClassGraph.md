### Shading with maven-shade-plugin

It is important to shade both `io.github.classgraph.` and `nonapi.io.github.classgraph.`.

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
                    </includes>
                </artifactSet>
                <relocations>
                    <relocation>
                        <pattern>io.github.classgraph.</pattern>
                        <shadedPattern>cloud.orbit.core.shaded.io.github.classgraph.</shadedPattern>
                    </relocation>
                    <relocation>
                        <pattern>nonapi.io.github.classgraph.</pattern>
                        <shadedPattern>cloud.orbit.core.shaded.nonapi.io.github.classgraph.</shadedPattern>
                    </relocation>
                </relocations>
            </configuration>
        </execution>
    </executions>
</plugin>
```