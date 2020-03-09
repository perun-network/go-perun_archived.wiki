## The Perun AssetHolder (contracts/AssetHolderETH.sol:AssetHolderETH)
AssetHolderETH is a concrete implementation of AssetHolder that handles the base currency.  
### Functions
#### constructor(_adjudicator)  
- _adjudicator: The address of the adjudicator singleton contract.  
#### deposit(amount,fundingID)  
Used to deposit money into a channel.  
Dev: Using the fundingID like this hides both the channelID as well as the participant address until a channel is settled.  
- amount: Amount of money that should be deposited.  
- fundingID: Unique identifier for a participant in a channel.  
#### setOutcome(channelID,newBals,parts,subAllocs,subBalances)  
Sets the final outcome of a channel, can only be called by the adjudicator.  
Dev: This method should not be overwritten by the implementing contract.  
- channelID: ID of the channel that should be disbursed.  
- newBals: New Balances after execution of the channel.  
- parts: Array of participants of the channel.  
- subAllocs: currently not implemented.  
- subBalances: currently not implemented.  
#### withdraw(authorization,signature)  
Sends money from authorization.participant to authorization.receiver.  
- authorization: WithdrawalAuth struct that is used to send money from an ephemeral key to an on-chain key.  
- signature: Signature on the withdrawal authorization  