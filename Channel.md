The [Channel](https://godoc.org/perun.network/go-perun/client#Channel) type exposes the control over individual channels to the API user.
It manages the protocol logic to progress the channel state.
Channels are only created internally by the [Client](../Client), either when proposing channels or when accepting channel proposals.

Currently, the controller is a downgraded version of the final product, and only supports two-party ledger state channels.

## Handling channel updates
Call [ListenUpdates()](https://godoc.org/perun.network/go-perun/client#Channel.ListenUpdates) with an [UpdateHandler](https://godoc.org/perun.network/go-perun/client#UpdateHandler), which you implement to contain the logic to accept or reject incoming state updates.
This is done by calling Accept() or Reject() on the [UpdateResponder](https://godoc.org/perun.network/go-perun/client#UpdateResponder) that the UpdateHandler gets passed in the Handle() method.
Rejecting a proposed channel update will initiate a dispute, while accepting will sign the state.
Only when all parties accept a channel update, the channel progresses to the new state.

## Proposing channel updates
**Do not** modify the channel state object returned by [State()](https://godoc.org/perun.network/go-perun/client#Channel.State) directly, but work on a copy obtained using its [Clone()](https://godoc.org/perun.network/go-perun/channel#State.Clone) method.
Make sure to increase the `version` counter by 1 and put your own participant index (obtained via [Idx()](https://godoc.org/perun.network/go-perun/client#Channel.Idx)) into the state's `ActorIdx`.
Call [Update()](https://godoc.org/perun.network/go-perun/client#Channel.Update) with the new state.
This signs the new state and sends it to all of the channel's other participants.

## Subscribing to Updates
When you want to be informed about every accepted State update, call [SubUpdates()](https://godoc.org/perun.network/go-perun/client#Channel.SubUpdates) with a channel that will receive a pointer to the current state on every update.
Again, do not modify the state objects received this way, only modify clones.

## Settling
Calling [Settle()](https://godoc.org/perun.network/go-perun/client#Channel.Settle) will notify the `Adjudicator` to register the channel's last agreed-upon state onto the block chain in order to finalize the channel.
This function only accepts *final* states.
It concludes the channel on-chain and the user's funds are automatically withdrawn.

## Closing
After a channel was Settled it can safely be closed with [Close()](https://godoc.org/perun.network/go-perun/client#Channel.Close).
This function does not interact with the blockchain, but frees up all local resources used by the channel object.
Since channels are currently not persistently stored on the hard drive, this should not be called on channels that still hold funds.