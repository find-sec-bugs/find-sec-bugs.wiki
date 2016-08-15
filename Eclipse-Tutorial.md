Don't hesitate to correct grammar mistakes or unclear section. Specially those broken images lol

# 1. Installation of FindBugs plugin

You can find the Eclipse FindBugs plugin in the marketplace.

![Eclipse Marketplace](http://imageshack.us/a/img836/2601/01marketplace.png)

Once the installation is complete, you need to restart Eclipse.

# 2. Configuration

The recommended configuration to use with **Find Security Bugs** is to limit the scan to **Security** only bug detectors. Go to Eclipse -> Preferences (Mac) or Window -> Preferences (Windows). Then go to Java -> FindBugs, and make only "Security" is checked on the "Reporting configuration" tab's "Reported (visible) bug categories" list.

![Configuration FindBugs 1](http://imageshack.us/a/img594/9894/03config1.png)

You can add the [Find Security Bugs plugin](http://search.maven.org/#search|gav|1|g:%22com.h3xstream.findsecbugs%22 AND a:%22findsecbugs-plugin%22) in the section **Plugins and misc. settings**.

![Configuration FindBugs 2](http://imageshack.us/a/img145/2288/04config2.png)

You can disable some detectors that you want to ignore.

![Configuration FindBugs 3](http://imageshack.us/a/img194/8251/05config3.png)

You need to restart Eclipse at this point. The plugin will be ignored otherwise.

# 3. Running a new scan

To launch a new scan you can right-click on the target project and select "Find Bugs > Find Bugs".

![Launching FindBugs plugin](http://imageshack.us/a/img846/945/06launch.png)

The scan may take from a few seconds and up to several minutes depending on the number of classes in the project.

![Progress scan](http://imageshack.us/a/img543/6901/07scanning.png)

# 4. Review the findings (potential vulnerabilities)

Finally, you can navigate through the different findings using the **Bug Explorer** view.

![Reviewing findings](http://imageshack.us/a/img13/1636/09codeview.png)
