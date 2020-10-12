# Build Secucheck application.
1. Clone "secucheck-core" project
```shell
git clone https://github.com/secure-software-engineering/secucheck-core.git
```

2. Build the "secucheck-core" project. For this, go to de/fraunhofer/iem/secucheck/analysis/releng directory and run the below command. If you have any problem building this project, please look at the ["secucheck-core"](https://github.com/secure-software-engineering/secucheck-magpiebridge/wiki/About-FluentTQL-DSL)
 documentation.
```shell
mvn clean install
```

3. Clone "secucheck-magpiebridge" project"
```shell
git clone https://github.com/secure-software-engineering/secucheck-magpiebridge.git
```

4. Build InternalFluentTQL. For this, go to de/fraunhofer/iem/secucheck/InternalFluentTQL directory and run the below command
```shell
mvn clean install
```

5. Build "FluentTQLMagpieBridge". For this, go to de/fraunhofer/iem/secucheck/FluentTQLMagpieBridge directory and run the below command
```shell
mvn clean install
```