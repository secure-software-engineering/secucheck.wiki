# Use the SecuCheck in Eclipse.

1. Create a new External Tool Configuration.

In eclipse, go to External Tool Configuration settings.
Run -> External Tools -> External Tools Configurations..., then a window pops up. In that window right click on "Program" and select "New Configuration"

<p align="center">
    <img src="https://github.com/secure-software-engineering/secucheck/blob/SC-1.0.0/doc/eclipseConfig.JPG">
</p>

* give a name to configuration in Name textfield
* give the path of the java 1.8 executable file in Location textfield
* In the Arguments textfield: -jar {secucheck-magpie with dependencies jar path}

Use the secucheck-magpie jar from the [release](https://github.com/secure-software-engineering/secucheck/releases/tag/SC-1.1.0) or use the locally built secucheck-magpie jar with dependency jar, please provide that jar path in the arguments tab. Note: It is very important that we should provide the path of an jar-with-dependecies jar file.

2. Run the configuration.

Go to, Windows -> Preferences -> Language Servers, and then click on Add button
<p align="center">
    <img src="https://github.com/secure-software-engineering/secucheck-magpiebridge/blob/master/doc/eclipseConfig1.JPG">
</p>

Once the Add button is clicked, a window will pop up, in that window, 
Expand "Text" and select "Java Source File", and then on the right side, expand "Program" and then select your configuration that we created in the step 1.

<p align="center">
    <img src="https://github.com/secure-software-engineering/secucheck/blob/SC-1.0.0/doc/eclipseConfig2.JPG">
</p>

And finally click on "Ok" and then "Apply and Close". Later, FluentTQL-MagpieBridge will open the configuration page for each opened projects. To know how to use Configuration page click [here.](https://github.com/secure-software-engineering/secucheck-magpiebridge/wiki/Tutorial-3.-FluentTQL-Magpie-Bridge-Configuration-Page.)

* Note: For testing, "de.fraunhofer.iem.secucheck.InternalFluentTQL.catalog" in the cloned "secucheck-magpiebridge" project can be used, this contains both vulnerable application as well as corresponding FluentTQL specificaitons.