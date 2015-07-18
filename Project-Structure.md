# Maven

Find Security Bugs is using Maven to handle dependencies, compilation, running test and packaging related task.

# Terminology

 - **Bug** : It is the definition of a vulnerability or sensible point in the application. A bug definition exist by its presence in the [findbugs.xml](https://github.com/h3xstream/find-sec-bugs/blob/master/plugin/src/main/resources/metadata/findbugs.xml) and [messages.xml](https://github.com/h3xstream/find-sec-bugs/blob/master/plugin/src/main/resources/metadata/messages.xml). It can then be [reported](https://github.com/h3xstream/find-sec-bugs/blob/master/plugin/src/main/java/com/h3xstream/findsecbugs/PredictableRandomDetector.java#L40) by any number of detector.
 - **Detector** : A class that implemented the logic to find a bug type. Sometimes refer as "rules" because it is the common designation in other static analysis products.

# Modules

The project is divided in [four modules](https://github.com/h3xstream/find-sec-bugs/blob/master/pom.xml#L88):

 - `plugin` : Main project containing the FindBugs detectors.
 - `findbugs-test-util` : Utility classes that make unit test writing shorter. ([Example of test case](https://github.com/h3xstream/find-sec-bugs/blob/master/plugin/src/test/java/com/h3xstream/findsecbugs/PredictableRandomDetectorTest.java#L49)).
 - `plugin-deps` : This provided Mock version of popular Java librairies. Avoid the necessity to download all the libraries used in FindSecurityBugs sample code.
 - `website` : This project contains scripts used to generated the static website hosted on GitHub pages.

# Common tasks and key folders

## Editing bug messages

Location: `plugin/src/main/resources/metadata`

The [metadata directory](https://github.com/h3xstream/find-sec-bugs/tree/master/plugin/src/main/resources/metadata) contains all the FindBugs configuration files. You will find descriptions in the `messages.xml`.

Note: Before adding a new language, make sure you committed to maintained the changes before major release. Otherwise the description will become useless as it doesn't sync with the latest detectors.

## Modification to an existing detector

Location: `plugin/src/main/java/com/h3xstream/findsecbugs/`

You can find the core of plugin in the [com.h3xstream.findsecbugs](https://github.com/h3xstream/find-sec-bugs/blob/master/plugin/src/main/java/com/h3xstream/findsecbugs/) package.