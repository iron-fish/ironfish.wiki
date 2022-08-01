# Questions

## Wen token, ser?
   - There is no pre-sale.  Anyone offering to sell you IRON is a scammer.  
   - Please report the Discord user details (@name#number) in [#report-scams](https://discord.com/channels/771503434028941353/923301303420084224)
     - This helps us ban them
   - Advice: disable "allow direct messages from server members", in your Discord settings for Iron Fish  
     -  Gear in lower left in your Profile, Privacy & Safety tab

## UPDATE 


### Testnet Phase 2 Started just after noon PDT US Time Tues 10 May, = 1900 UTC.
    - Phase 2 Overview: we will reward people for:
      - Finding bugs
      - Contributing to our code base
      - Running a node
      - Sending IRON in transactions, which will require mining to get the IRON

### How can I get news?   
  
  - Follow [#announcements](https://discord.com/channels/771503434028941353/816795744680935445) Discord channel
 
  - Monthly Pulse audio calls are held on the 2nd Friday of each month at 12:00 PM US Pacific Daylight Time (PDT = California) = 19:00 UTC  
     - Next one is May 13   
     - See the 1 Event at the top of the Discord channel list  

     - How to get notified about Phase 2 and releases [here](https://github.com/iron-fish/ironfish/wiki/FAQ#to-get-updates-about-phase-2-visit-the-choose-alerts-discord-channel-and-select-the-notifications-you-want-to-receive)  
  

### How long will the incentivized testnet run for?
The testnet will run until the Iron Fish node is stable, feature-complete, and ready for mainnet 🎉 
You can check roadmap updates here: https://ironfish.network/roadmap
 - there is a new detailed Engineering Roadmap link on that page.

### Can I participate in the Incentivized Testnet if I’m in the US? #
Yes. 

 - Rules for everyone:
  - Please see the Testnet Phase 2 Info page: https://testnet.ironfish.network/about  

  - First, you must register and confirm your account via email for the incentivized testnet. 
  - You must set your graffiti in your node to be what you registered with in https://ironfish.network/  
  
  - More info in the [Getting Started](https://github.com/iron-fish/ironfish/wiki/Getting-Started) page of this Wiki on registering and configuring your node  

### Phase 2 Transaction Questions: 

See also [transaction reference](https://ironfish.network/docs/onboarding/send-receive-iron-fish-transactions)  

Q: How do I get points by creating transactions?
A: First, mine some IRON by joining a pool (Iron Fish Pool is easiest - the default, and also best for small miners with less than 300 MH/s hashrate).  
   - As soon as you have > 0.1 IRON, you can send it to the `IRON BANK`, 0.1 IRON at a time.  
   - The easiest way to send IRON is `ironfish deposit`, which will earn 1 point.  
   - Note that some time between `deposit` or `send` commands is required to let your previous transaction(s) finalize. 
        - Each transaction has to be confirmed on the blockchain and your "change" (UTXO) be returned to you.
        - For more info, see the "insufficient balance errors" question below.  

Q: Transactions aren't going through! I do `ironfish deposit` and it shows the transaction as pending but eventually just returns my $IRON.
A: As transaction count has increased on our testnet (about 200,000 per day!), we have found that a 1 $ORE fee doesn't always get your transaction processed by miners.

We are working on a fix for this - note that nothing is lost and your balance will just build up if you hit one of these periods of fee congestion.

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

Q: Can I automate sending transactions as soon as I have sufficient balance of IRON?
A: Yes, on Linux here are 2 ways contributed by Community members: (unofficial - YMMV) 
  - 1) Credit: @DaveC: 

      - I have this going in a cron job:  
           - `#!/bin/bash`      
           - `echo -en '\n' >> /var/log/deposits.log`  
           - `date >> /var/log/deposits.log`  
           - `/path/to/ironfish-0.1.32/ironfish-cli/bin/ironfish deposit --confirm >> /var/log/deposits.log 2>&1`  

  - 2) Credit @ChiaFTW 
       - Here's another way to do it in one line:  
          - `watch -n 600 "yarn start deposit --confirm" `  


### Phase 2 Node Questions: 

Q: If I run my node for 11 hours and stop it, then restart later, does the 11 hours get counted?  
A: If you run for 11 hours and get credited for 11 hours, then stop your node and start your node again later, you will then be credited another hour for a total of 12. **It's a running total that does not reset.**


### General questions: 

### Is there a GPU miner?
There is currently no official GPU miner, but there’s nothing stopping you from working on it!
  - Note that the mining algorithm will change before the main net release.
    - This is to avoid ASIC manufacturers getting a head start building for the current Blake3 algorithm

### Can points be retroactively applied for deposit transactions I sent before I registered and confirmed my account?
No, points cannot be retroactively applied prior to the start of the incentivized testnet or prior to your account registration and confirmation.

### Will there be a KYC process for participants in order to claim coins? #
Coins will be distributed to eligible participants. It's very likely a KYC process will be part of determining eligibility.

### What are the minimum hardware requirements for running a node?
Recommended minimum requirements from other members in the community are:
 * CPU 4 core  (node only with no miner could be 1-2 core, 4GB).
 * RAM 8GB RAM
 - For more information see [Getting Started Wiki: Mining Machine Performance](https://github.com/iron-fish/ironfish/wiki/Getting-Started#8-example-mining-machine-performance)


### I mined a block according to `ironfish status`, but I don't see IRON available to spend in `ironfish accounts:balance` Why is that?
 - Similar question:
 - In the output of `ironfish accounts:balance`: why is "Amount available to spend" sometimes less than "Balance"?

  - Even if your miner successfully mined a block, there's a chance that someone else has mined a competing heavier block that the network has chosen over your block. This is the difference of a block being on a fork versus on the main (or canonical) chain. Only blocks accepted as part of the canonical chain earn you coins that are "available to spend" and submit for transactions for Testnet points.