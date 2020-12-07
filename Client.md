This walkthrough will explain how to use the Perun framework to setup and operate state channels on an Ethereum blockchain.
We will open a two-party state channel, update it and settle it (no dispute).
The participants will be called *Alice* and *Bob*.
## Ethereum
### Requirements:
- Fresh Ethereum node with websocket RPC enabled,
- You are able to fund *Alice*'s and *Bob*'s addresses.

### Step 0
Set the `Backend`s and `App` that you want to use for the state channel ([explained here](/perun-network/go-perun/wiki/Backends)).

### Step 1
Create a `ContractBackend` with [NewContractBackend](https://pkg.go.dev/perun.network/go-perun/backend/ethereum/channel?tab=doc#NewContractBackend) to communicate with the Ethereum blockchain.
Arguments:
- [ContractInterface](https://pkg.go.dev/perun.network/go-perun/backend/ethereum/channel?tab=doc#ContractInterface): Call [Dial](https://pkg.go.dev/github.com/ethereum/go-ethereum/ethclient?tab=doc#Dial) with the URL of an Ethereum node or Infura endpoint
- [KeyStore](https://pkg.go.dev/github.com/ethereum/go-ethereum/accounts/keystore?tab=doc#KeyStore): For testing use [GetKeystore](https://pkg.go.dev/perun.network/go-perun/backend/ethereum/wallet/test?tab=doc#GetKeystore) otherwise read a keystore from disk
- [Account](https://pkg.go.dev/perun.network/go-perun/wallet?tab=doc#Account): On chain account that is used to fund the state channel (use [NewRandomAccount](https://pkg.go.dev/perun.network/go-perun/wallet/test?tab=doc#NewRandomAccount) for testing).
The passed account needs sufficient funds (10 Ξ).

### Step 2 (Alice)
Deploy the contracts\
&emsp;Deploy the Adjudicator with [DeployAdjudicator](https://pkg.go.dev/perun.network/go-perun/backend/ethereum/channel?tab=doc#DeployAdjudicator) and pass the result address to [NewETHAdjudicator](https://pkg.go.dev/perun.network/go-perun/backend/ethereum/channel?tab=doc#NewETHAdjudicator).\
&emsp;Deploy the Assetholder with [DeployETHAssetholder](https://pkg.go.dev/perun.network/go-perun/backend/ethereum/channel?tab=doc#DeployETHAssetholder) and pass the result address to [NewEthFunder](https://pkg.go.dev/perun.network/go-perun/backend/ethereum/channel?tab=doc#NewETHFunder).

The contracts need to be deployed only once, afterwards *Alice* can do the same step as *Bob*.
### Step 2 (Bob)
Use deployed contracts\
&emsp;Use a deployed Adjudicator by creating an Adjudicator from it with [NewETHAdjudicator](https://pkg.go.dev/perun.network/go-perun/backend/ethereum/channel?tab=doc#NewETHAdjudicator)\
&emsp;Use an existing Assetholder by creating a Funder with [NewEthFunder](https://pkg.go.dev/perun.network/go-perun/backend/ethereum/channel?tab=doc#NewETHFunder).

The Assetholder's address will be called `Asset` from now on.

### Step 3
A new `off-chain` Account should be used for every state channel, create one with [NewRandomAccount](https://pkg.go.dev/perun.network/go-perun/wallet/test?tab=doc#NewRandomAccount).
When *Alice* wants to propose a state channel, *Bob* needs a way to react to this (and vice versa). The `Client` will call `Handle` on the passed [ProposalHandler](https://pkg.go.dev/perun.network/go-perun/client?tab=doc#ProposalHandler) for every proposal.
`Handle` gets a [ProposalResponder](https://pkg.go.dev/perun.network/go-perun/client?tab=doc#ProposalResponder) passed as argument on which either `Accept` or `Reject` need to be called. Pass the new `off-chain` Account in the [ProposalAcc](https://pkg.go.dev/perun.network/go-perun/client?tab=doc#ProposalAcc) for the `Accept` call.
Look at [newAcceptAllPropHandler](TODO) for a trivial implementation of the `Listener` interface.

### Step 4
Create a [Client](https://pkg.go.dev/perun.network/go-perun/client?tab=doc#Client) object which will manage all state channels and peers. After doing this, you will only need to interact with the Client.
Create a new `Client` by calling [New](https://pkg.go.dev/perun.network/go-perun/client?tab=doc#New).
Arguments:
- [Identity](https://pkg.go.dev/perun.network/go-perun/peer?tab=doc#Identity): `on-chain` Account, use the `Account` from Step 1
- [Dialer](/Peer/Dialer): Responsible for establishing connections with other `Identity`s. Use: [NewTCPDialer](https://pkg.go.dev/perun.network/go-perun/peer/net?tab=doc#NewTCPDialer)
- [ProposalHandler](https://pkg.go.dev/perun.network/go-perun/client?tab=doc#ProposalHandler): Will deal with all incoming channel proposals and either accept or reject them, use the one created in Step 3.
- [Funder](TODO): Deposits funds into the `Assetholder` in order fo fund the off-chain channel, use the one created in Step 2.
- [Adjudicator](TODO): When the channel needs to be closed, either cooperative or forceful, the `Adjudicator` finalizes the state on the blockchain, use the one created in Step 2.

### Step 4
To be able to receive channel proposals with the `Client`, it needs some way of listening on them. We will use TCP here, but different implementations of the [Listener](https://pkg.go.dev/perun.network/go-perun/peer?tab=doc#Listener) interface will work too.
Create a new TCP-Listener with [NewTCPListener](TODO) and call the `Listen` function on the client instance *in a new goroutine*.
Example: ```go client.Listen(myTCPListener)```

### Step 5 (Alice)
Add *Bob* to the Dialer by calling [Register](https://pkg.go.dev/perun.network/go-perun/peer/net?tab=doc#Dialer.Register) with *Bob*s Perun ID (on-chain Address) and IP:Port.
Example: ```dialer.Register(bobID, "127.0.0.1:1337")```
The connection can be tested by passing *Bob*s ID to [Dial](https://pkg.go.dev/perun.network/go-perun/peer/net?tab=doc#Dialer.Dial) and checking the returned error.
### Step 5 (Bob)
Same as *Bob* but with *Alice*s ID and IP:Port resp.

### Step 6 (Alice)
Set the initial balances for the channel by creating an [Allocation](https://pkg.go.dev/perun.network/go-perun/channel?tab=doc#Allocation).
The `OfParts` represents the balances, the first value is the balance of the propser. Leave the suballocations (`Locked`) empty and pass the `Asset` from Step 2 as Assets.

Create a [ChannelProposal](https://pkg.go.dev/perun.network/go-perun/client?tab=doc#ChannelProposal):
- Account: *off-chain* Account from Step 3
- AppDef: App that should be executed in the channel, use the one from Step 0 with [AppDef](https://pkg.go.dev/perun.network/go-perun/apps/payment?tab=doc#Backend.AppDef)
- InitData: initial state of the App (test with [NoData](https://pkg.go.dev/perun.network/go-perun/apps/payment?tab=doc#NoData))
- InitBals: the `Allocation` created above
- PeerAddrs: *on-chain* addresses (Perun IDs) of all participants, same order as `InitBals`

Open a state channel with [ProposeChannel](https://pkg.go.dev/perun.network/go-perun/client?tab=doc#Client.ProposeChannel).

### Step 7
*Bob*s `ProposalHandler` from Step 3 will be called with *Alice* proposal. When *Bob* calls `Accept` on it, it will return a  [Channel](https://pkg.go.dev/perun.network/go-perun/client?tab=doc#Channel).
*Alice* call to `PropseChannel` will also return a `Channel`.

*Alice* and *Bob* can now operate on the state channel using [Update](https://pkg.go.dev/perun.network/go-perun/client?tab=doc#Channel.Update).

### Step 8 (Alice or Bob)
To close the channel (happy case only):
- Exchange a *final* state; a [State](https://pkg.go.dev/perun.network/go-perun/channel?tab=doc#State) with the `IsFinal` bool set to *true*.
- [Settle](https://pkg.go.dev/perun.network/go-perun/client?tab=doc#Channel.Settle): Will settle the channel `on-chain`.
- [Close](https://pkg.go.dev/perun.network/go-perun/client?tab=doc#Channel.Close): Finalizes the communication for a channel and removes it.

## Known problems
- `FATA[0000] init error: could not connect to ethereum node: dial tcp 10.70.5.70:8546: connect: connection refused`
The ethereum node is not running or not reachable by the node.
- `FATA[0000] init error: deploying contracts: deploying eth adjudicator: could not create transaction: insufficient funds for gas * price + value`
One of the Addresses is not properly funded with Ethereum. Print the Addresses of the Accounts of Step 1 and fund them.
- `eth-node: gas limit exceeded`
Try to increase the gaslimit for your ethereum chain, Perun assumes `6600000` as default.
- `Port in use  error`
Wait a minute or two and retry.
- `FATA[0015] init error: deploying contracts: deploying eth assetholder: deploying ethassetholder: could not execute transaction: context deadline exceeded`
Increase the timeout for the contexts that you pass to *perun*.
- `proposing channel failed: sending proposal: failed to Get() participant[1]: failed to dial peer: Dialed impersonator`
The Dial call from Step 5 could not authenticate the Perun ID at the IP. That means that the Register call got a wrong Perun ID+IP combination.