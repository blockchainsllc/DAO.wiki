In order to increase the security of The DAO and simplify its governance model with regards to voting, the following guidelines for whitelisting addresses were suggested and will be implemented as part of the Proposal Framework:

1. All Proposals must include a pre-vote. The pre-vote, while informal, must reach at least 10% 'yes' votes and have majority support. Note that the "min pre-vote quorum" might get adjusted after the DAO acquired some experience.
2. Simple wallet or account addresses are prohibited: Proposals must be smart contracts.
3. Proposals only accept payment from The DAO once and exclusively, for a fixed amount.
4. Proposal contracts allow for the return of all remaining ETH to the DAO upon request at least for the first 3 weeks.
5. All payouts to the Contractor start 3 weeks after the Proposal is accepted.

[View the Proposal Framework's Solidity code here](https://github.com/slockit/DAO/blob/master/PFOffer.sol)

**Reasoning:**
 
1. The pre-vote has no inherent "yes bias" in the voting, since no ether are spent and only yes votes count in the quorum. Token holders who want to split before proposal was is accepted during the second voting round have the chance to leave the DAO before this happens. It also reduces the workload of the Curators, since their role will be limited to verify and identify proposals significant enough to reach quorum in a pre-vote. Finally, the so-called 'ambush attack', where the outcome of a voting is changed within the last second of the voting period, is mitigated as the outcome of the first vote can be effectively corrected in the second round (the real proposal vote).

2. Addresses must be contract, not user addresses so that the rules of the business contract between the contractor and the DAO can be codified and guaranteed to be followed to the letter. The DAO can not trust that an individual will deliver the work after the payment.

3. The rule to only accept payments once, and only for a fixed amount, makes it impossible to misuse a contract to regenerate reward tokens and dilute the reward tokens of split DAOs.

4 & 5. The payout delay of 3 weeks and the ability of the DAO to retrieve the ether, act as an extra fall back mechanism that gives a chance for a third correcting voting round if needed to return the remaining ether before it got spent.


**Note:** This Proposal Framework code is not a requirement to be whitelisted but simply one way of designing a proposal contract, alternative ways of implementing similar features are possible. 