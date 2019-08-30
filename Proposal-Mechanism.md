# Details about Peerplays's Proposal Mechanism

Peerplays uses the same proposal mechanism as Graphene, with a few modifications. These modifications include:
* Gamified Proof of Stake ([PIP](https://github.com/peerplays-network/pips/blob/master/pip-0002.md), [longer explanation](https://www.peerplays.com/peerplays-improvement-proposal-1-gamified-proof-stake-gpos/)) changes how voters are rewarded for their participation. 
* The selection of operations that can be proposed is expanded. The new operations include operations related to sports, tournaments, and betting. 

## Proposal Structure

Each proposal contains a list of operations. These operations are the way to change anything in the blockchain, including performing transfers, modifying chain parameters, creating and modifying accounts, assets, and also proposals. The full list of supported operations is in https://github.com/peerplays-network/peerplays/blob/master/libraries/chain/include/graphene/chain/protocol/operations.hpp#L55

In addition to a list of operations, a proposal also has a defined review period and expiration time. 

## Proposal Lifetime

