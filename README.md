# BumaSoft.QuestBoard

> Post the quest on the board, let others handle it.

QuestBoard is a small implementation of the Mediator pattern for .NET. Instead of calling services directly, your code sends a message (a "quest") through a bus, and the bus delivers it to the handler registered for that message type. Senders and handlers stay decoupled, and handlers are resolved through `Microsoft.Extensions.DependencyInjection`, so they can take their own dependencies via constructor injection.

## Features

- **Four handler shapes**: synchronous or asynchronous, with or without a response
  (`IHandler<TMessage>`, `IHandler<TMessage, TResponse>`, `IHandlerAsync<TMessage>`, `IHandlerAsync<TMessage, TResponse>`).
- **Single entry point**: `IBus.SendAsync` for every message; when both an async and a sync handler exist for the same message, the async one is used.
- **Dependency injection integration**: one `AddQuestBoard()` call registers the bus, with a fluent configuration for handlers.
- **Assembly scanning**: register every handler found in one or more assemblies.
- **Replaceable bus**: plug in your own `IBus` implementation with `UseBus<TBus>()`.
- **Clear failures**: sending a message with no registered handler throws an `InvalidOperationException` naming the message type.

## Installation

The package is published on NuGet as `BumaSoft.QuestBoard` and targets **.NET 10**.

```bash
dotnet add package BumaSoft.QuestBoard
```

## Usage

### 1. Define a message and its handler

```csharp
using BumaSoft.QuestBoard.Abstractions;

public class SlayDragon
{
    public required string DragonName { get; set; }
}

public class SlayDragonResult
{
    public required string Report { get; set; }
}

public class SlayDragonHandler : IHandlerAsync<SlayDragon, SlayDragonResult>
{
    public async Task<SlayDragonResult> Handle(SlayDragon message, CancellationToken cancellationToken = default)
    {
        await Task.Delay(100, cancellationToken); // the fight takes a while
        return new SlayDragonResult { Report = $"{message.DragonName} has been slain." };
    }
}
```

### 2. Register QuestBoard

```csharp
using BumaSoft.QuestBoard.DependencyInjection;

// Register handlers one by one...
services.AddQuestBoard(config => config
    .AddHandlerAsync<SlayDragon, SlayDragonResult, SlayDragonHandler>());

// ...or scan an assembly for every handler it contains.
services.AddQuestBoard(config => config
    .AddHandlersFromAssembly(typeof(SlayDragonHandler).Assembly));
```

To scan several assemblies at once, use `AddHandlersFromAsseblies(Assembly[])`.
Handlers and the bus are registered with a **scoped** lifetime.

### 3. Send the quest

```csharp
using BumaSoft.QuestBoard.Abstractions;

public class Tavern(IBus bus)
{
    public async Task<string> PostQuest()
    {
        var result = await bus.SendAsync<SlayDragon, SlayDragonResult>(
            new SlayDragon { DragonName = "Smaug" });

        return result.Report;
    }
}
```

Messages without a response are sent with the single-type-argument overload, `bus.SendAsync(message)`.

### Registration reference

| Handler interface | Registration method |
| --- | --- |
| `IHandler<TMessage>` | `AddHandler<TMessage, THandler>()` |
| `IHandler<TMessage, TResponse>` | `AddHandler<TMessage, TResponse, THandler>()` |
| `IHandlerAsync<TMessage>` | `AddHandlerAsync<TMessage, THandler>()` |
| `IHandlerAsync<TMessage, TResponse>` | `AddHandlerAsync<TMessage, TResponse, THandler>()` |

### Custom bus

```csharp
services.AddQuestBoard(config => config.UseBus<MyCustomBus>());
```

`MyCustomBus` must implement `IBus`. It is registered under both its own type and `IBus`, resolving to the same instance within a scope.

## License

Distributed under the [MIT License](LICENSE).
