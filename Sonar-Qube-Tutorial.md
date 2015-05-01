
# Prerequisites

## FindBugs plugin

There are some chance that the FindBugs plugin have already includes FindSecurityBugs rules. Make sure you are using the latest version.

![Update FindBugs](http://i63.photobucket.com/albums/h130/h3xstream/sonar_findbugs_plugin_zpstp6tenqj.png)

## Use a FindBugs profile

By default, the profile is defined to `Sonar way`. Select one of the two security profiles `FindBugs Security Audit` or `FindBugs Security Minimal`.

## Maven configuration

In order to push your analysis result, the command `mvn sonar:sonar` is used. The `pom.xml` file needs to include FindSecurityBugs as describe [here](Maven-configuration).

# Usage

The issues found by FindSecurityBugs will presented in the same as Sonar rules.

## Maven command

`mvn sonar:sonar`

## Browse to the issues

![Dashboard](http://i63.photobucket.com/albums/h130/h3xstream/sonar_dashboard_zpsayhenvh0.png)

![Detail Issue](http://i63.photobucket.com/albums/h130/h3xstream/sonar_detail_issue_zps5wjqemny.png)

## Creating custom profile

If you are building a custom profiles, you can find all the security rules by selecting the repository *Find Security Bugs*.

![rules](http://i63.photobucket.com/albums/h130/h3xstream/sonar_rules_zpswqz0zchu.png)