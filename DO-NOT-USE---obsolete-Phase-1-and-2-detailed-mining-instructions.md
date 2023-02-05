#### 5. Optional Mining, does not earn Phase 3 Points  you can mine in the Official Ironfish pool**   

   -  Solo mining (same as Phase 1).    
   -  CAUTION: Solo mining or running your own pool is **not** recommended unless you have a LOT of hashpower (like 3-5+ machines). 
   -  Joining a mining pools is better for most smaller miners, so you can earn predictable IRON every day.
   -  After sync is complete, you can start a miner process in another terminal window:  
   - `ironfish miners:start -t N` where N is the number of mining threads you want to run.  

     - Maximize mining power with `ironfish miners:start -t -1`
         - "-1" means "all possible threads", like 16 threads on an 8-core, 16-hyperthread CPU.  Only recommended on a dedicated mining machine without a node.
     - Caution: The Node requires some CPU, like 1-2 cores of 2.5+ GHz.

     - Reserve some CPU power for the Node & other activities by using a positive number **less than 2x** the number of CPU cores for a shared machine.
         - `ironfish miners:start -t 24` would use 24 threads (3/4 of total capacity) on a 16-core, 32-hyperthread CPU  
         - On a shared Node + Miner machine, you want to reserve 1 or more threads for node & communications (for example start only 14-15 mining threads on an 8-core CPU with 16 hyperthreads)  

         - **NEW**: Default view shows this once:  
             -      Listening to node for new blocks
               - Hashrate ... 54.9 MH/s
           - Then it shows updates when you win a block:  
             - `Found block: 0000000006189501 3528 55.02 MH/s`  
             - `Block submitted successfully! 55.02 MH/s`
         - If you want to see every new block attempt, add `-v` in the string.  
             - Example: `ironfish miners:start -t -1 -v`  
 
 - **Mining Pool support is native in Iron Fish** since v 0.1.26 in Phase 2 
 
      - You can start your own pool, or participate in the Official Iron Fish pool.  
      - Pool participants receive fractions of mined testnet IRON coins based on their proportion of pool hashpower.  
      -  Pool mining benefit: no duplicate work for multiple mining machines or miner instances on high-core-count CPUs  

      - Official Iron Fish pool is a good option for small miners (e.g. 1-2 machines).  
      - There are other mining pools, but no central list.  See this Discord message: 
         - https://discord.com/channels/771503434028941353/828803908067262484/1064564548654354524 
      - For more pool info, see: https://github.com/iron-fish/ironfish/releases/tag/v0.1.26  
    - Ask questions in [Discord #mining pool - General](https://discord.com/channels/771503434028941353/953051680017117235)

#### 6. **General mining pool recommendations**   
 - There are 2 options to participate in pool: your own pool where you can add all your machines to pool. The other option is to participate in the official Ironfish pool.
  
  1) Your own local pool:  (good for combining mining results on multiple strong machines or miner instances on high-core CPUs) 
     - Not recommended for under 300 MH/s total hashrate. You may not mine any blocks within a day. 
     - Default `Iron Fish Pool` will give more IRON for smaller miners < 300 MH/s with present difficulty (11may22) 
    
     - First of all you need to run Ironfish node on your main machine and wait for full synchronization. Look at **[Section 4](#4-start-your-node-process-and-wait-for-sync-to-complete)**  

     - Decide on your private pool name. **Easiest and best is your Graffiti value.** 
        - Like Graffiti, this is **important for your pool rewards logging and payout**!

        - Configure pool name on your node:

           - '**ironfish config:set poolName name-goes-here**'  

        - Check it by displaying your whole config:  
           - `ironfish config:show`  

     - Next step is to run mining pool with no payouts (since you are running only your machines).
       Use this command to set up pool: 

       `ironfish miners:pools:start --no-payouts`
     - Now you are almost done and can make connection to your pool from every machine you have (LAN or remote):


       `ironfish miners:start -p <ip-address-of-your-node> -a <account-public-address>`  
           
         - Find your wallet address by typing `ironfish wallet:address`

            - The long public key string is your address. 
            - enter it into the miners:start command above.

       _Reminder: If your machines are located in different networks you have to forward **9034** port with firewall (e.g. UFW)._

  2) Mine on Official Ironfish Pool - good to get a little IRON for transaction fees (gas)
     - If you want to connect to the official pool, do the following while your node is running
       - A) Get your wallet's public address `ironfish wallet:address`
           - If it says no wallet, you can create a wallet with `ironfish wallet:create`
         - your public address is the long number string
           -
         -  start miner on Official Pool with one of these commands.  Substitute your public address instead of <public address> below
           -     
             - on a 2-core machine or VPS, mine with 1 thread using:     (-t 1 parameter below means "mine with 1 thread")
               -   `ironfish miners:start -t 1 -p pool.ironfish.network -a <public-address>`  
             - on a 4-core machine or VPS, you can mine with up to 3 threads:   (the -t 3 parameter below means "mine with 3 threads")
               -   `ironfish miners:start -t 3 -p pool.ironfish.network -a <account-public-address>`  

   
    - For more details on mining pools, see https://github.com/iron-fish/ironfish/releases/tag/v0.1.26
    - See also the Discord #miningpool-general channel: https://discord.com/channels/771503434028941353/953051680017117235
 
#### 7. **Mining FAQs** 
   - Q. How can I know if my solo miner is working? (not pool mining)
   - A. After you run a solo mining command like: ironfish miners:start -t 15
     - It will show '"starting to mine" and confirm the graffiti it is using (important to match yours!):  
       - `Starting to mine with graffiti: ProductGuy connecting to node`
       - `Connecting to node...`  
       - `Successfully connected to node`  
       - `Listening to node for new blocks`  

      - You won't see anything else until your machine wins a block.  You can confirm activity by checking that your CPU is busy.
     - Alternatively, you can enable `-v` "verbose" option to show Hashrate every few seconds, like on v.0.1.29 and earlier:
       - `ironfish miners:start -t 15 -v`
       - Then every few seconds you will see a line like this:
           - Hashrate ...  58.80 MH/s (588032921

   - Q. If I stop my miner and restart it, will I lose anything?
   - A. No, only a gap in hashpower for as many minutes as it's stopped.
       - Your submitted transactions are safe and permanent on the blockchain. 
       - Your Testnet points for hosting a node are assigned automatically from telemetry.
       - Your node will retain your block count and IRON tokens in your local Account.

#### 8. **Mining Performance FAQs**
   - Q. How can I know how powerful my machine is?
   - A. The number in your miner command window like "60.09 MH/s" above is your `hashrate`, a measure of the computing power of your machine  
         - Machines with hashrates < 50 MH/s may take more than a week to mine a block  
         - Machines with hashrates > 300 MH/s will usually mine a few blocks in a week  
         - These numbers will change as the network grows. They are also quite variable due to randomness!  
   - Q. How long will it take my machine to mine a block?
   - A. It's hard to predict. Could be some days or even weeks.
   - Q. Can I combine machines to get more hashrate?
   - A. Yes.  Best way is to combine them in a mining pool - your own, or the Iron Fish one. There are other third-party pools. 
           - See   [**General mining pool recommendations**](https://github.com/iron-fish/ironfish/wiki/Getting-Started#general-mining-pool-recommendations) above  
   - Q. How can I get Testnet Points since mining does not earn points in Phase 3?
   - A. See all the other ways you can contribute and win [Testnet Points](https://testnet.ironfish.network/about)
       - You need to request points for Submitting Pull Requests or Bugs using the buttons on that page.
       - It may take a few days to receive points; the Developers are improving the code _and_ reviewing many submissions
          - Please be patient with them. Thanks!

#### 9. **Example mining machine performance** 
   - Q. What are some example machines and their hashrates?
   - A.: 
      - 2-core late 2020 Athlon Silver 2-core, 2-thread laptop chip: 6.5 to 7 MH/s,
          - enough to earn 1 IRON per 8 hours in Official Pool on 22 Jan 2023
             - 1 IRON is enough for whole Testnet Phase 3 for submitting transactions like minting, burning, sending
      - 4-core 2012 MacBook Pro: 9 MH/s   - gets hot, unlikely to mine any  blocks in solo mining
      - 6-core 2018 MacBook Pro: 19 MH/s  - gets hot, low likelihood to mine blocks, but has happened
      - 8-core Ryzen 7 5700G: 70 MH/s at 4.1 GHz on V0.1.62 in Phase 3 - earning about 3 IRON/hour in official pool on 21 Jan 2023
      - 16-core Ryzen 9 5950X: 110 MH/s   - an efficient Iron Fish mining machine! Very popular
      - For more exotic and powerful systems (EPYC, XEON), read through the [Mining channel](https://discord.com/channels/771503434028941353/828803908067262484) in our Discord  
