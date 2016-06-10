In order to increase the security of The DAO and improve its governance model with regards to voting, the following rules for whitelisting addresses are suggested to the Curators. Only smart contracts that adhere to this Proposal Framework should be accepted.

1. Proposals must allow a grace period for splitting, by throwing an exception if executed during the first 8 days after the voting deadline of the proposal.

2. Proposals have to check whether they have reached a quorum of 20% yes votes and a majority support 2 days before the voting deadline. If not, they should throw when executed.

3. Proposals only accept payment from The DAO once and exclusively, for a fixed amount.

4. (optional) Proposals delay any payouts to the contractor for the first 18 days and allow the DAO to get the ether back.

[View the Proposal Framework's Solidity code here](https://github.com/slockit/DAO/blob/master/PFOffer.sol)


**Reasoning:**

1. This allows 'no' voters to split after they the proposal is accepted but before it's executed.  

2. Together with #1, this negates the yes-bias as 'no' voters will not help the proposal reach quorum. Furthermore it prevents sniping/ambush attacks.

3. This rule makes it impossible to misuse a contract to regenerate reward tokens and dilute the reward tokens of split DAOs.

4. This would allow for a second voting round to either confirm the first voting or undo it.