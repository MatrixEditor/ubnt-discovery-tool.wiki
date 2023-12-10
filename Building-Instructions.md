UbntDiscoveryTool uses [Gradle](https://gradle.org) to build. There are different configurations that can be made to manage the dependencies used in the final JAR file.

#### Default Build Commands

To just compile the source code of this app, run:

    ./gradlew build --warning-mode all

If you want to build the app with all dependencies, run:

    ./gradlew build UbntTool --warning-mode all

This tool requires at least Java 9 if you want to use the FlatLaf UI. By default, the system look and feel will be set.

#### Gradle Configuration

Individual configuration can be set in the [build.gradle](https://github.com/MatrixEditor/ubnt-discovery-tool/blob/master/build.gradle) file:

````Gradle
//...
dependencies {
    // Library used for displaying SVG images
    implementation 'org.apache.xmlgraphics:batik-all:1.16'

    // Library used for a modern LookAndFeel. If you don't want to use this just
    // leave the ubnt.ui.laf property empty in the ubnt-tool.properties file.
    // Just comment out this line and the library won't be included in the project
    // build via gradle build UbntTool.
    implementation 'com.formdev:flatlaf:2.6'
}
//...
````

By default, the Javadoc JAR-file won't be created upon executing the build command. You can specify the generation by adding the following line in the `java` task:

````Gradle
java {
    withSourcesJar()
    // Comment out the next statement if you don't want
    // to generate the Javadoc files
    withJavadocJar()
}
````