## Workflow Builder

Workflows are built by inheriting the *Workflow* class and overriding the *GetDefinition* method. This method should make use of the *WorkflowDefinitionBuilder* to programatically build up the workflow definition. 

In some cases (when dealing with legacy workflows, or in cases where the builder does not yet support a specific feature of conductor) the definition can be read from a file, or by instantiating the task definition object manually. This approach should be used as a last option since it does not provide any compile time error checks.

```
public abstract class Workflow<TInput, TOutput> : ITypedWorkflow
        where TInput : WorkflowInput<TOutput>
        where TOutput : WorkflowOutput
{
    public TInput WorkflowInput { get; set; }
    public TOutput WorkflowOutput { get; set; }
    public WorkflowId Id { get; set; }

    public abstract WorkflowDefinition GetDefinition();
}
...
public override WorkflowDefinition GetDefinition()
{
   var builder = new WorkflowDefinitionBuilder<ExampleWorkflow>();
   ...
   return builder.Build(options => options.Version = 1);
}
```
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