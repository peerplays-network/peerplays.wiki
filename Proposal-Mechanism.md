## Details about Peerplays's Proposal Mechanism

Peerplays uses the same proposal mechanism as Graphene, with a few modifications. These modifications include:
* Gamified Proof of Stake ([PIP](https://github.com/peerplays-network/pips/blob/master/pip-0002.md), [longer explanation](https://www.peerplays.com/peerplays-improvement-proposal-1-gamified-proof-stake-gpos/)) changes how voters are rewarded for their participation. 
* The selection of operations that can be proposed is expanded. The new operations include operations related to sports, tournaments, and betting. 

There is some documentation about proposals on the BitShares documentation page, such as [this](https://dev.bitshares.works/en/master/bts_guide/tutorials/propose-transaction.html?highlight=proposal#approving-a-proposal), but it is limited to proposed transactions and not proposals in general. 

### Proposal Structure

Each proposal contains a list of operations. These operations are the way to change anything in the blockchain, including performing transfers, modifying chain parameters, creating and modifying accounts, assets, and also proposals. The full list of supported operations is in [operations.hpp:55](https://github.com/peerplays-network/peerplays/blob/master/libraries/chain/include/graphene/chain/protocol/operations.hpp#L55).

In addition to a list of operations, a proposal also has a defined review period and expiration time. 

### Proposal Lifetime

A proposal is created by a `proposal_create_operation`. This operation defines the review period and expiration time, as well as the list of operations proposed. 

The proposal is then approved by a number of `proposal_update_operation`. These can add or remove active approvals, owner approvals, or key approvals. 

Alternatively, it can be deleted (which is effectively a veto on the proposal) by a `proposal_delete_operation`. This can be done only by accounts who are required authorities on this proposal, so the same effect would be achieved by simply not adding one's approval to the proposal. 

### Proposal Approval

A proposal is accepted when it reaches the required approvals through the `proposal_update_operation`. There is no specific step or operation to accept a proposal, instead authority is checked on the `proposal_update_operation`, and on successful verification, the proposed operations are applied. 

The list of authorities required for accepting a proposal depends entirely on the list of proposed operations. The proposal itself carries no extra authorities or requirements. 

Specifically, the proposal-related operations require the following authorities:
* the `proposal_create_operation` requires only the authority of the submitter
* the `proposal_update_operation` which adds an approval requires the authority of the approver
* the `proposal_delete_operation` requires the authority of the veto-giver, which must be a required authority on at least one operation of the affected proposal.
 
Other operations have different authority requirements. 

### Fees

Fees are associated with operations, not proposals. However, the operations to create or update a proposal carry their own fees, for which the payer can be chosen when creating the operation. Each of these carry a 20 unit fee plus a price per kilobyte. 

The fees for the operations inside the proposal depend on the operation. For Peerplays-related ones, like creating a sport, the fee is fixed to 1 unit (equal to `GRAPHENE_BLOCKCHAIN_PRECISION`) and is paid by the witness account. 

## Examples

### Only owner's approval

Peerplays adds many new operations related to sports and betting. Let's start by proposing one such operation. We will choose creating a new sport, because that one requires only the user, the sport name, and no other parameters. 

In the code, this is represented by a `proposal_create_operation` that wraps a single `sport_create_operation`. In `cli_wallet`, this can be done as

```
TODO
```
Creating a proposal in `cli_wallet` both creates the proposal (with a `proposal_create_operation`) and automatically adds an approval of the creating user (with a `proposal_update_operation`). So proposals that require only the proposer's authority are immediately accepted without having to enter further commands. 

### Proposals requiring approval

Approvals are added to proposals using the `approve_proposal` command, such as

```
TODO
```

Once again, there is nothing to be done for accepting the proposal. The proposal becomes accepted once there are sufficient approvals for its operation(s). Each node can verify the approvals by itself, there doesn't have to be any distributed broadcast of a proposal being accepted. Once a node verifies this, it applies the operation in its database. 

An example of proposing a change in BitShares that has to be approved by the committee is [here](https://dev.bitshares.works/en/master/bts_guide/tutorials/committee-fee-change.html). 

