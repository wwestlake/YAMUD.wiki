To achieve the desired behavior of driving rules engine from a higher-level abstraction and performing actions based on rule evaluation, you can organize your rules in a more modular and structured way. Here's an example of how you can refactor your rules using NRules:

```csharp
public interface IRule
{
    bool CanExecute(ActionContext context);
    void Execute(ActionContext context);
}

public class OpenChestRule : IRule
{
    public bool CanExecute(ActionContext context)
    {
        return context.Action == "Open Chest" && context.CharacterState.Inventory.Any(item => item.Name == "Silver Key");
    }

    public void Execute(ActionContext context)
    {
        if (!context.WorldState.CurrentLocation.Chest?.IsOpen)
        {
            context.WorldState.CurrentLocation.Chest.IsOpen = true;
            context.AddEvent(new ChestOpenedEvent(context.WorldState.CurrentLocation.Chest.Contents));
        }
        else
        {
            context.AddEvent(new MessageEvent("The chest is already open."));
        }
    }
}

public class ActionContext
{
    public string Action { get; set; }
    public CharacterState CharacterState { get; set; }
    public WorldState WorldState { get; set; }
    public List<IEvent> Events { get; } = new List<IEvent>();
}

public interface IEvent { }

public class ChestOpenedEvent : IEvent
{
    public object Contents { get; }

    public ChestOpenedEvent(object contents)
    {
        Contents = contents;
    }
}

public class MessageEvent : IEvent
{
    public string Message { get; }

    public MessageEvent(string message)
    {
        Message = message;
    }
}
```

In this structure:

- `IRule` interface defines the contract for rules.
- Each rule implements `IRule` and provides methods to check if it can execute (`CanExecute`) and to execute (`Execute`) the action.
- `ActionContext` contains the necessary context for rule evaluation and action execution.
- Events are raised based on rule execution results.

Now, you can instantiate your rules, evaluate them based on the action, and execute the appropriate actions based on rule evaluation. Here's a high-level example:

```csharp
public class RuleEngine
{
    private readonly IEnumerable<IRule> _rules;

    public RuleEngine(IEnumerable<IRule> rules)
    {
        _rules = rules;
    }

    public void ExecuteAction(ActionContext context)
    {
        foreach (var rule in _rules)
        {
            if (rule.CanExecute(context))
            {
                rule.Execute(context);
                return; // Assuming only one rule can execute for a given action
            }
        }
        // No rule executed, handle accordingly
    }
}
```

In your application code, you can create an instance of `RuleEngine` with the appropriate rules and then call `ExecuteAction` method to perform actions based on rule evaluation.