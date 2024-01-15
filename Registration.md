This project provides extension methods that register API services or handle task and workflow registration.

## Conductor Client/Engine Registration
```
 services
    .AddConductorSharp(
        baseUrl: configuration.GetValue<string>("Conductor:BaseUrl"),
        apiPath: configuration.GetValue<string>("Conductor:ApiUrl"),
        preventErrorOnBadRequest: configuration.GetValue<bool>("Conductor:PreventErrorOnBadRequest")
    )
    .AddExecutionManager(
        maxConcurrentWorkers: configuration.GetValue<int>("Conductor:MaxConcurrentWorkers"),
        sleepInterval: configuration.GetValue<int>("Conductor:SleepInterval"),
        longPollInterval: configuration.GetValue<int>("Conductor:LongPollInterval"),
        domain: configuration.GetValue<string>("Conductor:WorkerDomain"),
        handlerAssemblies: typeof(Program).Assembly
    )
    .SetHealthCheckService<FileHealthService>()
    .AddPipelines(pipelines =>
    {
        pipelines.AddContextLogging();
        pipelines.AddRequestResponseLogging();
        pipelines.AddValidation();
    });

```

`AddConductorSharp` registers several services used to access Conductor API. The following interfaces can be requested via DI:
- `IAdminService`
- `IEventService`
- `IHealthService`
- `IMetadataService`
- `IQueueAdminService`
- `IWorkflowBulkService`
- `IWorkflowService`
- `ITaskService`

These interfaces correspond to Conductor Swagger sections. 

`AddExecutionManager` registers a background service that will poll Conductor for tasks handled by the application and execute them concurrently.
It allows us to write `ITaskRequstHandler`(derived from MediatR `IRequestHandler`) classes which correspond to task workers. Since library uses MediatR library to represent workers we must specify list of assemblies where all `IRequestHandler` classes are located.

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


