### Welcome to the dotnet.cqsgen wiki!

This is a small tool I did for a customers project. It takes a dll, a collection of baseclasses and outputs all concrete types as JS/ts. It also outputs enums as objects literal and if you have concrete types referenced these will be included too. 

Start with adding a tool manifest if you do not have one

`dotnet new tool-manifest`

After that install the cqsgen tool

`dotnet tool install cqsgen`

Also add a target to be executed

```xml
  <Target Name="BuildContracts" AfterTargets="Build">
    <Exec Command="dotnet tool restore --ignore-failed-sources" />
    <Exec Command="dotnet dotnet-cqsgen $(OutputPath)Core.Contracts.dll $(MSBuildProjectDirectory)\wwwroot\js\cqs.contracts.js Core.Contracts.Commands.Command;Contracts.Queries.Query" />
  </Target>
``` 

First argument is the dll holding the contracts. The second argument is output path. and third argument is a semicolon-seperated list of abstract base classes that you want to generate contracts for.

### Output

The output looks like this. 

```javascript
(function() {
   window.Core = (window.Core || {});
   window.Core.Contracts = (window.Core.Contracts || {});
   window.Core.Contracts.Queries = (window.Core.Contracts.Queries || {});
   window.Core.Contracts.Queries.Payments = (window.Core.Contracts.Queries.Payments || {});
   window.Core.Contracts.Rest = (window.Core.Contracts.Rest || {});

   Core.Contracts.Rest.PaymentStatus = {
      WaitingApproval: 0, 
      Approved: 1, 
      Cancelled: 3, 
      Error: 4
   };
   Core.Contracts.Queries.Payments.PaymentsQuery=function(status) {
      this.status = status;
   };
   Core.Contracts.Queries.Payments.PaymentsQuery.constructor.type="Core.Contracts.Queries.Payments.PaymentsQuery";
})();
```

We ensure we do not overwrite any closures and that Visual studio code completion can pick up the types (Only tested with Resharper). We also add the type to the constructor. This way you can query the type in your service layer something like

```javascript
sendQuery: function(query) {
   $.ajax({type: query.constructor.type, data: query}); 
}

service.sendQuery(new Core.Contracts.Queries.Payments.PaymentsQuery(Core.Contracts.Rest.PaymentStatus.Approved);
```

### Typescript
Added typescript support in 1.0.15. if extension .ts is used the tool will assume typescript output. Example output

```typescript
namespace Core.Contracts.Rest {
    export enum PaymentStatus {
        WaitingApproval = 0,
        Approved = 1,
        Cancelled = 3,
        Error = 4,
    }
}
namespace Core.Contracts.Queries.Payments {
    export class PaymentsQuery {
        status: Rest.PaymentStatus;
        constructor(status:Rest.PaymentStatus) {
                this.status=status;
        }
    }
    PaymentsQuery["type"]="Core.Contracts.Queries.Payments.PaymentsQuery";
}
```

It appends the type name to the constructor you can access it like
```typescript
instance.constructor["type"]
```

**Deprecated CLI Tool**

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

