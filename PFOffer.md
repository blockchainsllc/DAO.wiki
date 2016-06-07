# Using the PFOffer contract

## Intro

The [PFOffer](https://github.com/slockit/DAO/blob/master/PFOffer.sol) contract is a sample impementation of a Contract that follows the [Proposal Framework](https://github.com/slockit/DAO/wiki/Proposal-Framework-v.0.1) and is intended as a hard requirement for any proposals that want to get whitelisted for the DAO v1.0 contract.

## Usage

### Contract deployment

A contractor will have to deploy an instance of this contract setting the arguments of the constructor according to the contents of their proposal:
```js
    function PFOffer(
        address _contractor,
        address _client,
        bytes32 _hashOfTheProposalDocument,
        uint _totalCosts,
        uint _oneTimeCosts,
        uint128 _minDailyWithdrawLimit
    ) {
```
An example deployment call in javascript can be seen below. In all our examples we assume that `pfoffer_abi` contains the ABI of the contract, `pfoffer_bin` the compiled binary of the contract and `contractor` is the address of the contractor.
```js
var offerContract = web3.eth.contract(pfoffer_abi);
var _offerContract = offerContract.new(
    contractor,
    "0xbb9bc244d798123fde783fcc1c72d3bb8c189413", // client DAO address
    '0x0',  // Should be a hash of the paper contract
    web3.toWei(50, "ether"), //total costs
    web3.toWei(10, "ether"), //one time costs
    web3.toWei(1, "ether"), //min daily costs
    {
	    from: contractor,
	    data: pfoffer_bin,
	    gas: 3000000
    }, function (e, contract){
	    if (e) {
            console.log(e+" at PFOffer creation!");
	    } else if (typeof contract.address != 'undefined') {
            console.log("Deployed PFOffer address:" + contract.address);
        }
    });
```
### Addition to the whitelist

After the contract is deployed, the community will have to verify it to see that it does indeed do what it claims and that it follows `PFOffer`. Once that is done the curators will have to whitelist the contract.

### Proposal Creation

After the contract is whitelisted, the contractor can now create a new Proposal to get their PFOffer signed.
An example call can be seen below. 

```js
dao.newProposal.sendTransaction(
    pfoffer.address,
    web3.toWei(50, "ether"), // this is the total costs of the offer
    "PFOffer contract description will go in this string",
    "0x2ca15122", // transaction bytecode to call sign() on PFOffer
    2 weeks, // proposal debate period
    false, // no, this is not a split
    {
        from: contractor,
        value: web3.toWei(20, "ether"), // this is the proposal deposit
        gas: 1000000
    });
```

### Calling `watchProposal()` on the PFOffer

At this point the proposal is up for voting and has a corresponding proposal ID. It is now the responsibility of the contractor to call `watchProposal()` in order to set the correct proposal ID that corresponds to his contract. The community should check that this is done correctly.

Below you can see an example call where `prop_id` is the generated proposal ID for the proposal, and `pfoffer` is the deployed contract instance.

```js
pfoffer.watchProposal.sendTransaction(prop_id, {from:contractor, gas: 400000});
```

### Protecting from last minute yes votes.

One of the problems that the proposal framework wants to solve is the last minute yes votes. A proposal that has no chance of passing and everybody ignores it because they all believe it will just never reach quorum can be passed at the very end of the voting period by a lot of surprise yes votes.

The way with which PFOffer protects against this is by allowing anybody to call the `checkVoteStatus()` on the PFOffer contract. That function will check that the voting has reached a particular quorum (number still under debate, it's set to 15% at the current version) and is X (number still under debate, it's set at 2 in the current version) days before the voting deadline.

Anyone can call this function. The contractor is **highly** incentivized to call it though since if this function does not succeed his proposal will not pass.

```js
pfoffer.checkVoteStatus.sendTransaction({from: contractor, gas: 400000});
```