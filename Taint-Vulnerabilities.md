# Overview

Taint vulnerabilities are a type of [security-related rules](https://docs.sonarqube.org/latest/user-guide/security-rules/), that can be raised by both SonarCloud and SonarQube (starting with Developer Edition).

Due to technical limitations, SonarLint for IntelliJ can not raise such issues on local analysis.
Nevertheless, it is possible for a project to display within the IDE vulnerabilities detected by SonarQube/SonarCloud.

# Prerequisites

* You need to bind to SonarCloud or SonarQube Developer Edition (or higher) 8.6+
* Only issues detected on the main branch will be displayed in the IDE
* Only issues detected on open files will be displayed in the IDE

# How to display taint vulnerabilities in IntelliJ

1. [Bind your project to SonarQube/SonarCloud](Bind-to-SonarQube-or-SonarCloud.md)
2. Open the SonarLint tool window and select the _Taint Vulnerabilities_ tab
3. The tab should display the list of taint vulnerabilities that are present on open files.