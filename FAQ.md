# Questions

### How long will the incentivized testnet run for?
The testnet will run until the Iron Fish node is stable, feature-complete, and ready for mainnet 🎉 
You can check roadmap updates here: https://ironfish.network/roadmap

### Can I participate in the Incentivized Testnet if I’m in the US? #
Yes. Please see Testnet Guidelines for more details.

### How do I get points for mining blocks? #
First, you must register and confirm your account via email for the incentivized testnet. You must set your graffiti in your node to be what you registered with in https://ironfish.network/. To set your graffiti in your node, see the docs section on mining.

### Is there a GPU miner?
There is currently no official GPU miner, but there’s nothing stopping you from working on it!
  - Note that the mining algorithm will change before the main net release.
    - This is to avoid ASIC manufacturers getting a head start building for the current Blake3 algorithm

### Can points be retroactively applied for blocks mined before I registered and confirmed my account?
Points cannot be retroactively applied for blocks mined prior to the start of the incentivized testnet or prior to your account registration and confirmation.

### Can I claim points for blocks under a different graffiti than the one I registered with?
Points can only be earned for blocks with the same graffiti as your testnet account.

### Will there be a KYC process for participants in order to claim coins? #
Coins will be distributed to eligible participants. It's very likely a KYC process will be part of determining eligibility.

### What are the minimum hardware requirements for running a node?
Recommended minimum requirements from other members in the community are:
 * CPU 4 core
 * RAM 8GB RAM
 - For more information see [Getting Started Wiki: Mining Machine Performance](https://github.com/iron-fish/ironfish/wiki/Getting-Started#8-example-mining-machine-performance)

### I mined a block, but I'm not getting points for it. Why is that?
Even if your miner successfully mined a block, there's a chance that someone else has mined a competing heavier block that the network has chosen over your block. This is the difference of a block being on a fork versus on the main (or canonical) chain. Only blocks accepted as part of the canonical chain earn you points.