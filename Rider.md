# SonarLint in Rider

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
* solutions mixing "new" and "old" projects are unsupported. Depending on the value of `sonar.cs.internal.useNet6` (see [Advanced Configuration](#advanced-configuration)), only supported projects will be loaded and have issues reported

## Advanced configuration

We aim at making SonarLint easy to use, and smart enough to avoid manual configuration. Unfortunately, we are not there yet for Rider. So here are a few properties you can set to tune embedded OmniSharp behavior:
| Analysis Property  | Default value | Description |
| ------------- | ------------- | ------------- |
| `sonar.cs.internal.useNet6`  | `true`  | Use the modern Net 6 build of OmniSharp. If you are working with a Mono solution on Linux/Unix, or with an old NET Framework solution on Windows (< 4), set it to `false` |
| `sonar.cs.internal.loadProjectsOnDemand`  | `false`  | By default the all projects of the solution will be loaded. This ensure maximum rules accuracy. For very big solutions that take too long to load, change this to `true`. |
| `sonar.cs.internal.startupTimeout`  | `60`  | Maximum waiting time (in seconds) for OmniSharp to start |
| `sonar.cs.internal.loadProjectsTimeout`  | `60`  | Maximum waiting time (in seconds) for OmniSharp to load all projects (only relevant if `sonar.cs.internal.loadProjectsOnDemand` is `false` |

To define those properties, go to SonarLint Project Settings:

![Analysis Properties](images/rider/project_settings_analysis_props.png "Analysis Properties")

## Reporting issues

We are interested by your [feedback](https://community.sonarsource.com/c/sl/fault/6). In case of issue, please share:
* your version of Rider
* your project/solution target and type (.NET Core, .NET Framework, ASP, Unity, ...)
* the version of SonarLint you installed
* SonarLint + OmniSharp logs: in the SonarLint console, you have to [enable verbose/analysis logs](Troubleshooting)