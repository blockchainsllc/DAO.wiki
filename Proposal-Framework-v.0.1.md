In order to increase the security of The DAO and improve the simplicity of the governance model when voting, the following rules for whitelisting addresses have been suggested and will be implemented as part of the Proposal Framework:

1. All Proposals include a pre-vote. The pre-vote must reach at least 10% yes-votes and have majority support (the "min pre-vote quorum" may be adjusted after gaining some experience).
2. Simple wallet or account addresses are prohibited, Proposals must be smart contracts.
3. Proposals only accept payment from The DAO once and exclusively, for a fixed amount.
4. Proposal contracts allow for the return of all remaining ETH to the DAO upon request.
5. All payouts to the Contractor start 3 weeks after the Proposal is accepted.

[View the Proposal Framework's Solidity code here](https://github.com/slockit/DAO/blob/master/PFOffer.sol)

**Reasoning:**
 
1. The pre-vote has no inherent "yes bias" in the voting, since no ether are spent, only yes votes count in the quorum, and token holders who want to split in the case the proposal would be accepted (in the second voting round) have the chance to leave the DAO before this happens. Furthermore it reduces the workload of the Curators, since they only need to verify and identify proposals who are significant enough to reach a quorum in a pre-vote. Also the so called ambush attack, where the outcome of a voting is changed within the last second of the voting period, is mitigated since the outcome of the first vote can be corrected in the second round (the real proposal).

2. Addresses must be contracts and not user addresses so that the rules of the business contract between the contractor and the DAO can be codified and made sure to be followed to the letter. The DAO can not trust that an individual will deliver the work after the payment.

3. The rule to only accept payments once, and only for a fixed amount, makes it impossible to misuse a contract to regenerate reward tokens to dilute the reward tokens of split DAOs.

4. The DAO should be able to "fire" the Contractor and collect the funds that have yet to be spent in the smart contract.

5. The payout delay of 3 weeks, is an extra fall back mechanism that gives a chance for a third correcting voting round if needed to return the remaining ether before it got spent.


**Note:** This Proposal Framework is not a requirement to be whitelisted but simply one way of designing a proposal contract, alternative ways of implementing similar features are possible. 