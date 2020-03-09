## The App interface (contracts/App.sol:App)
Every App that should be played in a state channel needs to implement this interface.  
### Functions
#### validTransition(actorIdx,from,params,to)  
ValidTransition checks if there was a valid transition between two states.  
Dev: ValidTransition should revert on an invalid transition. Only App specific checks should be performed. The adjudicator already checks the following: - state corresponds to the params - correct dimensions of the allocation - preservation of balances - params.participants[actorIdx] signed the to state  
- actorIdx: Index of the actor who signed this transition.  
- from: The current state.  
- params: The parameters of the channel.  
- to: The potenrial next state.  