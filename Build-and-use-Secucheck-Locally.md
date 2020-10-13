# Build Secucheck application locally.
1. Clone "secucheck-core" project
```shell
git clone https://github.com/secure-software-engineering/secucheck-core.git
```

2. Build the "secucheck-core" project. For this, go to de/fraunhofer/iem/secucheck/analysis/releng directory in the cloned secucheck-core project and run the below command. If you have any problem building this project, please look at the "[secucheck-core](https://github.com/secure-software-engineering/secucheck-core)"
 documentation.
```shell
mvn clean install
```

3. Clone "secucheck-magpiebridge" project
```shell
git clone https://github.com/secure-software-engineering/secucheck-magpiebridge.git
```

4. Build InternalFluentTQL. For this, go to de/fraunhofer/iem/secucheck/InternalFluentTQL directory in the cloned secucheck-magpiebridge project and run the below command
```shell
mvn clean install
```

5. Build "FluentTQLMagpieBridge". For this, go to de/fraunhofer/iem/secucheck/FluentTQLMagpieBridge directory in the cloned secucheck-magpiebridge project and run the below command
```shell
mvn clean install
```

# Use the locally built secucheck in Eclipse.

1. Create a new External Tool Configuration.

In eclipse, go to External Tool Configuration settings.
Run -> External Tools -> External Tools Configurations..., then a window pops up. In that window right click on "Program" and select "New Configuration"

<p align="center">
    <img src="https://github.com/secure-software-engineering/secucheck-magpiebridge/blob/master/doc/eclipseConfig.JPG">
</p>

* give an name to configuration in Name textfield
* give the path of the java 1.8 exe file in Location textfield
* In the Arguments textfield: -jar {FluentTQLMagpieBridge with dependencies jar path}

In step 5, we built the FluentTQLMagpieBridge jar, please provide that jar path in the arguments tab. Note: It is very important that we should provide the path of an jar-with-dependecies jar file.

2. Run the configuration.

Go to, Windows -> Preferences -> Language Servers, and then click on Add button
<p align="center">
    <img src="https://github.com/secure-software-engineering/secucheck-magpiebridge/blob/master/doc/eclipseConfig1.JPG">
</p>

Once the Add button is clicked, a window will pop up, in that window, 
Expand "Text" and select "Java Source File", and then on the right side, expand "Program" and then select your configuration that we created in the step 1.

<p align="center">
    <img src="https://github.com/secure-software-engineering/secucheck-magpiebridge/blob/master/doc/eclipseConfig2.JPG">
</p>

And finally click on "Ok" and then "Apply and Close". Later, FluentTQL-MagpieBridge will open the configuration page for each opened projects. To know how to use Configuration page click [here.](https://github.com/secure-software-engineering/secucheck-magpiebridge/wiki/Tutorial-3.-FluentTQL-Magpie-Bridge-Configuration-Page.)

* Note: For testing, "de.fraunhofer.iem.secucheck.InternalFluentTQL.catalog" in the cloned "secucheck-magpiebridge" project can be used, this contains both vulnerable application as well as corresponding FluentTQL specificaitons.