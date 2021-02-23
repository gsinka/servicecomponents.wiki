# Base mediator features

## Commands, Queries and Events

Commands, queries and events are defined in ServiceComponents.Api package. You can use the interfaces or the coresponding abstract classes to define your requests or events.

``` csharp
public class TestCommand : Command
{
  public string Data { get; }
  
  public TestCommand(string data)
  {
    Data = data;
  }
}
```

All of them has an Id.

## Dispatch

Commands, queries and events are handled by the corresponding handlers. Dispatchers are used to route these requests to handlers.

## Handlers

Handlers are responsible to handle incoming requests or events.



