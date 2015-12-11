This page will detail the compilation and packaging process.

# Requirements

 - Maven 3
 - Java 8 or higher

# Packaging

`mvn clean install`

The generated jar (plugin file) can be found in `plugin/target`.

# Preparing the environment for the IDE

`mvn clean test-compile`

This is probably the only special consideration. You must always run `clean` without executing the `package` or `install` goal before running the test case. The reason is FindBugs doesn't run properly when a `/findbugs.xml` file is present on the classpath. The current build move the file back to root (`/metadata/*` to `/`) right before the packaging goal. The side effect is that, if the tests are run again, FindBugs will not load properly.

# Release process

The release to Maven repository is done without the Maven release plugin.


`mvn versions:set -DnewVersion=1.2.3` (No snapshot)

`mvn clean source:jar javadoc:jar package gpg:sign deploy`

Then trigger the release on OSS Sonatype.

The code coverage statistic are pushed has follow:
```
mvn clean install
cd plugin
mvn clean cobertura:cobertura coveralls:cobertura -DrepoToken=[SECRET]
```
Only the release plugin code is taken into account. The utility module are not included.