In order to increase the security of the DAO and improve the simplicity of the government model when voting, the following rules for whitelisting addresses have been suggested by some of the Curators:

* only whitelist addresses after a successful pre-vote

In this prevote the quorum must reach at least 10%, and only consists of yes-votes.
(the "min pre-vote quorum" may be adjusted after gaining some experience)

* the address itself must fulfill the following requirements:
 1. Simple wallet or account addresses are prohibited, addresses must be contracts.
 2. Proposal Contracts have to only accept payment from the DAO once, and exclusively for a fixed amount.
 3. Proposal Contracts have to allow for the return of all remaining ETH to the DAO upon request. In other words, the DAO should be able to fire the Contractor and collect the funds that have yet to be spent in the smart contract.
 4. No payouts to the Contractor within the first 3 weeks

Reasoning:

The pre-vote has no bias in the voting, since no ether are spent, and token holders who want to split in the case the proposal would be accepted (in the second voting round) have the chance to leave the DAO before this happens. Furthermore it reduces the workload of the curators, since they only need to verify and identify proposals who are sgnificant enough to reach a certain quorum in a pre-vote. Also the so called ambush attack, where the outcome of a voting is changed within the last second of the voting period, is mitigated since the outcome of the first vote can be corrected in the second round (the real proposal).
The payout delay of 3 weeks, even gives a chance for third corrrecting voting round  if needed. Since a proposal can be made to return the remaining ether before it got spent.
The rule to only accept payments once, and only for a fixed amount, makes it impossible to misuse a contract to regenerate reward tokens to dilute the reward tokens of split DAOs.