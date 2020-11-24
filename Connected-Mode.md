# Overview
You can connect SonarLint to SonarQube >= 6.7 or SonarCloud to aim at having consistent issues reported on both sides.

Features when connected mode is used:
* use the same analyzers than the server, assuming they are supported in SonarLint
* use the same quality profile (same rules activation, parameters, severity, ...)
* reuse some settings defined on the server (rule exclusions, analyzer parameters, ...)
* automatically suppress issues that are marked as _Won’t Fix_ or _False Positive_ on the server

Note: connected mode does not push issues to the server. Rather, its purpose is to configure the IDE so that it uses the same settings as the server.

# Configure a connection

A connection is the set of informations needed to communicate with the SonarQube server or SonarCloud (URL, credentials, ...).

## Configure a connection to a SonarQube server

1. Open IntelliJ settings, find the SonarLint entry, and click on the `+` to open the connection wizard:
[[images/connected/global_settings_add_connection.png|alt=New Connection]]


2. Enter a name for this connection, select _SonarQube_ and click on the _Next_ button:

TODO

3. Enter your SonarQube server URL:

TODO

4. Choose the authentication method:
* Token: generate a token on [SonarQube](https://docs.sonarqube.org/latest/user-guide/user-token/), to be used by SonarLint as authentication method. This is the preferred way to avoid the risk to compromise your username/password.
* Username + Password: use directly your SonarQube credentials (not recommended)

TODO

5. Enter your token or username/password

## Configure a connection to SonarCloud

4. Generate a token on [SonarCloud](https://sonarcloud.io/documentation/user-guide/user-token/), to be used by SonarLint as authentication method.

# Configure project(s) binding

# Troubleshooting

## Why I have some issues reported on SonarQube/SonarCloud but not in SonarLint?

TODO: copy from the FAQ

## SSL/proxy issues