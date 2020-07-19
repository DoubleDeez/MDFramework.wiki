# Game Session and Player Info

## Game Session Basics
The `MDGameSession` class is initialized by the `MDGameInstance` and can by accessed by any `Node` by calling `this.GetGameSession()` or elsewhere by using `MDStatics.GetGameSession()`.

The class has 3 useful methods for managing your networked session.

For starting the server you can call:
```csharp
bool StartServer(int Port, int MaxPlayers);
```

For connecting to the server from the client:
```csharp
bool StartClient(string Address, int Port);
```

And finally for disconnecting (as either server or client)
```csharp
void Disconnect();
```

There's also a method to start the session without the network but still trigger the Game Session events to make it easier when implementing your game:
```csharp
bool StartStandalone();
```

Those 4 methods are all available as console commands to make it easier for you to start testing.

## Game Session Events
These events are all on `MDGameSession`.

### OnSessionStartedEvent()
Triggered when the session begins for any mode (standalone, server, client)

### OnSessionFailedEvent()
Triggered when the session cannot start for server or client

### OnSessionEndedEvent()
Triggered when the session ends (disconnects)

### OnPlayerJoinedEvent(int PeerId)
Triggered on all clients whenever a player joins before initializing the player, including for the local player and existing players when joining in progress
* **PeerId** - The PeerId of the player that joined

### OnPlayerInitializedEvent(int PeerId)
Triggered on all clients when a player has completed initialization
* **PeerId** - The PeerId of the player that completed initialization

### OnPlayerLeftEvent(int PeerId)
Triggered on all clients when a player leaves, right before the PlayerInfo is destroyed, also fires locally for each player when disconnecting from the server
* **PeerId** - The PeerId of the player that left

### OnNetworkNodeAdded(Node NetworkedNode)
Triggered on all clients when a networked node is spawned
* **NetworkedNode** - The Node that was just spawned

### OnNetworkNodeRemoved(Node NetworkedNode)
Triggered on all clients right before the node is removed
* **NetworkedNode** - The Node is about to be removed

## Player Info

The `MDPlayerInfo` class is the location for you to store all the information specific to a player.
A player info instance is create for each player on each player's game, and the corresponding player is set as the network master for their player info node.

The player info is meant to be extended.

To do this, you must override the Game Instance class to specify your player info class, just change the autoload path to point to your extended game instance class. (See step 3 of [Installation](https://github.com/DoubleDeez/MDFramework#installation))

Then override `GetPlayerInfoType()` on your Game Instance and return the type of your player info:
```csharp
protected override Type GetPlayerInfoType()
{
    return typeof(MyPlayerInfo);
}
```

On your custom player info class, override `PerformFullSync()` to do any sync-ing that needs to happen when a new player joins.

## UPNP
By default, [UPNP](https://docs.godotengine.org/en/latest/classes/class_upnp.html) is disabled.
To enabled UPNP, change `UseUPNP` in your config.