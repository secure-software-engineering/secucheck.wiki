# Use the SecuCheck in Eclipse.

1. Create a new External Tool Configuration.

In eclipse, go to External Tool Configuration settings.
Run -> External Tools -> External Tools Configurations..., then a window pops up. In that window right click on "Program" and select "New Configuration"

<p align="center">
    <img src="https://github.com/secure-software-engineering/secucheck/blob/SC-1.0.0/doc/eclipseConfig.JPG">
</p>

* give a name to the configuration in Name text-field
* give the path of the java 1.8 executable file in Location text-field
* In the Arguments text-field: -jar {secucheck-magpie with dependencies jar path}

Use the secucheck-magpie jar from the [release](https://github.com/secure-software-engineering/secucheck/releases/tag/SC-1.1.0) or use the locally built secucheck-magpie jar with dependency jar, please provide that jar path in the arguments tab. Note: It is very important that we should provide the path of an jar-with-dependecies jar file.

2. Run the configuration.

Go to, Windows -> Preferences -> Language Servers, and then click on Add button. If you do not have Language Servers plugin, then install the new software in Eclipse using the link install lsp4e - http://download.eclipse.org/lsp4e/releases/latest/ 
<p align="center">
    <img src="https://github.com/secure-software-engineering/secucheck-magpiebridge/blob/master/doc/eclipseConfig1.JPG">
</p>

Once the Add button is clicked, a window will pop up, in that window, 
Expand "Text" and select "Java Source File", and then on the right side, expand "Program" and then select the configuration that we created in step 1.

<p align="center">
    <img src="https://github.com/secure-software-engineering/secucheck/blob/SC-1.0.0/doc/eclipseConfig2.JPG">
</p>

And finally, click on "Ok" and then "Apply and Close". Later, FluentTQL-MagpieBridge will open the configuration page for each opened project. To know how to use the Configuration page click [here.](https://github.com/secure-software-engineering/secucheck/wiki/Tutorial-2.-FluentTQL-Magpie-Bridge-Configuration-Page.)

### Note:
If a console pops up every time, then please disable the focusing on console option. Please refer to this [link](https://georgik.rocks/how-to-disable-stealing-of-focus-by-console-in-eclipse/) to disable those options.