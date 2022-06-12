Registering of tasks and workflows to conductor is done by registering the workflow and worker classes to dependency injection. At runtime all the registrations are resolved and requests are made to Conductor to add the workflows and tasks.

This project makes use of the *Autofac* library to handle dependency injection and provides some extension methods to handle task and workflow registration.

```
protected override void Load(ContainerBuilder builder)
{
    base.Load(builder);
    builder.RegisterWorkerTask<ExampleTaskOne>();
    builder.RegisterWorkerTask<ExampleTaskTwo>(
    options =>
    {
        options.ConcurrentExecLimit = 1;
    });
    builder.RegisterWorkflow<ExampleWorkflowOne>();
    builder.RegisterWorkflow<ExampleWorkflowTwo>();
}
```
## Naming
Workflow and task names are generated from class names, or using the *OriginalName* custom attribute.

```
[OriginalName("EMAIL_prepare")]
public class PrepareEmailHandler : ITaskRequestHandler<PrepareEmailRequest, PrepareEmailResponse>
{
```


