# Gettings started with kotlinx.html

- [Gradle](#gradle)
- [Maven](#maven)
- [NPM](#npm)

# Gradle

You have to add the [repository and dependencies](https://docs.gradle.org/3.0/userguide/artifact_dependencies_tutorial.html)

### Groovy
```groovy
repositories {
    maven { url "https://maven.pkg.jetbrains.space/public/p/kotlinx-html/maven" }
}

dependencies {
    //Fill this in with the version of kotlinx in use in your project
    def kotlinx_html_version = "your_version_here"

    // include for JVM target
    implementation("org.jetbrains.kotlinx:kotlinx-html-jvm:${kotlinx_html_version}")
	
    // include for JS target
    implementation("org.jetbrains.kotlinx:kotlinx-html-js:${kotlinx_html_version}")

    // include for Common module
    implementation("org.jetbrains.kotlinx:kotlinx-html:${kotlinx_html_version}")
}
```

### Kotlin DSL

```kotlin
repositories {
    maven { url = uri("https://maven.pkg.jetbrains.space/public/p/kotlinx-html/maven") }
}

dependencies {
    //Fill this in with the version of kotlinx in use in your project
    val kotlinxHtmlVersion = "your_version_here"

    // include for JVM target
    implementation("org.jetbrains.kotlinx:kotlinx-html-jvm:$kotlinxHtmlVersion")

    // include for JS target
    implementation("org.jetbrains.kotlinx:kotlinx-html-js:$kotlinxHtmlVersion")

    // include for Common module
    implementation("org.jetbrains.kotlinx:kotlinx-html:$kotlinxHtmlVersion")
}
```

# Maven

To get it working with [maven](https://maven.apache.org/) you need to add [Public space repository](https://maven.pkg.jetbrains.space/public/p/kotlinx-html/maven)

```xml
<repository>
    <id>kotlinx-html</id>
    <name>kotlinx-html</name>
    <url>https://maven.pkg.jetbrains.space/public/p/kotlinx-html/maven</url>
</repository>
```

For server-side development you can add the following dependency:

```xml
<dependency>
    <groupId>org.jetbrains.kotlinx</groupId>
    <artifactId>kotlinx-html-jvm</artifactId>
    <version>${kotlinx.html.version}</version>
</dependency>
```

For client-side (JavaScript) you need this one:

```xml
<dependency>
    <groupId>org.jetbrains.kotlinx</groupId>
    <artifactId>kotlinx-html-js</artifactId>
    <version>${kotlinx.html.version}</version>
</dependency>
```

If you are building web application with [war plugin](https://maven.apache.org/plugins/maven-war-plugin/) you can use [overlays](https://maven.apache.org/plugins/maven-war-plugin/overlays.html) to pack JavaScripts from webjar like this:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-war-plugin</artifactId>
    <version>2.6</version>
    <configuration>
        <dependentWarExcludes>META-INF/*,META-INF/**/*,*meta.js,**/*class</dependentWarExcludes>
        <webXml>src/main/resources/web.xml</webXml>
        <webResources>
            <resource>
                <directory>src/main/webapp</directory>
            </resource>
        </webResources>
        <overlays>
            <overlay>
                <groupId>org.jetbrains.kotlin</groupId>
                <artifactId>kotlin-js-library</artifactId>
                <type>jar</type>
                <includes>
                    <include>kotlin.js</include>
                </includes>
                <targetPath>js/</targetPath>
            </overlay>
            <overlay>
                <groupId>org.jetbrains.kotlinx</groupId>
                <artifactId>kotlinx-html-assembly</artifactId>
                <classifier>webjar</classifier>
                <type>jar</type>
                <targetPath>js/</targetPath>
            </overlay>
        </overlays>
    </configuration>
</plugin>
```

# NPM

```
npm install kotlinx-html
```

see https://www.npmjs.com/package/kotlinx-html