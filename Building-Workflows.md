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

## Sub Workflow