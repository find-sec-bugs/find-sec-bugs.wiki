## 1. POM configuration

The first step is to configure the [FindBugs Maven Plugin](http://mojo.codehaus.org/findbugs-maven-plugin/) in your root _pom.xml_.

**/pom.xml**

    [...]
    <build>
        <plugins>
            
            [...]
            <!-- FindBugs Static Analysis -->
            <plugin>
                <groupId>org.codehaus.mojo</groupId>
                <artifactId>findbugs-maven-plugin</artifactId>
                <version>3.0.1</version>
                <configuration>
                    <effort>Max</effort>
                    <threshold>Low</threshold>
                    <failOnError>true</failOnError>
                    <includeFilterFile>${session.executionRootDirectory}/findbugs-security-include.xml</includeFilterFile>
                    <excludeFilterFile>${session.executionRootDirectory}/findbugs-security-exclude.xml</excludeFilterFile>
                    <plugins>
                        <plugin>
                            <groupId>com.h3xstream.findsecbugs</groupId>
                            <artifactId>findsecbugs-plugin</artifactId>
                            <version>LATEST</version> <!-- The version will always include the new update -->
                        </plugin>
                    </plugins>
                </configuration>
            </plugin>
        </plugins>
    </build>

`<includeFilterFile>` : Specify the filter file limiting the research to security category only. (Disabling the detectors bundle with FindBugs not related to security).

`<plugins>` : Specify "Find Security Bugs" by its artifact id.

**/findbugs-security-include.xml**

    <FindBugsFilter>
        <Match>
            <Bug category="SECURITY"/>
        </Match>
    </FindBugsFilter>

**/findbugs-security-exclude.xml**

    <FindBugsFilter>
    </FindBugsFilter>

## 2. Doing a scan

    mvn compile
    mvn findbugs:findbugs

Keep in mind the goal `findbugs:findbugs` requires the compiled code to be present in _/target/classes_. (Make sure your jsp are pre-compiled for example)

## 3. Analyzing the result

It is possible to consult the results in multiple ways.

**Official GUI**

    mvn findbugs:gui

**XML report**

A XML report is generated at `target/findbugsXml.xml`. This file format is read by [Jenkins](Jenkins-integration), for example.

***

### References:
[FindBugs Maven Plugin](http://mojo.codehaus.org/findbugs-maven-plugin/) : Reference for the POM configuration and the different goals.