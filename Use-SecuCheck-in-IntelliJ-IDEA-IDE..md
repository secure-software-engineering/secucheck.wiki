# Use the SecuCheck in IntelliJ IDEA IDE.

## Install the MagpieBridgeLSP support plugin in IntelliJ IDEA IDE.
1. Download the [MagpieBridgeLSPSupport-1.1](https://github.com/MagpieBridge/IntelliJLSP/releases/download/v1.1/MagpieBridgeLSPSupport-1.1.zip) zip file.
2. Install the downloaded plugin (zip file) in IntelliJ as shown below and the image.

File >> Settings (Ctrl + Alt + S) >> Plugins >> Click on Settings Icon >> Install Plugin from Disk...

<p align="center">
    <img src="https://github.com/secure-software-engineering/secucheck/blob/SC-1.0.0/doc/eclipseConfig.JPG">
</p>

3. A new window pops up where you can select the file. Here, please select the MagpieBridgeLSPSupport-1.1 zip file that you downloaded in step 2 and click OK. Once installation is completed, restart the IntelliJ IDEA IDE.

## Set up the configuration for the SecuCheck
1. File >> Settings (Ctrl + Alt + S) >> MagpieBridge LSP Configuration as shown in the below image

<p align="center">
    <img src="https://github.com/secure-software-engineering/secucheck/blob/SC-1.0.0/doc/eclipseConfig.JPG">
</p>

2. Provide the Java 1.8 executable location in "JVM path" text field
3. In the "Jar file path" text-field: provide the full path of the {secucheck-magpie with dependencies jar path}

Use the "secucheck-magpie" jar from the [release](https://github.com/secure-software-engineering/secucheck/releases/tag/SC-1.1.0) or use the locally built secucheck-magpie jar with dependency jar, please provide that absolute jar path in the "Jar file path" text-field. Note: If you are using the manually built secucheck jar file, then tt is very important that we should provide the path of a jar-with-dependecies jar file.

4. Click OK
