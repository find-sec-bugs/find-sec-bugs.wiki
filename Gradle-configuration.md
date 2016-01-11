## Android Gradle configuration

You can get the code used in the tutorial at this URL: https://github.com/find-sec-bugs/find-sec-bugs-demos/tree/master/android-insecure-bank-v2

This tutorial has been made with this specific mobile application. But, you can do the same with Java project.

## 1. Prerequisite: application source code

Add the following findbugs dependencies in the file build.gradle of the mobile application

```groovy
dependencies {
     [...]

     //Dependencies for FindBugs and FindBugs plugins
     findbugs 'com.google.code.findbugs:findbugs:3.0.1'
     findbugs configurations.findbugsPlugins.dependencies
     findbugsPlugins 'com.h3xstream.findsecbugs:findsecbugs-plugin:1.4.4'
}
```

Add the following task to configure bytecode location and the security rules filter.

```groovy
apply plugin: 'findbugs'

...

//FindBugs task that load security rules only
task findSecurityBugs(type: FindBugs) {

    classes = fileTree(project.rootDir.absolutePath).include("**/*.class");
    source = fileTree(project.rootDir.absolutePath).include("**/*.java");
    classpath = files()
    pluginClasspath = project.configurations.findbugsPlugins

    findbugs {
        toolVersion = "3.0.1"
        sourceSets = [android.sourceSets] // [sourceSets.main] for Java project
        ignoreFailures = true
        reportsDir = file("$project.buildDir/findbugsReports")
        effort = "max"
        reportLevel = "low"
        includeFilter = file("$rootProject.projectDir/fsb-include.xml")
        excludeFilter = file("$rootProject.projectDir/fsb-exclude.xml")
    }
}
```

## 2. Integration procedure of FindBugs in Jenkins

1. Install [Jenkins](http://jenkins-ci.org/)
2. Install the following plugins in Jenkins:
   * [Android Emulator plugin](https://wiki.jenkins-ci.org/display/JENKINS/Android+Emulator+Plugin)
   * [Git plugin](https://wiki.jenkins-ci.org/display/JENKINS/Git+Plugin)
   * [Gradle plugin](https://wiki.jenkins-ci.org/display/JENKINS/Gradle+Plugin)
3. Create a new task:
   * Configure project: name and source code management

[![Source code](http://i1194.photobucket.com/albums/aa368/myzzy_13/Screen%20Shot%202016-01-11%20at%2010.53.07%20AM_zpsserykeeu.png)](http://i1194.photobucket.com/albums/aa368/myzzy_13/Screen%20Shot%202016-01-11%20at%2010.53.07%20AM_zpsserykeeu.png)
   * Create the gradle task in order to build the project and make a FindSecurityBugs analysis:

[![Gradle task](http://i1194.photobucket.com/albums/aa368/myzzy_13/Screen%20Shot%202016-01-08%20at%203.17.44%20PM_zpsdgulydso.png)](http://i1194.photobucket.com/albums/aa368/myzzy_13/Screen%20Shot%202016-01-08%20at%203.17.44%20PM_zpsdgulydso.png)
4. Consult the FindSecurityBugs results:

[![Findbugs results](http://i1194.photobucket.com/albums/aa368/myzzy_13/Screen%20Shot%202016-01-08%20at%203.23.36%20PM_zps2lzdtaj7.png)](http://i1194.photobucket.com/albums/aa368/myzzy_13/Screen%20Shot%202016-01-08%20at%203.23.36%20PM_zps2lzdtaj7.png)