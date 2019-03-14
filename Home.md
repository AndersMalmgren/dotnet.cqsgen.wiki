### Welcome to the dotnet.cqsgen wiki!

This is a small tool I did for a customers project. It takes a dll, a collection of baseclasses and outputs all concrete types as JS. It also outputs enums as objects literal and if you have concrete types referenced these will be included too. 

Start with adding the CLi tool reference to  your project

```xml
<DotNetCliToolReference Include="dotnet.cqsgen" Version="1.0.14" />
```

Also add a target to be executed

```xml
  <Target Name="BuildContracts" AfterTargets="Build">
    <Exec Command="dotnet cqsgen $(OutputPath)Core.Contracts.dll $(MSBuildProjectDirectory)\wwwroot\js\cqs.contracts.js Core.Contracts.Commands.Command;Contracts.Queries.Query" />
  </Target>
``` 

First argument is the dll holding the contracts. The second argument is output path. and third argument is a semicolon-seperated list of abstract base classes that you want to generate contracts for.