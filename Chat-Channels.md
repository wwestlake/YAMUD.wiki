## In-Memory Chat Channels for YAMUD with SignalR

This wiki entry describes a method for maintaining active chat channels for rooms in a YAMUD (Yet Another MUD) system using SignalR. This approach keeps memory usage efficient by only storing information about rooms with active players.

###  Scenario

Your YAMUD utilizes SignalR for real-time communication within the game world. You want to implement chat functionality where users can interact with others in the same room. However, to optimize memory usage, you only need to maintain information about rooms with active players (i.e., rooms with at least one connected user).

### Solution

1. **In-Memory Room Channel Management:**

   * Maintain a dictionary on the server that maps room IDs to SignalR groups representing chat channels for those rooms.
   * When a user connects and joins a room:
      * If the room's channel doesn't exist, create a new SignalR group for that room and add it to the dictionary.
      * Add the user to the corresponding SignalR group for the room.
   * When a user disconnects and leaves a room, remove the user from the room's SignalR group.
   * If a room becomes empty (no users left), remove the room's channel (group) from the dictionary.

2. **Sending and Receiving Chat Messages:**

   * When a user sends a chat message for a specific room:
      * Use the room ID to lookup the corresponding SignalR group from the dictionary.
      * Broadcast the message to all users connected to that group using SignalR.

**Benefits:**

* Optimized memory usage: Channels are only created and maintained for rooms with active players.
* Real-time communication: Chat messages are delivered to users in the same room in real-time using SignalR.

**Simplified Code Example:**

```C#
public class ChatHub : Hub
{
    private readonly IConnectionManager _connectionManager;
    private readonly IDictionary<int, string> _roomIdToGroupIdMap;

    public ChatHub(IConnectionManager connectionManager)
    {
        _connectionManager = connectionManager;
        _roomIdToGroupIdMap = new Dictionary<int, string>();
    }

    public async Task Connect(Character character)
    {
        var roomId = character.CurrentRoom.Id;
        await JoinRoomChannel(roomId);
    }

    public async Task Disconnect(Character character)
    {
        var roomId = character.CurrentRoom.Id;
        await LeaveRoomChannel(roomId);
    }

    public async Task SendChatMessage(string message, int roomId)
    {
        if (_roomIdToGroupIdMap.TryGetValue(roomId, out var groupId))
        {
            await Clients.Group(groupId).SendAsync("ReceiveChatMessage", message);
        }
    }

    private async Task JoinRoomChannel(int roomId)
    {
        if (!_roomIdToGroupIdMap.ContainsKey(roomId))
        {
            var groupId = await _connectionManager.CreateGroupAsync(roomId.ToString());
            _roomIdToGroupIdMap.Add(roomId, groupId);
        }
        await Groups.AddToGroupAsync(Context.ConnectionId, _roomIdToGroupIdMap[roomId]);
    }

    private async Task LeaveRoomChannel(int roomId)
    {
        if (_roomIdToGroupIdMap.TryGetValue(roomId, out var groupId))
        {
            await Groups.RemoveFromGroupAsync(Context.ConnectionId, groupId);
            var usersInGroup = await _connectionManager.GetConnectionsAsync(groupId);
            if (usersInGroup.Count == 0)
            {
                await _connectionManager.RemoveGroupAsync(groupId);
                _roomIdToGroupIdMap.Remove(roomId);
            }
        }
    }
}
```

**Note:**

* This is a simplified example and might require adjustments based on your specific YAMUD implementation.
* Consider dependency injection for the `IConnectionManager` service.
* Implement proper user authentication and authorization logic.

This approach allows you to maintain chat channels only for active rooms, optimizing memory usage while enabling real-time chat functionality in your YAMUD with SignalR.