# Questions

## UPDATE - Testnet Phase 1 (mining, community, promotion) and rewards points ended Friday 11March22 at block 150,000.
  - Prior contributions entered by noon PST / 20:00 UTC Saturday 12Mar are under review by the Team. 
  - Please be patient, it will likely take a couple of weeks for the Team to review over 1000 recent submissions. Thanks!
  - No points will be given for new contributions during this time between Phases

**OK to Pause Mining**

  - There are no more mining rewards after block 150,000, and Phase 2 will have a different focus than mining.

  - If you are paying server rent or have high electricity bills, you can stop or reduce mining.

  - You may want to back up your wallets (accounts) on machines you pause or stop or quit renting, in order to retain your Testnet Phase 1 IRON coins.
     - You can do that with the CLI command: `ironfish accounts:export AccountName`, where AccountName is "default" or whatever your active account name is, if you created one with a unique name.  You can see your active account name by `ironfish accounts:list`.

However, **you are welcome to continue to mine** to continue to stress-test the network. 
  - Newly mined coins after 11 March won't have any value or reward, but may be useful in Phase 2 for transaction testing, etc.

### Testnet Phase 2 will be announced in a few weeks. 
  - Participation Goals and Rewards are under consideration.

### To get updates about Phase 2, visit the [#choose-alerts](https://discord.com/channels/771503434028941353/850542112617005066) Discord channel and select the notifications you want to receive.

  - The next Pulse Chat will be Friday 8 April at 12:00 PDT. 
  - See the "1 event" at the top of the left frame in the [Iron Fish Discord](https://discord.gg/wycaHB9y)  

You can also visit the [#announcements](https://discord.com/channels/771503434028941353/816795744680935445) Discord Channel to see updates.

To view the Monthly Pulse chat, summary, and recording from Friday, 11 March 2022, visit the [#monthly-pulse-chat](https://discord.com/channels/771503434028941353/910978541556994098) channel.

  - Monthly Pulse audio calls are held on the 2nd Friday of each month at 12:00 noon US Pacific Daylight Time (PDT = California) = 19:00 UTC  

  - The next Pulse Chat will be Friday 8 April at 12:00 PDT. 
  - See the "1 event" at the top of the left frame in the Iron Fish Discord.

### How long will the incentivized testnet run for?
The testnet will run until the Iron Fish node is stable, feature-complete, and ready for mainnet 🎉 
You can check roadmap updates here: https://ironfish.network/roadmap
 - there is a new detailed Engineering Roadmap link on that page.

### Can I participate in the Incentivized Testnet if I’m in the US? #
Yes. Please see Testnet Guidelines for more details.

### How do I get points for mining blocks? # 
**Mining no longer earns points as of 12 March 2022**  
  - From Testnet Phase 1: First, you must register and confirm your account via email for the incentivized testnet. You must set your graffiti in your node to be what you registered with in https://ironfish.network/. To set your graffiti in your node, see the docs section on mining.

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

Testnet Phase 2 (April or May 2022?) may have different requirements or recommended configurations. Stay tuned.

### I mined a block, but I'm not getting points for it. Why is that?
Even if your miner successfully mined a block, there's a chance that someone else has mined a competing heavier block that the network has chosen over your block. This is the difference of a block being on a fork versus on the main (or canonical) chain. Only blocks accepted as part of the canonical chain earn you points.