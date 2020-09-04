InternalFluentTQL is a domain-specific language with Java as the host language. The main purpose of the InternalFluentTQL is to facilitate the developers to specify the taint flows, and these InternalFluentTQL specifications are used in the analysis to analyze the program for the presence of the specified taint flows in the specifications.

## How does it work?
<p align="center">
    <img src="https://github.com/secure-software-engineering/secucheck-magpiebridge/blob/master/doc/FluentTQL%20Workflow.jpg">
</p>

1. The developer can specify the taint flows using the InternalFluentTQL DSL.
2. Later, these specifications are used by the FluentTQL-MagpieBridge and give these specifications to the taint analysis based on soot.
3. This analysis analyzes the project for the presence of the taint flows and reports it in the IDE.
Users can configure the analysis using the FluentTQL-MagpieBridge configuration page.