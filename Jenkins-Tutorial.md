Doing an analysis once is nice. But, seeing evolution and appearance of new defects is even better!!
This tutorial will focus on the integration of [Jenkins-CI](http://jenkins-ci.org/) with [its FindBugs plugin](https://wiki.jenkins-ci.org/display/JENKINS/FindBugs+Plugin).

Prerequisite : The project you are analyzing must be structured with maven configuration files and has [FindBugs configured](Maven-configuration) in its root _pom.xml_.

## 1. Get Jenkins

Download [Jenkins](http://jenkins-ci.org/) and [configure a maven Job](https://wiki.jenkins-ci.org/display/JENKINS/Building+a+maven2+project)

## 2. Install Jenkins' FindBugs Plugin

`Manage Jenkins > Manage Plugins > Available`

Select "FindBugs Plug-in"

## 3. Extra configuration for your newly created Job

**Build** : Change the goals to something similar to `clean install findbugs:findbugs`. `findbugs:findbugs` needs to be after the compilation process.

**Build Settings** : Check _"Publish FindBugs analysis results"_


***

**References**

[Jenkins Documentation](https://wiki.jenkins-ci.org/display/JENKINS/Use+Jenkins) : Job related configuration

[Jenkins FindBugs Plugin](https://wiki.jenkins-ci.org/display/JENKINS/FindBugs+Plugin) : More information about the Jenkins plugin