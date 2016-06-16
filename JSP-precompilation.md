JSP files cannot be directly analyzed by FindBugs. On the other hand, FindBugs can analyzed their compiled form and report their mapping to JSP files.

## Maven configuration

The main suggestion is to use JSPC plugin from Maven. It use the Jasper compiler (used by Tomcat and Jetty web container).

[pom.xml](https://github.com/find-sec-bugs/find-sec-bugs-demos/blob/master/java-web-jsp/pom.xml) taken from the demos projects. The project **[java-web-jsp](https://github.com/find-sec-bugs/find-sec-bugs-demos/tree/master/java-web-jsp)** include an alternate configuration for the WebLogic compiler.

```xml
        <!-- Compilation of the JSP with Jetty 9.3.6 -->
        <profile>
            <id>jetty936Jsp</id>

            <activation>
                <activeByDefault>true</activeByDefault>
            </activation>

            <build>
                <plugins>
                    <plugin>
                        <groupId>org.eclipse.jetty</groupId>
                        <artifactId>jetty-jspc-maven-plugin</artifactId>
                        <version>9.3.6.v20151106</version> <!-- Latest version -->
                        <executions>
                            <execution>
                                <id>jspc</id>
                                <goals>
                                    <goal>jspc</goal>
                                </goals>
                                <configuration>
                                    <jspc>
                                        <smapSuppressed>false</smapSuppressed>
                                        <smapDumped>true</smapDumped>
                                    </jspc>
                                    <keepSources>true</keepSources>
                                    <useProvidedScope>true</useProvidedScope>
                                </configuration>
                            </execution>
                        </executions>
                    </plugin>
                </plugins>
            </build>
        </profile>
```


## Potential errors

### :warning: Jetty JSPC : Page directive: invalid value for import

```
java.lang.IllegalArgumentException: Page directive: invalid value for import
        at org.apache.jasper.compiler.Node$PageDirective.validateImport(Node.java:610)
        at org.apache.jasper.compiler.Node$PageDirective.addImport(Node.java:591)
        at org.apache.jasper.compiler.Parser.parsePageDirective(Parser.java:349)
        at org.apache.jasper.compiler.Parser.parseDirective(Parser.java:463)
        at org.apache.jasper.compiler.Parser.parseFileDirectives(Parser.java:1782)
        at org.apache.jasper.compiler.Parser.parse(Parser.java:136)
        at org.apache.jasper.compiler.ParserController.doParse(ParserController.java:227)
        at org.apache.jasper.compiler.ParserController.parseDirectives(ParserController.java:117)
        at org.apache.jasper.compiler.Compiler.generateJava(Compiler.java:194)
        at org.apache.jasper.compiler.Compiler.compile(Compiler.java:356)
        at org.apache.jasper.JspC.processFile(JspC.java:1218)
[...]
```

> "When upgrading Tomcat to version 7.0.15 or 8.0.15 and later, users may get the following JSP compilation error if any of JSP pages contain any invalid < %@ import="some_values;" % > directives that end with a semicolon ";"."

**Source** : https://discuss.zendesk.com/hc/en-us/articles/206211847-Upgrade-to-Tomcat-7-0-57-and-8-0-15-or-Later-may-Cause-JSP-Compilation-Error-HTTP-Status-500-Unable-to-compile-class-for-JSP-on-JSP-Page


#### Solution
Remove `;` from import such as `<%@page import="org.owasp.webgoat.lessons.GoatHillsFinancial.GoatHillsFinancial;"%>`


### :warning: SonarQube: Class could not be match to its original source file

```
[WARNING] The class 'compiled.jsp.WEB_002dINF.pages.widgets.hints_jsp' could not be match to its original source file. It might be a dynamically generated class.
```

This error occurs when FindBugs find a bug in a precompiled JSP and cannot find the source associated to it.

Sonar-FindBugs is built to support two JSP compilers : Jasper (Jetty, Tomcat and others) and WebLogic. If you are using a different compilers or potentially an older compiler, Sonar will not be able to display the findings.

#### Solution

Verify that you are using Jetty JSPC. If it is not the case, [open an issue describing the precompiler you are using](https://github.com/SonarQubeCommunity/sonar-findbugs/issues).

### :warning: SonarQube: [...] FindBugs requires their precompiled form

```
[INFO] Execute Findbugs 3.0.1...
[WARNING] JSP files were found in the current project but FindBugs requires their precompiled form. For more information on how to configure JSP precompilation : https://github.com/find-sec-bugs/find-sec-bugs/wiki/JSP-precompilation
```

If you are here, you have probably open the link from the error message. Simply add the Maven configuration mentioned at the beginning of this page.