  
  
## Announcement: - Phase 3 went live on 18 January 2023.  Node.js and Iron Fish upgrades are required from Testnet Phase 2


 - Find the current Iron Fish version here:  https://github.com/iron-fish/ironfish/releases
      - v0.1.64 as of 5 feb 2023

   - NOTE - you must **Upgrade Iron Fish to current version within 1 week of each release** in order to continue to receive Testnet points for running a node.  

 - Testnet Info and Points-earning rules here: https://testnet.ironfish.network/about#guidelines

 - Official installation instructions here: https://www.ironfish.network/docs/onboarding/iron-fish-tutorial

 - Prior to Phase 3 launch, **we reset the chain**, and there is **another mandatory update to v0.1.58+** with a new genesis block.
     - Running a node is an important part of Phase 3
     - Mining is *not* a part of Phase 3 (no testnet points)
        - You can mine for fun, but there will be no carry-over of Phase 3 coins to Mainnet coins
        - Pool mining on Official Ironfish Pool even with 1-2 cores is a good way to get some ORE for transaction gas.
        - Consider if you are not getting ORE from Faucet.
        - For instructions search below for "Official Ironfish Pool"

     - No carry-over of old IRON coins from Phase 1 or Phase 2
     - Your Phase 1 and Phase 2 incentive points are safe.  
     - You can see your Phase 1 Points here: https://phase1.testnet.ironfish.network/leaderboard
     - You can see your Phase 2 Points here: https://phase2.testnet.ironfish.network/leaderboard


Node HW minimum is at least 2 cores at 2.5 GHz or higher, 8 GB RAM (4GB if you won't be mining)
       - at least 100 GB free space on an SSD or hard disk.
   - Network bandwidth requirement is low, under 1Mbps upstream and downstream.  
      - Current Phase 3 average node traffic is under 30 Kbps upstream & downstream, with an occasional burst of 1 Mbps.

   - Another good HW choice is 4 cores, 8GB RAM, 100+ GB free space, but the extra 2 cores are not really used unless you do mining to get some IRON for transaction fees instead of the faucet.
   - You could mine with 2-3 cores on such a system to earn a little ORE for gas for transactions
    - for pool mining instructions, search for `Official Ironfish Pool` below

If you participated in Phase 2, you will need to upgrade 2 things and reset ironfish

   - Node.js version to 18.x here: https://nodejs.org/en/download/
      - download and run the appropriate installer.  
         - Be sure to check the box for *"install other necessary software"* and take the defaults
        - Do this *before* upgrading iron fish
   
   - Ironfish version via your typical upgrade mechanism
     - For most participants (Windows, Intel Mac, direct Linux (not Docker), 
       - Upgrade ironfish by `npm install -g ironfish` in a PowerShell or CMD terminal window

   - run this in a terminal window: `ironfish reset`
      -  it will erase your Phase 2 database, required for the Phase 3 network reset
         
   - After doing both these upgrades and reset, you can start your iron fish node the usual way: `ironfish start` 

It is **not** recommended to install from source using GitHub unless you are a developer and will be contributing to code improvements.


NOTE - Mining will **not** work with the Wallet Address that you used in Phase 2.

 - After updating, you should run **`ironfish reset`** to clear your local data. 

   - See [Updating Iron Fish](https://github.com/iron-fish/ironfish/wiki/Getting-Started/_edit#9-updating-iron-fish) below  

   - You **may also** need to **create a new account** with **`ironfish wallet:create`**

   - Find your wallet address by typing `ironfish wallet:address` 
      - The long public key string is your address. Use it for receiving IRON from pool mining

 - **Info and sign-up page for Testnet Phase 3 has been posted, see https://testnet.ironfish.network/about**
 
     - **Please read Phase 3 FAQs here: https://testnet.ironfish.network/faq**

 - If you registered in Phases 1 or 2, you are already registered for Phase 3.  

 - If you never registered, go to the https://testnet.ironfish.network/signup, register an email and blockGraffiti
   - You will need to register in order to collect points
   - Only 1 email and graffiti per person.  **No multiple accounts!**
      - Multiple machines and miners with 1 graffiti are OK.
 

 - In Phase 3, we reward people for
    - Minting and Burning assets, where the asset name is your graffiti (You can mint and burn 1X/week)
    - Sending assets, where the asset name is your graffiti (You can send assets 1X/week)
    - Contributing to our code base
    - Finding bugs
    - Running a node
  Please note that mining will not be rewarded, though you are free to mine for fun, if you like.

 - How to get notified about releases and news [here](https://github.com/iron-fish/ironfish/wiki/FAQ#to-get-updates-about-phase-2-visit-the-choose-alerts-discord-channel-and-select-the-notifications-you-want-to-receive)  

## Overview and Table of Contents: 
1.   **[Sign up for the Testnet](#1-sign-up-for-the-testnet)**  
1.   **[Install Iron Fish](#2-Install-Iron-Fish)**  
1.   **[Configure your node to use your blockGrafitti from your Testnet registration](#3-Configure-your-node-to-use-your-blockGraffiti-from-your-Testnet-registration)**  
1.   **[Start your node process, wait for it to sync with the blockchain](#4-start-your-node-process-and-wait-for-sync-to-complete)**  
1.   **[Start Mining](#5-start-mining---you-can-mine-solo-or-in-a-pool)**  
1.   **[General Mining Pool Recommendations](#6-general-mining-pool-recommendations)** 
1.   **[Mining FAQs](#7-mining-faqs)**  
1.   **[Mining Performance FAQs](#8-mining-performance-faqs)**  
1.   **[Example mining machine performance](#9-example-mining-machine-performance)**
1.   **[Updating Iron Fish](#10-updating-iron-fish)**  
1.   **[References](#11-references)**  

## Details:
#### 1. Sign up for the Testnet 
   - Visit https://testnet.ironfish.network/signup and register
   - Q. What should I put for my Graffiti?
   - A. It doesn't matter. It's like a nickname or label. 
      - **The graffiti is how we credit you for submitting transactions and other incentivized activities.**  
        - **Your node/miner must use it.**  
      - You could use your Discord handle, or something completely different, unique to you.
      - Maximum graffiti length is 32 chars. 
      - The registration page checks that your graffiti is unique.
   - Q. How can I verify my registration and graffiti?
   - A. Log into the [Leaderboard](https://testnet.ironfish.network/leaderboard). 
       - Search for your graffiti, click into your line, view your individual page.  
       - That whole URL is your **`User ID`** that you will use below with `testnet` command.  

      - Tip: you can bookmark your Leaderboard page (ending in your user ID number) to easily see your points  


#### 2. [Install Ironfish](https://ironfish.network/docs/onboarding/installation-iron-fish)
 

   - _CPU mining, no GPU required_, but there are 3rd party mining pools that support GPU mining  

   - The easiest installation method for Windows and Linux uses `npm` in a terminal window.

   -  **Windows npm:**  
       - Install current Node.js 18.x from https://nodejs.org/en/download/
          -- **Important:** during the install, check the box for **"Also Install required tools"** so you get Chocolatey and Python.
       - Install a command-line Git client.  
          - One option on Windows is:  https://git-scm.com/download/win    
             - Take the defaults
       - In a CMD window(terminal): (any directory is OK), install Iron Fish:   
         -  `npm -g install ironfish`  
          
           - The same command is used for updating versions   
     
   - **Linux npm:**  
       - Install current Node.js 18.x from [https://nodejs.org/en/download/](https://tracker.iplocation.net/hpyw/)

       - Install `git`: 
          - `sudo apt install git`

       - Install build-essential/base-devel package:
          - `sudo apt update` 
          - `sudo apt install build-essential` 
    
       - Install Iron Fish:
         -  `npm -g install ironfish`  

          - The same command is used for updating versions    
 
   - All official installation methods are described here: https://ironfish.network/docs/onboarding/installation-iron-fish  
 
     - There are installation options for:
       - [Native on Intel Mac via Homebrew (still the easiest method for Intel Macs)](https://ironfish.network/docs/onboarding/installation-iron-fish#homebrew)  
       - Docker on Windows or Linux
       - From source code on Windows, Linux, or Mac M1 (needed for developers only)
          - Via Git client, or
          - Download and unzip source files



#### 3. **Configure your node to use your blockGraffiti from your Testnet registration**  
   - _**Setting your graffiti in the node** is **very important**_   
   - **Without it**, transactions you submit and node hosting time **will not be credited to you**, and **cannot be retroactively added**. 
   - Your submitted transactions are permanently stored into the blockchain with graffiti setting in your node's configuration when the block is mined or transaction is submitted.

   - Run `ironfish testnet` in a terminal window, hit <Enter>  
         - OR, if you installed from source, cd to the ironfish-cli directory and run `yarn start:once testnet <Enter>`  
      - You will be prompted:
    -  `Enter the user graffiti or url to a testnet user like https://testnet.ironfish.network/users/1080`  
    -  `User Graffiti or URL:`  

   - The **`User ID`** it is asking you for is the **URL** to your testnet user, like **`https://testnet.ironfish.network/users/1080`**  

   - Q. How can I find my User ID URL?
   - A. Find **your `user ID`** by searching for your blockGraffiti in the [Leaderboard](https://testnet.ironfish.network/leaderboard) and clicking into your line.  
      - Then **copy the URL of that page**, which ends in your User Number. The **URL** is your `User ID`

     - Paste the URL, hit Enter. 
       - Confirm the change.  It's OK that it changes your Graffiti and Node Name.  Node Name is not used. 

   - Q. How can I check that my graffiti and Node Name were set correctly in my node?
   - A. View them by running `ironfish config:show` from a terminal window 

  
   - **If you [installed from source code](https://ironfish.network/docs/onboarding/installation-iron-fish#from-source), you will run Ironfish commands by typing `yarn start:once <command>` instead of `ironfish <command>`**
 
      - From a terminal window, `cd` to the `ironfish-cli` directory
        - On Windows, this is usually at `C:\Users\<username>\Source\ironfish-cli`
        - On Linux, it's usually at `~\Source\ironfish-cli`
      - Example command:  `yarn start:once config:show`  
      - Yarn Command Reference: [Node and Miner Commands](https://github.com/iron-fish/ironfish/tree/master/ironfish-cli#starting-the-cli) (`yarn start` format) 

#### 4. **Start your Node process and wait for sync to complete**  
   - Type one of these in a terminal window:  
      - On an Intel Mac or system installed with `npm` method above: `ironfish start`
      - If installed from source: `yarn start start`  (most people should not use source method)

      - Once started, a new node will **sync with the blockchain for at least 2 hours**, up to several hours
         - Log messages will show the percent of syncing
         - You can check status of your node in a separate terminal window with the command `ironfish status -f`
         - After initial sync, if you stop and re-start your node, it will sync up within seconds or minutes
   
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

#### 10. **Updating Iron Fish**
 - If you installed Iron Fish using the command `npm -g install ironfish', run it again to update.
 - Ensure you upgrade to Node.js 18.x for Phase 3, else node and miner won't work.


 - **If you [installed from source code](https://ironfish.network/docs/onboarding/installation-iron-fish#from-source),

   - Run all commands from the root (top-level) Iron Fish directory. If you are unsure, if you do `ls` or `dir`, you should see files like `CODE_OF_CONDUCT.md` and `CONTRIBUTING.md`

1. Update your local code from GitHub (example using `git` cli, whatever method you got the code from GitHub originally should work)
    1. `git fetch`
    1. `git pull --ff-only`
1. `yarn clean`
1. `yarn install`
1. `yarn build`

   - If for some reason the first 2 `git` commands fail, or you are unsure, you can always delete the folder and download from GitHub again, following the instructions from the README.



#### 11. **References:** 

Command References:
  - [Standard CLI commands reference](https://ironfish.network/docs/onboarding/iron-fish-cli) (`ironfish <command>` format)  

  - `yarn start` Command Reference: [Node and Miner Commands](https://github.com/iron-fish/ironfish/tree/master/ironfish-cli#starting-the-cli)

[Testnet Rules and ways to earn points](https://testnet.ironfish.network/about) 

[Testnet FAQs with more details about minting, etc](https://testnet.ironfish.network/faq)  

[Iron Fish Website](https://ironfish.network)
[Roadmap](https://ironfish.network/roadmap) (high level)  

[White Paper](https://ironfish.network/docs/whitepaper/1_introduction)  

[Tokenomics in the future Mainnet](https://ironfish.network/docs/whitepaper/4_mining#include-the-miner-reward-based-on-coin-emission-schedule)

[Network Participation and Hashrate Difficulty Charts](https://explorer.ironfish.network/charts)

[Block Explorer](https://explorer.ironfish.network)


### You can ask questions in our Discord at https://discord.com/channels/771503434028941353/828767731305676810  
