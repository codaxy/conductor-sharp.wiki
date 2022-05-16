## Task Definitions

Workers are the implementation of logic behind a simple task. They are C# classes that implement the [ITaskRequestHandler](https://github.com/codaxy/conductor-sharp/blob/master/src/ConductorSharp.Engine/Interface/ITaskRequestHandler.cs) generic interface.

The two parameters are the input and output models which will be used to define the input and output keys of conductor [task definition](https://netflix.github.io/conductor/configuration/taskdef/).

## Workflow definitions
## Task Execution
### Execution Manager
### Pipeline