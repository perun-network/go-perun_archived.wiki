## The Perun AssetHolder (contracts/AssetHolder.sol:AssetHolder)
AssetHolder is an abstract contract that holds the funds for a Perun state channel.  
### Functions
#### deposit(amount,fundingID)  
Function that is used to fund a channel.  
Dev: Abstract function that should be implemented in the concrete AssetHolder implementation.  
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
Dev: Abstract function that should be implemented in the concrete AssetHolder implementation.  
- authorization: WithdrawalAuth struct that is used to send money from an ephemeral key to an on-chain key.  
- signature: Signature on the withdrawal authorization.  
### Member
#### holdings mapping(bytes32 => uint256)
#### settled mapping(bytes32 => bool)
#### adjudicator address
### Events
#### OutcomeSet 
#### Deposited 
#### Withdrawn 