## Game Engine - Command Execution and State Management

This document describes the `GameEngine` class, a core component responsible for handling player and bot actions, updating game state, and generating events in your MUD game built with C#. It leverages the NRules library for rule-based decision making.

### Functionality

The `GameEngine` class performs the following key tasks:

1. **Executes Game Commands:** It receives gameplay commands from users and automations (bots), triggering the appropriate actions.
2. **Manages Game State:** It maintains the current state of the game world, including player information, environment details, and other relevant data.
3. **Enforces Rules:** It utilizes NRules to evaluate game rules associated with each command and determine if the action is allowed based on the current state and player.
4. **Performs Actions:** If a rule permits an action, the engine executes the necessary steps defined within the rule. These actions might modify the game state, generate events, or perform other game logic.

### Implementation Details

Here's a breakdown of the core functionalities within the `GameEngine` class:

**Dependencies:**

- **NRules:** A rule engine library for defining game logic as a set of rules.
- **IRuleRepository:** An interface representing the mechanism to access NRules definitions for different commands within your game.
- **GameState:** A class encapsulating the current state of the game world, including player information, environment details, and other relevant data.

**`ExecuteCommand` Method:**

This method is the entry point for processing player and bot actions. It takes two arguments:

- `command (string)`: The specific command string issued by the player or bot.
- `playerId (string)`: The unique identifier of the player who issued the command.

**Command Validation (Optional):**

(You can optionally add logic here to validate the command format or player permissions before proceeding with rule evaluation.)

**Retrieving Rules:**

The engine retrieves the NRules defined for the specific command using the `IRuleRepository`. These rules encapsulate the game logic for handling that particular command.

**Evaluating Rules:**

The retrieved rules are evaluated against the current game state (`_state`) and player ID using an `IRuleExecutionContext` object. This context provides information about the current game situation and the player involved.

**Processing Activation Results:**

NRules returns activation results for each evaluated rule. The engine iterates through these results. If a rule's evaluation result is `ActivationResult.Succeeded`, it means the rule fired successfully based on the current state and player. In that case, the actions associated with that rule are executed.

**Executing Actions:**

The `ExecuteAction` method takes an action and the execution context as input. It checks if the action is conditional (`IConditionalAction`). If so, the condition defined within the rule is evaluated before execution. This allows for rule-based decisions within the action itself.

**Updating Game State:**

After action execution, the game state is updated using the action's `UpdateState` method. This method might modify the `GameState` object based on the logic defined within the action.

**Remember:** This is a simplified example to illustrate the concept. You'll need to customize it to fit your specific game's rules, state representation, and NRules configuration. NRules offers a powerful and flexible way to define complex game logic using a rule-based approach.
```csharp
public class GameEngine
{
    private readonly IRuleRepository _ruleRepository;
    private GameState _state;

    public GameEngine(IRuleRepository ruleRepository, GameState initialState)
    {
        _ruleRepository = ruleRepository;
        _state = initialState;
    }

    public void ExecuteCommand(string command, string playerId)
    {
        // 1. Validate command (optional)
        // You can add logic here to validate the command format or player permissions

        // 2. Retrieve rules for the command
        var rules = _ruleRepository.GetRulesForCommand(command);

        // 3. Evaluate rules against current state and player
        var context = new RuleExecutionContext(_state, playerId);
        var activationResults = _ruleRepository.Session.Activate(rules, context);

        // 4. Process activation results
        foreach (var result in activationResults)
        {
            if (result.EvaluationResult == ActivationResult.Succeeded)
            {
                // Apply rule actions if the rule fired
                foreach (var action in result.Rule.Actions)
                {
                    ExecuteAction(action, context);
                }
            }
        }
    }

    private void ExecuteAction(IAction action, RuleExecutionContext context)
    {
        // 5. Execute action based on its type (conditional or unconditional)
        if (action is IConditionalAction conditionalAction)
        {
            if (conditionalAction.EvaluateCondition(context))
            {
                conditionalAction.Execute(context);
            }
        }
        else
        {
            action.Execute(context);
        }

        // 6. Update game state based on action execution
        _state = action.UpdateState(_state, context);
    }
}

```


