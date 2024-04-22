## Mapping Users in a MUD System with JWT Authentication and SignalR

This wiki entry describes how to integrate JWT authentication with SignalR in your MUD system to identify users associated with incoming commands. 

### Scenario

Your MUD system utilizes SignalR for real-time communication and JWT tokens for user authentication. Clients send commands to the server, and the server needs to identify the user behind each command for proper authorization and processing.

###  Solution

1. **Extracting User Information from JWT Token:**

   * Clients include the JWT token in the connection request (e.g., query string parameter or custom header).
   * Within your Hub's `OnConnectedAsync` method, retrieve the JWT token from the connection request.
   * Use a library like `Microsoft.AspNetCore.Authentication.JwtBearer` to validate and decode the token.
   * Extract user information like user ID or username from the decoded token payload.

2. **Mapping Connection ID to User ID:**

   * Maintain an in-memory dictionary on the server that maps `ConnectionId` to the user ID extracted from the JWT token upon connection. Update this dictionary as connections are established and closed. (Alternative approaches are mentioned below)

3. **Sending Command Results to Specific Users:**

   * Implement a method `GetUserIdFromConnectionId(string connectionId)` to retrieve the user ID based on the connection ID (using the dictionary or alternative approach).
   * Modify your command processing method to use `GetUserIdFromConnectionId` to identify the user.
   * Use `Clients.User(userId).SendAsync("CommandResult", result);` to send the command result back to the specific user identified by their user ID.

**Code Example:**

```C#
public class CommandHub : Hub
{
    private readonly IDictionary<string, string> _connectionIdToUserIdMap;

    public CommandHub(IDictionary<string, string> connectionIdToUserIdMap)
    {
        _connectionIdToUserIdMap = connectionIdToUserIdMap;
    }

    public override async Task OnConnectedAsync()
    {
        var token = Context.GetHttpContext().Request.Query["access_token"]; // Assuming token in query string
        var userId = ExtractUserIdFromJwtToken(token); // Implement token validation and extraction
        _connectionIdToUserIdMap.Add(Context.ConnectionId, userId);
        await base.OnConnectedAsync();
    }

    public override async Task OnDisconnectedAsync(Exception exception)
    {
        _connectionIdToUserIdMap.Remove(Context.ConnectionId);
        await base.OnDisconnectedAsync(exception);
    }

    public async Task ProcessCommand(Command command)
    {
        var userId = GetUserIdFromConnectionId(Context.ConnectionId);
        var result = await ExecuteCommand(command, userId);
        await Clients.User(userId).SendAsync("CommandResult", result);
    }

    private string GetUserIdFromConnectionId(string connectionId)
    {
        return _connectionIdToUserIdMap[connectionId];
    }

    private string ExtractUserIdFromJwtToken(string token)
    {
        // Implement JWT token validation and user information extraction using a library like 'Microsoft.AspNetCore.Authentication.JwtBearer'
    }
}
```

**Security Considerations:**

* Ensure JWT tokens are transmitted securely using HTTPS.
* Implement proper validation and authorization logic on the server-side to verify token validity and user permissions.

**Additional Notes:**

* Consider alternative mapping approaches like user claims in the JWT token or SignalR user identity features (if applicable).
* Choose the mapping method that best suits your application's needs and scalability.
* Use dependency injection to manage JWT token validation and user extraction logic.
* Handle scenarios where the user ID cannot be retrieved from the connection (e.g., invalid token).

By implementing these steps, you can effectively link commands to users in your MUD system using JWT authentication and SignalR, enabling proper user identification and authorization within your game environment.