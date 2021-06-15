# SonarLint in Rider

:construction: 

We have started experimenting support of SonarLint in Rider. :warning:  This is an Alpha phase, not production ready yet.

## Background

SonarSource C# analyzer is written as a Roslyn analyzer. In order to "execute" our analyzer, people can use it directly in their [solution](https://www.jetbrains.com/help/rider/Using_NET_Compiler_Analyzers.html), but in this case issues will be reported together with compiler errors/warnings, and there will be no SonarLint feature.
In order to take control on the execution and display of issues, we have to "execute" analyzer on our side. Our plan is to leverage [OmniSharp](https://github.com/OmniSharp/omnisharp-roslyn) project (the language server used by VSCode) as a "runner" for our analyzer.

## Supported Features

* 3 major OSes: Windows x64, Linux x64, MacOSX
* Loading any project type supported by VSCode C# (.NET Core, .NET Framework)
* Analyze on the fly
* Analyze the entire solution (may be slow)
* Display rules descriptions
* Setting up connected mode (but no non default rules activation, so it has limited interest)

## Missing features, known limitations

* non default rules activation
* support of .NET Framework projects on MacOSX/Linux may not work
> This project targets .NET version that requires reference assemblies that do not ship with OmniSharp out of the box (e.g. .NET Framework). The most common solution is to make sure Mono is installed on your machine (https://mono-project.com/download/) and that OmniSharp is started with that Mono installation (e.g. "omnisharp.useGlobalMono":"always" in C# Extension for VS Code).