# Questions

**Testnet Phase 3 ended on 25feb23.  Mainnet starts on April, 20th 2023 at 9am PST**   


### Q: How do I get started?
A1: The best way to setup is to use the npm install -g ironfish command, you can read more about it here: 
https://ironfish.network/use/get-started/installation
A2: see [Getting Started](https://github.com/iron-fish/ironfish/wiki/Getting-Started)

### How often do I need to upgrade nodes and miners in Mainnet?
A: It's good practice to update within a few days of release, to get the latest improvements and bug fixes. 
  -  Kindly subscribe to our #announcements channel on Discord for updates regarding the same. You will need to follow your miner developer's instructions for updates to your miner.

### How can I see my IRON balance on my walle, from Testnet rewards or mining on Mainnet?

A: You need a running node on current version that's synced with the mainnet blockchain

1: Sync should be complete.
In the response to `ironfish status`, you’d see that the Blockchain line says SYNCED, and Syncer is 'idle' when the sync is complete.

Else, it appears as 'In Progress'

To sync up faster, use our blockchain snapshot. The command to do so is 
`ironfish chain:download`

2: I'd like to share my node's health with Iron Fish. How can I do that?
A: Ensure that telemetry is enabled.
You can see In the response to `ironfish status` whether Telemetry is disabled.
In case it isn't, the command to enable it as follows: 
`ironfish config:set enableTelemetry true`
Once telemetry is enabled, it will show "STARTED" in status.

3: Ensure you’ve upgraded your node to the latest version of the network regularly.
Ex: Version 1.70 and below will not run on current pre-mainnet blockchain network as of 24 March
If you installed using npm you can upgrade to the latest version by running `npm install -g ironfish`

4: Ensure that graffiti is setup.
You can do so by running the command `ironfish testnet`. (Which also enables telemetry)

## Wen token, ser?
   - There is no pre-sale.  Anyone offering to sell you IRON is a scammer. The Iron Fish team cannot state when/where the token will be listed on an exchange.  
   - Please report the Discord user details (@name#number) in [#report-scams](https://discord.com/channels/771503434028941353/923301303420084224)
     - This helps us ban them
   - Advice: disable "allow direct messages from server members", in your Discord settings for Iron Fish  
     -  Gear in lower left in your Profile, Privacy & Safety tab

## UPDATE 

### How can I get news?   
  
  - Follow [#announcements](https://discord.com/channels/771503434028941353/816795744680935445) Discord channel
 
  - Monthly Pulse audio calls are held on the 2nd Friday of each month late morning US Pacific time 
     - Next one will be in mid-April 2023   
     - Register in [#choose-alerts](https://discord.com/channels/771503434028941353/850542112617005066) Discord channel to receive an alert 1 hour before



### Can I receive reward IRON in the Incentivized Testnet if I’m in the US? #
  - See this article: https://testnet.ironfish.network/faq#us-token-distribution

 - Rules for everyone:
  - Please see the Testnet Info page: https://testnet.ironfish.network/about  
  - See also the [Testnet Rewards Guide blog post](https://ironfish.network/blog/2023/02/28/testnet-rewards)   

  
  - More info in the [Getting Started](https://github.com/iron-fish/ironfish/wiki/Getting-Started) page of this Wiki on registering and 

Q: **I can't access my wallet**  
A:  - Your node may not be in sync with the network**. 
    - You can check this by running `ironfish status` command. You should see a row
`Blockchain 00000000003eaf7bf17d3a77bff7aea944ac0d487f31dd831dab66a95e166e5b (3629), Since HEAD: 1m 51s (SYNCED)`
 - Make sure that your chain height (in the example above it is 3629) is close to the same height seen at [the block explorer homepage.](https://explorer.ironfish.network/) 
 - If it is not, wait for your node to sync.



Q:  I see insufficient balance errors when trying to send transactions quickly one after another. 
A: Transactions use something similar to the UTXO model in Bitcoin (but not the same). Think of it this way:
- 1. You mine a block and you get a special $20 bill with all this cryptographic info inside.
- 2. You send $5 to an address using this special bill.
- 3. The $20 bill gets destroyed and then bills for $5 and $15 get created. Both have all the fancy cryptographic info inside as well.
- 4. To get your $15 bill back, the network has to confirm your transaction, which means that it has to verify that the cryptographic info is actually valid and then include that transaction in a mined block.
- 5. When all that happens, you will eventually receive the mined block with your transaction and your $15 bill will show up in your wallet. Then you will have sufficient funds.

A2: More detailed explanation when you have multiple 20-iron "notes" in your account from mining 3 blocks:
  - Lets say you mined 3 blocks, so your balance is 60 $IRON, which you received in 3 different transactions (creating 3 notes)
  - You deposit once, which would spend 0.1 IRON from one of those notes, which would make the entire 20 IRON note unspendable until the transaction is confirmed. 
  - You now have a remaining available balance of 40 (but a total balance of ~59.9 once its confirmed and change is returned).
   - You could deposit again immediately, which would leave your available balance as 20 (but a total unconfirmed balance of ~59.8).
   - If you deposit one more time before the transactions are confirmed, you'd have 0 IRON available until your transactions are confirmed
     - Which would result in an Insufficient Funds error if you tried to do `ironfish deposit` or `ironfish send` before confirmation.

Q: I received tokens from airdrop, but I do not see them in my wallet.

A:  One would need to upgrade/update their wallet by following these steps: 
1. Install npm install -g ironfish
2. Migrate to mainnet ‘ironfish mainnet’
3. Start your node on mainnet ‘ironfish start’

After this your node will start syncing the chain and your wallet will start scanning blocks for transactions.



### General questions: 

### What are the minimum hardware requirements for running a node in mainnet?
Recommended minimum requirements:
 * CPU 4 core 
 * RAM 8GB RAM
 * SSD or HDD: 250GB - 512GB to run a node on mainnet for a year
 *


### I mined a block according to `ironfish status`, but I don't see IRON available to spend in `ironfish accounts:balance` Why is that?
 - Similar question:
 - In the output of `ironfish accounts:balance`: why is "Amount available to spend" sometimes less than "Balance"?

  - Even if your miner successfully mined a block, there's a chance that someone else has mined a competing heavier block that the network has chosen over your block. This is the difference of a block being on a fork versus on the main (or canonical) chain. Only blocks accepted as part of the canonical chain earn you coins that are "available to spend" and submit for transactions for Testnet points.

### How often can I earn points from the asset based testnet activities?
A: Asset based activities are limited to being rewarded once a week in Testnet Phase 3, but you can have rewards for node uptime for the entire duration of a week i.e. 24x7.

### I have a pending transaction, how do I cancel it?
A: Pending transactions get processed or drop off on their own, they need not be canceled. We do not have a cancelation command for transactions as of yet.


### What are the benefits of joining the mining pool?
A: You can earn Mainnet IRON.  Earning rate will depend on HW, with GPUs most effective.
 - CPU mining, even on a 16-core fast CPU, likely won't return much IRON for the electricity it costs



