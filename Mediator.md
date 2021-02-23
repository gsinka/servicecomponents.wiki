# Base mediator features

## Commands, Queries and Events

Commands, queries and events are defined in *ServiceComponents.Api* package. You can use the interfaces or the corresponding abstract classes to define your requests or events.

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

All of them has an Id. In case of no id provided the base class will generate a unique one.

## Handlers

Handlers are responsible to handle incoming requests or events and defined in *ServiceComponenets.Application* package. One can use the interfaces or the provided abstract classes.

``` csharp
public class TestCommandHandler : IHandleCommand<TestCommand>
{
    public Task HandleAsync(TestCommand command, CancellationToken cancellationToken = default)
    {
        // ...
    }
}
```

If you're using the base class you get also some helper functions and components.

``` csharp
public class TestCommandHandler : CommandHandler<TestCommand>
{
    public TT(ILogger log, ICorrelation correlation, ISendQuery querySender, IPublishEvent eventPublisher) : base(log, correlation, querySender, eventPublisher)
    {
    }

    override public Task HandleAsync(TestCommand command, CancellationToken cancellationToken = default)
    {
        // ...
    }
}
```



