# Questions

**Update: Testnet Phase 3 ends *EARLY* - now on Saturday 23feb23** 
  -  Reason: to botnet /sybill attack - bad actors unfairly getting points diluting real users share of mainnet tokens!


### How do I get started?
A: The best way to setup is to use the npm install -g ironfish command, you can read more about it here: https://ironfish.network/docs/onboarding/installation-iron-fish

### How often do I need to upgrade the node?
A: Every node needs to be upgraded to the latest version within 7 days from the upgrade. Kindly subscribe to our #announcements channel on Discord for updates regarding the same.

### What do I need to do to ensure I get testnet hosting reward points?

A: To earn testnet hosting reward points, one needs to ensure the following:

1: Sync should be complete.
In the response to `ironfish status`, you’d see that the Syncer is 'idle' when the sync is complete.

Else, it appears as 'In Progress'

To sync up faster, use our blockchain snapshot. The command to do so is 
`ironfish chain:download`

2: Ensure that telemetry is enabled.
You can see In the response to `ironfish status` whether Telemetry is disabled.
In case it isn't, the command to enable it as follows: 
`ironfish config:set enableTelemetry true`
Once telemetry is enabled, the same is reflected in status.

3: Ensure you’ve upgraded your node to the latest version of the network within a week from version launch.
Ex: You’re on v0.1.64 released more than a month ago while the latest version v0.1.67 was released 10 days ago.
In such a case, you’d not receive points for node uptime or even transactions carried out as the node is not connected properly to the network.
If you installed using npm you can upgrade to the latest version by running `npm install -g ironfish`

4: Ensure that graffiti is setup.
You can do so by running the command `ironfish testnet`. (Which also enables telemetry)

## Wen token, ser?
   - There is no pre-sale.  Anyone offering to sell you IRON is a scammer.  
   - Please report the Discord user details (@name#number) in [#report-scams](https://discord.com/channels/771503434028941353/923301303420084224)
     - This helps us ban them
   - Advice: disable "allow direct messages from server members", in your Discord settings for Iron Fish  
     -  Gear in lower left in your Profile, Privacy & Safety tab

## UPDATE 

### How can I get news?   
  
  - Follow [#announcements](https://discord.com/channels/771503434028941353/816795744680935445) Discord channel
 
  - Monthly Pulse audio calls are held on the 2nd Friday of each month late morning US Pacific time 
     - Next one is will be in mid-February 2023   
     - Register in [#choose-alerts](https://discord.com/channels/771503434028941353/850542112617005066) Discord channel to receive an alert 1 hour before

     - How to get notified about Phase 3 and releases [here](https://github.com/iron-fish/ironfish/wiki/FAQ#to-get-updates-about-phase-2-visit-the-choose-alerts-discord-channel-and-select-the-notifications-you-want-to-receive)  
  

### How long will the incentivized testnet run for?
The testnet will run until the Iron Fish node is stable, feature-complete, and ready for mainnet 🎉 
You can check roadmap updates here: https://ironfish.network/roadmap
 - there is a new detailed Engineering Roadmap link on that page.

### Can I participate in the Incentivized Testnet if I’m in the US? #
We are in compliance with the rules and regulations here in the US for token distribution, thus they will not be available for the airdrop.
Testnet Eligibility for other locations across the globe will be confirmed soon.

 - Rules for everyone:
  - Please see the Testnet Phase 3 Info page: https://testnet.ironfish.network/about  

  - First, you must register and confirm your account via email for the incentivized testnet. 
  - You must set your graffiti in your node to be what you registered with in https://ironfish.network/  
  
  - More info in the [Getting Started](https://github.com/iron-fish/ironfish/wiki/Getting-Started) page of this Wiki on registering and configuring your node  


### Phase 3 Transaction Questions: 

See also [transaction reference](https://ironfish.network/docs/onboarding/send-receive-iron-fish-transactions)  

Q: I sent my transactions, but I am not getting any points!

A: A few things could be going wrong:
1. **Asset name does not equal graffiti.** Check the asset you minted has the asset name equal to your graffiti. If it is not, remake your asset with the name of graffiti and send your transactions again.

2. **Burn/Send with your custom asset**. Check that your burn/send was for your custom asset, not IRON. Burning or sending IRON will not grant you testnet points. Resend transactions with your custom asset.

3. **Your node is not in sync with the network**. You can check this by running `ironfish status` command. You should see a row
`Blockchain 00000000003eaf7bf17d3a77bff7aea944ac0d487f31dd831dab66a95e166e5b (3629), Since HEAD: 1m 51s (SYNCED)`
Make sure that your chain height (in the example above it is 3629) is close to the same height seen at [the block explorer homepage.](https://explorer.ironfish.network/) If it is not, wait for your node to sync.

4. Please wait! It can take up to 15 minutes for your leaderboard points to accurately reflect the blockchain.


### I’ve created, sent, and burnt an asset but I have not received the testnet points for it. 
-Check if your asset name is the same as your graffiti, as that is essential to earn testnet points during Testnet Phase 3 for these activities. You can read more about it here: https://testnet.ironfish.network/faq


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


### Phase 3 Node Questions: 

### If I run my node for 11 hours and stop it, then restart later, does the 11 hours get counted?  
A: If you run for 11 hours and get credited for 11 hours, then stop your node and start your node again later, you will then be credited another hour for a total of 12. **It's a running total that does not reset.**


### General questions: 

### Will there be a KYC process for participants in order to claim coins? #
Coins will be distributed to eligible participants. It's very likely a KYC process will be part of determining eligibility.

### What are the minimum hardware requirements for running a node?
Recommended minimum requirements from other members in the community are:
 * CPU 4 core  (node only with no miner could be 1-2 core, 4GB).
 * RAM 8GB RAM
 - For more information see [Getting Started Wiki: Mining Machine Performance](https://github.com/iron-fish/ironfish/wiki/Getting-Started#8-example-mining-machine-performance)

### I’m getting the ENOTEMPTY error during installation. How should I resolve this?
A: Here, delete that folder /user/lib/node_modules/ironfish and run the installation command again.


### I mined a block according to `ironfish status`, but I don't see IRON available to spend in `ironfish accounts:balance` Why is that?
 - Similar question:
 - In the output of `ironfish accounts:balance`: why is "Amount available to spend" sometimes less than "Balance"?

  - Even if your miner successfully mined a block, there's a chance that someone else has mined a competing heavier block that the network has chosen over your block. This is the difference of a block being on a fork versus on the main (or canonical) chain. Only blocks accepted as part of the canonical chain earn you coins that are "available to spend" and submit for transactions for Testnet points.

### How often can I earn points from the asset based testnet activities?
A: Asset based activities are limited to being rewarded once a week in Testnet Phase 3, but you can have rewards for node uptime for the entire duration of a week i.e. 24x7.

### I have a pending transaction, how do I cancel it?
A: Pending transactions get processed or drop off on their own, they need not be canceled. We do not have a cancelation command for transactions as of yet.


### What are the benefits of joining the mining pool?
A: During Testnet Phase 3, mining isn’t rewarded with testnet points, but this allows you to mine $IRON which is paid out every 2 hours, so you can choose to mine if you’d prefer. 


### What is Ironfish Faucet?
A: The command ironfish faucet allows you to get $IRON from the official network faucet. Kindly note this is limited to twice in a week, where the limit resets every Sunday until the end of Testnet Phase 3.

### How long does the Faucet take?
A: It can sometimes take a little while, in the meantime do ensure that your node is synced, so that you’d get accurate wallet balance information once you run the command for it.

### How long do I have to wait for the Trusted Setup? It shows an ETA of 431 hours in my case.
A: Please note that we are seeing about 2 minutes per contribution, which is faster than what the in-console timer assumes. So we do about 30/hour, or 720/day. You can estimate your wait time accordingly. (Note: This setup is not mandatory to participate in Testnet Phase 3.)
