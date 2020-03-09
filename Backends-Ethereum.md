The Ethereum backend contains all logic needed to communicate with the Ethereum smart contracts that are part of the Perun ecosystem.
It also contains implementations of blockchain-specific data types, such as accounts and addresses.

## Package overview
The ethereum backend consists of multiple sub-packages:
* ethereum/channel: implements the [channel backend interface](https://pkg.go.dev/perun.network/go-perun/channel/?tab=doc#Backend).
  The Ethereum [Funder](https://pkg.go.dev/perun.network/go-perun/backend/ethereum/channel?tab=doc#Funder) and [Adjudicator](https://pkg.go.dev/perun.network/go-perun/backend/ethereum/channel?tab=doc#Adjudicator) are found here.
* ethereum/wallet: implements the [wallet backend interface](https://pkg.go.dev/perun.network/go-perun/wallet/?tab=doc#Backend).
* ethereum/bindings: contains auto-generated bindings to interface with our smart contracts on the blockchain.
  Here, you will find the Adjudicator and AssetHolder implementations.

## Setup guide
To set up the ethereum backend, follow these steps:

1. Insert the following code in your program:
	```go
	import _ "perun.network/go-perun/backend/ethereum"
	```
	This automatically sets up all the static parts of the Ethereum backend, so that other parts of the API, which rely on abstract blockchain functionality, can use them.

1. Create a ContractBackend by calling [NewContractBackend()](https://pkg.go.dev/perun.network/go-perun/backend/ethereum/channel?tab=doc#NewContractBackend).
For the ContractInterface value, pass [ethclient.Dial()](https://pkg.go.dev/github.com/ethereum/go-ethereum/ethclient?tab=doc#Dial) (for a real ethereum blockchain) or [test.NewSimulatedBackend()](https://pkg.go.dev/perun.network/go-perun/backend/ethereum/channel/test?tab=doc#NewSimulatedBackend) (for a simulated ethereum blockchain).
For the keystore and account parameters, pass your Ethereum account and the Keystore it belongs to.

1. Create an Ethereum [Funder](https://pkg.go.dev/perun.network/go-perun/backend/ethereum/channel?tab=doc#Funder) and [Adjudicator](https://pkg.go.dev/perun.network/go-perun/backend/ethereum/channel?tab=doc#Adjudicator) using [NewETHFunder()](https://pkg.go.dev/perun.network/go-perun/backend/ethereum/channel?tab=doc#NewETHFunder) and [NewETHAdjudicator()](https://pkg.go.dev/perun.network/go-perun/backend/ethereum/channel?tab=doc#NewETHAdjudicator), respectively.
Pass the ContractBackend and the address at which the contracts have been deployed in Ethereum.
To create the adjudicator, also pass the on-chain address you want to use to withdraw your money.

1. Next, you need to create a [Client](https://pkg.go.dev/perun.network/go-perun/client?tab=doc#Client) that contains all dynamic parts of the Ethereum backend.
This is done using [client.New()](https://pkg.go.dev/perun.network/go-perun/client?tab=doc#New), to which you need to pass the previously created funder and adjudicator.
The other arguments are explained in other articles.