The MDGameSynchronizer has three main features.

* Attempts to detect the offset of OS.GetTicksMSec() between clients so commands can be executed at the same time on all clients.
* Track ping to other clients
* Synchronize joining so we can ensure new clients are completely synched

By using the command this.GetPlayerTicksMsec(PeerId) from any node you can get the estimated OS.GetTicksMSec() value for the peer. This allows for all clients to execute commands at the same time. Take this code from the PredictiveSynchronizationExample.

```csharp
foreach (int peerid in this.GetGameSession().GetAllPeerIds())
{
    if (peerid == MDStatics.GetPeerId())
    {
        // Set our start time
        StartAt = OS.GetTicksMsec() + delay;
    }
    else
    {
        // Set start time for other clients
        RpcId(peerid, nameof(RpcSetStartTime), this.GetPlayerTicksMsec(peerid) + delay);
    }
}
```

This code sets a start time to some time in the future to be executed at almost the same time on all clients, under normal network conditions the estimations are usually within 20 ms of each other. So even if the rpc call arrives a few second apart on all clients as long as it arrives before the execution time all clients can perform the action at the same time. The ping that the synchronizer provides can be used to estimate how far in the future a command execution needs to be set to ensure all clients have recieved the signal.

The MDGameSynchronizer will by default automatically pause the game when a new player joins, then wait for the new player to synchronize all networked nodes before resuming. Network nodes that need special handling can implement the IMDSynchronizedNode interface to tell the MDGameSynchronizer when they have completed synchronization.

Once the all players have been synchronized a resume command will be sent to all clients using the estimated OS.GetTicksMsec() for each client. This ensures all the clients unpauses the game at almost the same time.