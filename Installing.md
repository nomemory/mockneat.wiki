**Important Note:** The library the documentation has moved to [www.mockneat.com](www.mockneat.com). The information found on this wiki is quite outdated. Please check the new site.

***

# From sources:

1. Clone it from github:

```
git clone https://github.com/nomemory/mockneat.git
```

2. Build the "fat jar" - the jar that contains MockNeat and all its dependencies: 

```
gradle shadowJar
```

3. Check the `./build/libs/` for `.jar` file: `mockneat-<version>-all.jar`. 

4. Add the `.jar` to the classpath. 

# With gradle

To check the latest version please check the library's [jcenter page](https://bintray.com/nomemory/maven/mockneat).

Add `jcenter()` as a repository in your gradle.build file:

```
repositories {
    // something else
    jcenter()
}
```

Add the following line a dependency:

```
dependencies {
      // something else
     compile 'net.andreinc.mockneat:mockneat:0.3.0'
}
```

## With Maven

To check the latest version please check the library's [jcenter page](https://bintray.com/nomemory/maven/mockneat).

pom.xml dependency:

```xml
<repositories>
    <repository>
        <id>jcenter</id>
        <url>https://jcenter.bintray.com/</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>net.andreinc.mockneat</groupId>
        <artifactId>mockneat</artifactId>
        <version>0.3.0</version>
    </dependency>
</dependencies>
```
