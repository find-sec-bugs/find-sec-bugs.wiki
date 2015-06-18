
This tutorial is deprecated. You should refer to the [Maven-configuration](Maven-configuration) tutorial which is the recommended way of using the FindBugs Maven plugin.

----------------------------------

This tutorial is a quick overview of the potential of the plugin to support code review. The only prerequisite is having a compiled maven project(s). It doesn't require _pom.xml_ modification.

## 1. Scan
First we trigger a findbugs scan. Source code must be compile before executing this goal.

    mvn findbugs:findbugs

## 2. Start the gui

Findbugs is package with a standalone gui interface.

    mvn findbugs:gui

## 3. Adding plugin

Import the latest plugin jar of [Find-Security-Bugs](http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22com.h3xstream.findsecbugs%22).
> Edit > Preferences > Plugins

## 4. Redo Analysis

> File > Redo Analysis

This scan will now include the security specific bug patterns from the plugin you have just imported.

## 5. Analysis the result

Final step is the analysis of the result. The potential bugs/vulnerabilities are place under the Security category.

Take the time to understand the risk associate to the different code sections. Follow the links given at the ends of each description to learn more about the potential vulnerabilities.

### References

1. [Findbugs Maven Plugin documentation](http://mojo.codehaus.org/findbugs-maven-plugin/plugin-info.html)

2. [Findbugs manual - Using the FindBugs GUI](http://findbugs.sourceforge.net/manual/gui.html)