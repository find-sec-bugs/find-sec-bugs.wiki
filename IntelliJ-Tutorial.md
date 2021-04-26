# Installation

The first requirement is to install the plugin [SpotBugs](https://plugins.jetbrains.com/plugin/14014-spotbugs).

![Installation](https://raw.githubusercontent.com/wiki/find-sec-bugs/find-sec-bugs/images/intellij/new_01_install.gif)



IntelliJ needs to be restarted after the installation.

The last step is to activate the security rules by checking the *Find Security Bugs* entry (which comes builtin).

![Security rules](https://raw.githubusercontent.com/wiki/find-sec-bugs/find-sec-bugs/images/intellij/new_02_add_plugin.png)

# Recommended settings

* For most users, the recommended minimum confidence is **Medium**. For security enthousiasts looking for interesting details and informational findings, you can set the minimum confidence to **Low**.
* When doing a security code review, you can hide categories that are not related to security.
* The effort should be set to Maximal

![IntelliJ settings](https://raw.githubusercontent.com/wiki/find-sec-bugs/find-sec-bugs/images/intellij/new_03_settings.png)

# Scanning your code

Right-click on the project you are targeting : **SpotBugs** > **Analyze Project Files**

![Context menu Find Security Bugs](https://raw.githubusercontent.com/wiki/find-sec-bugs/find-sec-bugs/images/intellij/new_04_context_menu.png)




That was easy ! :smiley: 
