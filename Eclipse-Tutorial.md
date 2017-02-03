Don't hesitate to correct grammar mistakes or unclear section. Specially those broken images lol

# 1. Installation of FindBugs plugin

You can find the Eclipse FindBugs plugin in the marketplace.

![Eclipse Marketplace](https://raw.githubusercontent.com/wiki/find-sec-bugs/find-sec-bugs/images/eclipse/01_eclipse_marketplace.png)

Once the installation is complete, you need to restart Eclipse.

# 2. Configuration

The recommended configuration to use with **Find Security Bugs** is to limit the scan to **Security** only bug detectors. Go to Eclipse -> Preferences (Mac) or Window -> Preferences (Windows). Then go to Java -> FindBugs, and make only "Security" is checked on the "Reporting configuration" tab's "Reported (visible) bug categories" list.

![Configuration FindBugs 1](https://raw.githubusercontent.com/wiki/find-sec-bugs/find-sec-bugs/images/eclipse/05_prefs_category_priority.png)

You can add the [Find Security Bugs plugin](http://search.maven.org/#search|gav|1|g:%22com.h3xstream.findsecbugs%22 AND a:%22findsecbugs-plugin%22) in the section **Plugins and misc. settings**.

![Configuration FindBugs 2](https://raw.githubusercontent.com/wiki/find-sec-bugs/find-sec-bugs/images/eclipse/06_prefs_add_plugin.png)

You can disable some detectors that you want to ignore.

You need to restart Eclipse at this point. The plugin will be ignored otherwise.

# 3. Running a new scan

To launch a new scan you can right-click on the target project and select "Find Bugs > Find Bugs".

![Launching FindBugs plugin](https://raw.githubusercontent.com/wiki/find-sec-bugs/find-sec-bugs/images/eclipse/07_scan_fsb.png)

The scan may take from a few seconds and up to several minutes depending on the number of classes in the project.

# 4. Review the findings (potential vulnerabilities)

Finally, you can navigate through the different findings using the **Bug Explorer** view.

![Reviewing findings](https://raw.githubusercontent.com/wiki/find-sec-bugs/find-sec-bugs/images/eclipse/08_result.png)
