# SonarLint in Rider

:construction: 

We have started support of SonarLint in Rider. :warning:  This is not super mature yet.

## Background

SonarSource C# analyzer is written as a Roslyn analyzer. We leverage [OmniSharp](https://github.com/OmniSharp/omnisharp-roslyn) project (the language server used by VSCode) as a "runner" for our analyzer.

## Supported Features

* 3 major OSes: Windows x64, Linux x64, MacOSX
* Loading of C# projects type supported by VSCode C# (.NET Core, .NET Framework, Unity, ...)
* Analyze on the fly
* Analyze the entire solution (may be slow, as files are analyzed one at a time)
* Display of rules descriptions
* Setting up connected mode

## Missing features, known limitations

* no VB.NET support (let us know if you are interested)
* big solutions can take a lot of time to load/consume a lot of resources (see [Advanced Configuration](#advanced-configuration) section)
* if you have a `~/.omnisharp/omnisharp.json` configuration file, it will conflict with SonarLint. Please remove it.

## Advanced configuration

We aim at making SonarLint easy to use, and smart enough to avoid manual configuration. Unfortunately, we are not there yet for Rider. So here are a few properties you can set to tune embedded OmniSharp behavior:
| Property  | Default value | Description |
| ------------- | ------------- | ------------- |
| sonar.cs.internal.useNet6  | true  | Use the modern Net 6 build of OmniSharp. If you are working with a Mono solution, or old NET Framework solution on Windows (< 4),try setting it to false |


## Reporting issues

We are interested by your [feedback](https://community.sonarsource.com/c/sl/fault/6). In case of issue, please share:
* your version of Rider
* your project/solution target and type (.NET Core, .NET Framework, ASP, Unity, ...)
* the version of SonarLint you installed
* SonarLint + OmniSharp logs: in the SonarLint console, you have to [enable verbose/analysis logs](Troubleshooting)