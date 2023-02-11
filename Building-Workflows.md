## Lambda/Inline

**Currently the library produces LAMBDA tasks, newer versions of conductor transformed this to INLINE tasks.**

LAMBDA Task executes specified Javascript code (for the example task there is no javascript specified, it should be the last parameter of the `AddTask` method). The result of the Javascript statement will be the output of the Workflow task, as `some_task.output.result`. The input parameter from this example would be accessible in the Javascript expression as `$.input`.
```csharp
public LambdaTaskModel<StringTaskInput, StringTaskOutput> StringTask { get; set; }

public override void BuildDefinition()
{
    _builder.AddTask(
        wf => wf.StringTask,
        wf =>
            new()
            {
                Input =
                    1
                    + "Str_"
                    + "2Str_"
                    + wf.WorkflowInput.Input
                    + $"My input: {wf.WorkflowInput.Input}"
                    + NamingUtil.NameOf<StringAddition>()
                    + 1
            },
        ""
    );
}
```
## Dynamic Fork-Join
```
public DynamicForkJoinTaskModel DynamicForkJoin { get; set; }

builder.AddTask(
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
```
public DecisionTaskModel ShouldRevertClassUpdateDecision { get;set; }

builder.AddTask(
    a => a.ShouldRevertClassUpdateDecision,
    b => new() { CaseValueParam = "${original_workflow_tasks.output.tasks.update_class.status}" },
    (
        "COMPLETED",
        c =>
            c.WithTask(
                    d => d.RevertRegistryChange,
                    e =>
                        new()
                        {
                            Class = "${original_workflow_tasks.output.tasks.get_info.outputData.class}",
                            ServiceId = "${original_workflow_tasks.output.tasks.get_info.outputData.id}",
                        }
                )
                .WithTask(d => d.Wait, e => new() { Minutes = 1 })
    )
);
```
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

public ValidateProvision ValidateProvision { get;set; }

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
```
public class ProvisionServiceInput : IRequest<ProvisionServiceOutput> 
{
    public dynamic Context { get;set }
    public dynamic ServiceSpecification { get;set }
}

public class ProvisionServiceOutput { }

public class ProvisionService  : SubWorkflowTaskModel<ProvisionServiceInput, ProvisionServiceOutput> { }

public ProvisionService ProvisionService { get;set; }

builder.AddTask(
    a => a.ProvisionService,
    b => new() { Context = b.WorkflowInput.Context, ServiceSpecification = b.WorkflowInput.Specification }
);
``` 