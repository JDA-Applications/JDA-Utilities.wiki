Because JDA-Utilities is dependent on the JDA library itself, projects making use of it must also
setup and provide JDA in their project.

The "Using A Dependency Manager" tab below provides a basic setup that includes both JDA and JDA-Utilities.

If you are still unsure how to setup JDA, visit the setup page of the JDA wiki
[here](https://github.com/DV8FromTheWorld/JDA/wiki/2%29-Setup).

## Using A Dependency Manager

The necessary snippets for adding JDA-Utilities as a dependency in a
[Gradle](https://github.com/JDA-Applications/JDA-Utilities/wiki/Setup#using-gradle) or
[Maven](https://github.com/JDA-Applications/JDA-Utilities/wiki/Setup#using-maven) project can be found below.

Replace `LATEST` with the corresponding JDA and JDA-Utilities version numbers, and you'll be good
to go after refreshing your dependencies.

### Using Gradle

If you use gradle as a dependency manager you'll need to do the following:

- Add this to your `repositories` block.
    ```gradle
    repositories {
      jcenter()
    }
    ```

- Add these to your `dependencies` block:
    ```gradle
    dependencies {
      compile 'com.jagrosh:JDA-Utilities:LATEST'
      compile 'net.dv8tion:JDA:LATEST'
    }
    ```

### Using Maven

If you use maven as a dependency manager you'll need to do the following:

- Add this to your `<repositories>` block:
    ```xml
      <repository>
        <id>central</id>
        <name>bintray</name>
        <url>http://jcenter.bintray.com</url>
      </repository>
    ```

- Add these to your `<dependencies>` block:
    ```xml
      <dependency>
        <groupId>com.jagrosh</groupId>
        <artifactId>JDA-Utilities</artifactId>
        <version>LATEST</version>
        <scope>compile</scope>
      </dependency>
    ```
    ```xml
      <dependency>
        <groupId>net.dv8tion</groupId>
        <artifactId>JDA</artifactId>
        <version>LATEST</version>
      </dependency>
    ```

## Without A Dependency Manager

If you do not use a dependency manager, you'll need to download the latest
versions of the following:
- [JDA-Utilities](https://github.com/JDA-Applications/JDA-Utilities/releases).
- [JDA](https://github.com/DV8FromTheWorld/JDA/)

## Excluding And "Cherry Picking" Resources

For those who want to use a single part of JDA-Utilites but don't want to include
the entire dependency in their project the following snippets can be used to exclude
parts of JDA-Utilities from compilation.

> **IMPORTANT:** The following snippets use the `shadow` or `shade` plugins for
> Gradle or Maven, respectively, and assume that you use them for compiling your project.
> 
> If you do not have these plugins as part of your `build.gradle` or `pom.xml`,
> **the following will not work**.

### Template For Removing A Resource In Gradle

In order for the resource to be removed properly,
you will need to run the `shadowJar` task via your IDE's gradle tab
or via commandline such as `gradle shadowJar` or `gradlew shadowJar`
if you're using a gradle wrapper.

The generated `.jar` can be found in `build/libs`.

```groovy
shadowJar {
    // Other shadowJar configurations

    exclude("full/package/name/**")                    // A whole package
    exclude("full/package/name/AndResourceFileName**") // A single class
}
// Anything not excluded will be compiled
```

### Template For Removing A Package In Maven

```xml
<project>
    <!-- Other code -->
    <build>
        <plugins>
            <plugin>
                <groupId>org.maven.plugins</groupId>
                <artifactId>maven-shade-plugin</artifactId>
                <version>VERSION</version>
                <executions>
                    <execution>
                        <phase>package</phase>
                        <goals>
                            <goal>shade</goal>
                        </goals>
                        <configuration>
                            <filters>
                                <!-- Other filters if needed -->
                                <filter>
                                    <artifact>com.jagrosh:JDA-Utilities:LATEST</artifact>
                                    <includes>
                                        <!-- Include a full package -->
                                        <include>full/package/name/**</include>
                                        <!-- Include a single class or file -->
                                        <include>full/package/name/AndResourceFileName.**</include>
                                    </includes>
                                    <excludes>
                                        <!-- Exclude a full package -->
                                        <exclude>full/package/name/**</exclude>
                                        <!-- Exclude a single class or file -->
                                        <exclude>full/package/name/AndResourceFileName.**</exclude>
                                    </excludes>
                                </filter>
                                <!-- Other filters if needed -->
                            </filters>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
    <!-- Other code -->
</project>
```

### Resource Cheat-Sheet

**IMPORTANT:** All of the following should be prefixed with `com/jagrosh/jdautilities/`

- `commandclient/**` - CommandClient and Command related resources
- `menu/**` - Menus
- `waiter/**` - EventWaiter
- `utils/FinderUtil.**` - FinderUtil
- `utils/SafeIdUtil.**` - SafeIdUtil

### Options, Instructions, and Notes

- Once again, the snippets above require the `shadow` or `shade`
plugins for Gradle or Maven, respectively.

- If you exclude `waiter/**` there is no reason to have `menu/**`
either so make sure to exclude them both.

- You can exclude specific menu types by affixing the name of the
menu package name to the end of `menu/`. For example if you want
to include/exclude a specific menu such as `Paginator`, you can
do use the pathname `menu/pagination/**`.

- **DO NOT** try to cherry pick resources out of `commandclient/**`
as internally removing anything in the package while retaining the
rest will result in compilation failures and/or `NoClassDefFoundError`s.
