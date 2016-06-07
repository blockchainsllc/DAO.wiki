# Using the PFOffer contract.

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
    '0x0',  // This is a hash of the paper contract. Does not matter for testing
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

### Proposal Creation