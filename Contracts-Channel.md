All types in `Channel.sol` model the golang types from [Channel](https://godoc.org/perun.network/go-perun/channel) package.  
Currenly available types: Params, State, Allocation, SubAlloc.

#### encodeState
Calculates a cryptographic hash which is unique for every State. Does not take sub-allocations into account.
```
function encodeState(State memory state) internal pure returns (bytes memory)  {
    bytes memory subAlloc = "";
    bytes memory outcome = abi.encode(state.outcome.assets, state.outcome.balances, subAlloc);
    bytes memory stateEnc = abi.encode(state.channelID, state.version, outcome, state.appData, state.isFinal);
    return stateEnc;
}
```