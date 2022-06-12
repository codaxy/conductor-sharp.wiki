This project makes use of the *Autofac* library to handle dependency injection and provides some extension methods to handle task and workflow registration.

## Conductor Client/Engine Background Service
Extension methods for the container builder provide a way to add ConductorSharp task, worker registration and task polling to you project in just a few lines.
```
public void ConfigureContainer(ContainerBuilder builder)
{
    ...
    builder.AddWorkflowEngine(
            baseUrl: Configuration.GetValue<string>("ConductorConfig:BaseUrl"),
            apiPath: Configuration.GetValue<string>("ConductorConfig:ApiUrl"),
        )
        .AddExecutionManager(
            maxConcurrentWorkers: Configuration.GetValue<int>("ConductorConfig:MaxConcurrentWorkers"),
            sleepInterval: Configuration.GetValue<int>("ConductorConfig:SleepInterval"),
            longPollInterval: Configuration.GetValue<int>("ConductorConfig:LongPollInterval"),
            domain: Configuration.GetValue<string>("ConductorConfig:WorkerDomain")
        );
}
```
These extension methods will add a background service that will poll conductor for tasks handled by the application and execute them concurrently.

## Task/Wokflow Registration
Registering of tasks and workflows to conductor is done by registering the workflow and worker classes to dependency injection. At runtime all the registrations are resolved and requests are made to Conductor to add the workflows and tasks.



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


