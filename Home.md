Workflows in conductor are JSON objects with properties specifying the workflow name, input parameters, etc. These properties are referenced across workflows and it can become hard to maintain the correctness of these definitions when updating workflow properties. Any issues with workflow definitions will be reported at workflow registration time, but not while building the workflow definition itself.

This library implements a workflow builder that attempts to solve this problem by representing workflows and workflow tasks as C# classes and using a builders to bind their inputs and outputs.

Without builder:

```
{
  "createTime": 0,
  "updateTime": 0,
  "name": "NOTIFICATION_send_to_customer",
  "description": "{\"description\":null,\"labels\":null}",
  "version": 3,
  "tasks": [
    {
      "name": "CUSTOMER_get",
      "taskReferenceName": "get_customer",
      "description": "{\"description\":null}",
      "inputParameters": {
        "customer_id": "${workflow.input.customer_id}"
      },
      "type": "SIMPLE",
      "startDelay": 0
    },
    {
      "name": "EMAIL_prepare",
      "taskReferenceName": "prepare_email",
      "description": "{\"description\":null}",
      "inputParameters": {
        "address": "${get_customer.output.address}",
        "name": "${get_customer.output.name}"
      },
      "type": "SIMPLE",
      "startDelay": 0
    }
  ],
  "inputParameters": [
    "{\"customer_id\":{\"value\":\"\",\"description\":\" (optional)\"}}"
  ],
  "schemaVersion": 2,
  "restartable": true,
  "workflowStatusListenerEnabled": true,
  "timeoutSeconds": 0
}
```

With builder:

```
builder.AddTask(
    a => a.GetCustomer,
    b => new() { CustomerId = b.WorkflowInput.CustomerId }
);

builder.AddTask(
    a => a.PrepareEmail,
    b =>
        new()
        {
            Address = b.GetCustomer!.Output.Address,
            Name = b.GetCustomer!.Output.Name
        }
);

return builder.Build(
    options =>
    {
        options.Version = 1;
        options.OwnerEmail = "example@example.local";
    }
);
```