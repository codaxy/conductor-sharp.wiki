## Lambda
```
public LambdaTaskModel<ReplaceColonLambdaInput, ReplaceColonLambdaOutput> ReplaceColon { get; set; }

builder.AddTask(
   a => a.ReplaceColon ,
   b => new() { lambdaValue = b.WorkflowInput.MacAddress },
   "return { squished_mac: $.lambdaValue.toLowerCase().replaceAll(':','')}"
);
```

## Dynamic Fork-Join
## Decision/Switch
## Simple

```

public class ValidateProvisionInput : IRequest<ValidateProvisionOutput> 
{ 
    public dynamic Platform { get;set; }
    public dynamic Version { get;set; }
    public dynamic License { get;set; }
    public dynamic Template { get;set; }   
}
public class ValidateProvisionOutput { }

pubic class ValidateProvision : SimpleTaskModel<ValidateProvisionInput, ValidateProvisionOutput> { }

builder.AddTask(
    a => a.ValidateProvision,
    b =>
        new()
        {
            Platform = b.WorkflowInput.Platform,
            Version = b.WorkflowInput.Version,
            License = b.WorkflowInput.Licence,
            Template = b.WorkflowInput.Template,
        }
);
```
## Sub Workflow