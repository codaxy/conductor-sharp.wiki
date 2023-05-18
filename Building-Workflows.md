## Lambda/Inline

*Currently the library produces LAMBDA tasks, newer versions of conductor transformed this to INLINE tasks*

LAMBDA Task executes specified Javascript code, which should be the last parameter of the `AddTask` method. The result of the Javascript statement will be the output of the Workflow task, as `some_task.output.result`. The `MacAddress` property of the `ValidateMacInput` input class from this example would be accessible in the Javascript expression as `$.mac_address`.
```csharp
public LambdaTaskModel<ValidateMacInput, ValidateMacOutput> MacValidateTask { get; set; }

public override void BuildDefinition()
{
    _builder.AddTask(
        wf => wf.MacValidateTask ,
        wf =>
            new()
            {
                MacAddress = wf.WorkflowInput.MacAddress.
            },
        "return { transformed_mac : $.mac_address.toLowerCase().replaceAll(':','')}"
    );
}
```

## Dynamic Fork-Join

As per the Conductor docs: 

>A Fork operation in conductor, lets you run a specified list of other tasks or sub workflows in parallel after the fork task. A fork task is followed by a join operation that waits on the forked tasks or sub workflows to finish. The JOIN task also collects outputs from each of the forked tasks or sub workflows.
>
>In a regular fork operation (FORK_JOIN task), the list of tasks or sub workflows that need to be forked and run in parallel are already known at the time of workflow definition creation time. However, there are cases when that list can only be determined at run-time and that is when the dynamic fork operation (FORK_JOIN_DYNAMIC task) is needed.
>
> There are three things that are needed to configure a FORK_JOIN_DYNAMIC task.
>
> 1. A list of tasks or sub-workflows that needs to be forked and run in parallel.
> 2. A list of inputs to each of these forked tasks or sub-workflows
> 3. A task prior to the FORK_JOIN_DYNAMIC tasks outputs 1 and 2 above that can be wired in as in input to the FORK_JOIN_DYNAMIC tasks

The library simplifies the construction of dynamic fork joins by adding both the `FORK_JOIN_DYNAMIC` and the `JOIN` tasks using one builder. The `DynamicTasks` and `DynamicTasksI` parameters are provided by other Tasks or Workflows, and are bound to the `DynamicForkJoin` Workflow task.
```csharp
public DynamicForkJoinTaskModel DynamicForkJoin { get; set; }

_builder.AddTask(
    a => a.DynamicForkJoin,
    b =>
        new()
        {
            DynamicTasks = b.PrepareDynamicProvisionTasks.Output.DynamicTasks,
            DynamicTasksI = b.PrepareDynamicProvisionTasks.Output.DynamicTasksI
        }
);
```
## Decision/Switch
```csharp
public DecisionTaskModel ShouldRevertClassUpdateDecision { get;set; }
public TerminateTaskModel TerminateWorkflow { get;set; } 

_builder.AddTask(
    a => a.ShouldRevertClassUpdateDecision,
    b => new() { CaseValueParam = "${original_workflow_tasks.output.tasks.update_class.status}" },
    new()
    {
        ["COMPLETED"] = c =>
        {
            c.AddTask(
                d => d.RevertRegistryChange,
                e =>
                    new()
                    {
                        Class = "${original_workflow_tasks.output.tasks.get_info.outputData.class}",
                        ServiceId =
                            "${original_workflow_tasks.output.tasks.get_info.outputData.id}",
                    }
            );
            c.AddTask(d => d.Wait, e => new() { Minutes = 1 });
        },
        DefaultCase = c =>
        {
            c.AddTask(
                d => d.TerminateWorkflow,
                e =>
                    new()
                    {
                        TerminationStatus = TerminationStatus.Completed,
                        WorkflowOutput = new { Message = "Class update was not reverted" }
                    }
            );
        }
    }
);

```
## Simple
```csharp
public EmailPrepareV1 EmailPrepare { get; set; }

public override void BuildDefinition()
{
    _builder.AddTask(
        wf => wf.EmailPrepare,
        wf =>
            new()
            {
                Address = $"{wf.WorkflowInput.FirstInput},{wf.WorkflowInput.SecondInput}",
                Name = $"Workflow name: {NamingUtil.NameOf<StringInterpolation>()}"
            }
    );

    _builder.SetOutput(a => new() { EmailBody = a.EmailPrepare.Output.EmailBody });
}
```
## Sub Workflow
```csharp
public class ProvisionServiceInput : IRequest<ProvisionServiceOutput> 
{
    public dynamic Context { get;set }
    public dynamic ServiceSpecification { get;set }
}

public class ProvisionServiceOutput { }

public class ProvisionService  : SubWorkflowTaskModel<ProvisionServiceInput, ProvisionServiceOutput> { }

public ProvisionService ProvisionService { get;set; }

_builder.AddTask(
    a => a.ProvisionService,
    b => new() { Context = b.WorkflowInput.Context, ServiceSpecification = b.WorkflowInput.Specification }
);
``` 
## Terminate 
```
public DecisionTaskModel DecisionTask { get; set; }
public TerminateTaskModel DecisionTerminate { get; set; }

_builder.AddTask(
    wf => wf.DecisionTask,
    wf => new() { CaseValueParam = "value" },
    new()
    {
        ["value"] = builder =>
            builder.AddTask(
                wf => wf.DecisionTerminate,
                wf =>
                    new()
                    {
                        WorkflowOutput = new { Property = "Test" },
                        TerminationStatus = TerminationStatus.Completed
                    }
            )
    }
);

```