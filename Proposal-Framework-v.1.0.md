In order to increase the security of The DAO and improve its governance model with regards to voting, the following rules for whitelisting addresses are suggested to the Curators. Only smart contracts that adhere to this Proposal Framework should be accepted.

1. Proposals must allow a grace period for splitting, by throwing an exception if executed during the first 8 days after the voting deadline of the proposal.

2. Proposals check whether they have reached a quorum of 20% yes votes and a majority support 2 days before the voting deadline. If not, they should throw when executed.

3. To prevent the possibility of double spending, Proposals accept payment from The DAO once and exclusively, for a fixed amount. Note this is one time payment to the Proposal, not a one time payment to the Contractor itself. The Proposal code could still disburse the funds to the Contractor on a monthly or daily basis.

4. (optional) Proposals delay any payouts to the Contractor for the first 18 days and allow the DAO to get the ether back.


[View the Proposal Framework's Solidity code here](https://github.com/slockit/DAO/blob/master/PFOffer.sol)


**Reasoning:**

1. This allows 'no' voters to split after the Proposal is accepted but before it's executed.  

2. Together with #1, this negates the yes-bias, as a new quorum requirement is added for yes votes. Both this new yes-quorum and the normal 20% quorum will be required for a Proposal to be executed. Furthermore it prevents sniping/ambush attacks.

3. This rule makes it impossible to misuse a contract to regenerate reward tokens and dilute the reward tokens of split DAOs.

4. This would allow for a second voting round to either confirm the first voting or undo it.

### Alternative: Pre-vote

Instead of having above mentioned requirements 1) and 2) on the Proposal contract, a 'pre-vote' would replace them. 

No Proposal will be added to the whitelist unless the DAO Token Holders have supported a “pre-vote” with 15% yes votes as the minimal quorum to be reached, and majority support.

**Reasoning:**

This pre-vote solves the yes bias as voters can safely split in the case there has been a successful pre-vote. Also the ambush/sniping attack is mitigated, since voters who are against a Proposal, but just didn't vote in the pre-vote, can now down-vote it in the second round or split.

This mechanism also reduces the workload of the Curators since they only need to check addresses (check bytecode and identify Contractors) which had a successful pre-vote.