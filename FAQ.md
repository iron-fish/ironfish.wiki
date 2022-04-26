# Questions

## Wen token, ser?
   - There is no pre-sale.  Anyone offering to sell you IRON is a scammer.  
   - Please report the Discord user details (@name#number) in [#report-scams](https://discord.com/channels/771503434028941353/923301303420084224)
     - This helps us ban them
   - Advice: disable "allow direct messages from server members", in your Discord settings for Iron Fish  
     -  Gear in lower left in your Profile, Privacy & Safety tab

## UPDATE - Testnet Phase 1 (mining, community, promotion) and rewards points ended Friday 11March22 at block 150,000.
  - Prior contributions entered by noon PST / 20:00 UTC Saturday 12Mar were reviewed by the Team and leaderboard points were added. 
  - No points will be given for new contributions during this time between Phases

**OK to Pause Mining until start of Phase 2**

  - There are no more Phase 1 mining rewards after block 150,000

  - If you are paying server rent or have high electricity bills, you can stop or reduce mining until Phase 2  

However, **you are welcome to continue to mine** to continue to stress-test the network. 
  - Newly mined coins after 11 March won't have any value or reward.
  - The Testnet blockchain will be reset before start of Phase 2, so Phase 1 coins won't matter.

### Testnet Phase 2 will be announced in mid-April
  - Participation Goals and Rewards are being finalized.
You can learn more here: the April 8 Monthly Pulse. The recording is here: https://www.youtube.com/watch?v=msy5KHvMiGg&ab_channel=IronFish 
More details to be shared on our website soon!

    - Phase 2 Overview: we will reward people for:
      - Finding bugs
      - Contributing to our code base
      - Running a node
      - Sending IRON in transactions, which will require mining to get the IRON

### To get updates about Phase 2, visit the [#choose-alerts](https://discord.com/channels/771503434028941353/850542112617005066) Discord channel and select the notifications you want to receive.

  - Watch the [#announcements](https://discord.com/channels/771503434028941353/816795744680935445) Discord Channel to see updates.
  - The next Pulse Chat will be Friday 12 May at 11:30 AM PDT (18:30 UTC). 
  - See the "1 event" at the top of the left frame in the [Iron Fish Discord](https://discord.gg/wycaHB9y)  


To view the prior Monthly Pulse chat, summary, and recording from Friday, 11 March 2022, visit the [#monthly-pulse-chat](https://discord.com/channels/771503434028941353/910978541556994098) channel.

  - Monthly Pulse audio calls are held on the 2nd Friday of each month at 11:30 US Pacific Daylight Time (PDT = California) = 18:30 UTC  


### How long will the incentivized testnet run for?
The testnet will run until the Iron Fish node is stable, feature-complete, and ready for mainnet 🎉 
You can check roadmap updates here: https://ironfish.network/roadmap
 - there is a new detailed Engineering Roadmap link on that page.

### Can I participate in the Incentivized Testnet if I’m in the US? #
Yes. Please see Testnet Guidelines for more details.

### How do I get points for mining blocks? # 
**Mining no longer earns points as of 12 March 2022**  
  - See Phase 2 rules when they are published on the Testnet website

  - From Testnet Phase 1: First, you must register and confirm your account via email for the incentivized testnet. You must set your graffiti in your node to be what you registered with in https://ironfish.network/. 
  - More info in the [Getting Started](https://github.com/iron-fish/ironfish/wiki/Getting-Started) page of this Wiki on registering and configuring your node  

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
  - No mining points are earned after 11 March 22, when Testnet Phase 1 ended

 - Applies to the output of `ironfish accounts:balance`: why is "Amount available to spend" sometimes less than "Balance"?

  - Even if your miner successfully mined a block, there's a chance that someone else has mined a competing heavier block that the network has chosen over your block. This is the difference of a block being on a fork versus on the main (or canonical) chain. Only blocks accepted as part of the canonical chain earn you coins that are "available to spend".