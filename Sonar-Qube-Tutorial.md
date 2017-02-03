
# Prerequisites

## FindBugs plugin

There are some chance that the FindBugs plugin have already includes FindSecurityBugs rules. Make sure you are using the latest version.

![Update FindBugs](https://raw.githubusercontent.com/wiki/find-sec-bugs/find-sec-bugs/images/sonar/01_findbugs_install.png)

## Use a FindBugs profile

By default, the profile is defined to `Sonar way`. Select one of the two security profiles `FindBugs Security Audit` or `FindBugs Security Minimal`.

# Usage

The issues found by FindSecurityBugs will presented in the same as Sonar rules.

## Maven command

`mvn sonar:sonar`

## Browse to the issues

![Dashboard](https://raw.githubusercontent.com/wiki/find-sec-bugs/find-sec-bugs/images/sonar/02_browse.png)

![Detail Issue](https://raw.githubusercontent.com/wiki/find-sec-bugs/find-sec-bugs/images/sonar/03_vulnerability_detail.png)

## Creating custom profile

If you are building a custom profiles, you can find all the security rules by selecting the repository *Find Security Bugs*.

![rules](https://raw.githubusercontent.com/wiki/find-sec-bugs/find-sec-bugs/images/sonar/04_custom_profile.png)