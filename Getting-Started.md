Testnet history: - Phase 3 went live on 18 January 2023.

##  UPDATE -- Phase 3 ended on Saturday 25 Feb 2023 at 23:59 UTC.  

  - Your points were captured on the [Testnet Leaderboard](https://testnet.ironfish.network/leaderboard) for activities done by that day & time
  - Bug Reports and PRs are still being reviewed by the team.  Points should be awarded in early March.


## Mainnet will start on 14 March.  See [Mainnet Announcement] (https://discord.com/channels/771503434028941353/816795744680935445/1079856613902524426)  

### Testnet Rewards will be distributed some time after mainnet start. Expect KYC  
 - Watch #announcements Discord channel for news.  

- **For additional news, register in Discord channel [choose-alerts](https://discord.com/channels/771503434028941353/850542112617005066)**    


Instructions below will be updated before Mainnet starts.

##  What to do after end of Testnet Phase 3 (last Testnet Phase)  

1)  Good but not required: back up your wallet:  
    - run this in a terminal window: `ironfish wallet:export` and save the long string someplace safe.  
    - it's not really needed, but it's good practice for mainnet  
    - to export your seed words, run `ironfish wallet:export --mnemonic`

  - No Carry-over of Phase 3 IRON or other assets.  Mainnet will require an update that will zero out everyone's wallet.

  - You can still run a node or mine for fun and practice between end of Phase 3 and start of mainnet, but there are no rewards, and leftover Phase 3 coins or new coins you mine won't be worth anything.  

  - If you don't want to keep your node running,  

2) Delete the big things off your node to free up disk space:   Node.js directories, and .ironfish directory (under username)
  - You will need to reinstall if you want to run node again.

3) Stop your node
   - kill the processes or Ctrl-C out of the windows.  See the installation guide you followed for how.
   - If you used NodesGuru, see https://nodes.guru/ironfish/setup-guide/en


## In Mainnet:
 - You can run a node with CLI wallet in it, which is good for receiving and sending real IRON, and for collecting Mined IRON
 - You can mine.  Only GPUs will be effective, and in pools.  (CPUs are not powerful enough)
  - There are 2 known proprietary GPU pools: Zk.work and Hpool.
     - They have different payment policies.  You should read TOS to see if you want to participate
   - There may be other GPU pools

  - Iron Fish Official Pool is CPU-Only so far.  You could mine there with CPUs, but don't expect much IRON
    - In the future there may be GPU support in Ironfish Official Pool

    - See Section 6 below, Optional Mining on Official Ironfish Pool
 
    - Solo CPU mining or a small pool of a few CPU-only machines won't earn much or any IRON.  Don't waste time and electricity.


##  Current node version = 0.1.70 as of 27feb23
   - Upgrade your node according to the instructions you used to install.
   - For Iron Fish standard update "npm" method : see [Updating Iron Fish](https://github.com/iron-fish/ironfish/wiki/Getting-Started#10-updating-iron-fish)

 - Find the current Iron Fish version here:  https://github.com/iron-fish/ironfish/releases
    

## New to Iron Fish?  Jump down to [**Table Of Contents and Overview**](https://github.com/iron-fish/ironfish/wiki/Getting-Started#overview-and-table-of-contents)   


 - Official installation instructions here: https://www.ironfish.network/docs/onboarding/iron-fish-tutorial

 - Sufficient for Node, not miner

Node HW minimum is at least 2 cores at 2.5 GHz or higher, 8 GB RAM (4GB is OK if you won't be mining to get IRON for fees)
       - at least 100 GB free space on an SSD or hard disk.
 
   - Another good HW choice is 4 cores, 8GB RAM, 100+ GB free space, but the extra 2 cores are not really used unless you do mining 
   - You could mine with 2-3 cores on such a system to earn a little ORE for gas for transactions
    - for pool mining instructions, search for `Official Ironfish Pool` below

Network bandwidth requirement is low, under 1Mbps upstream and downstream.  
    - Current version average node traffic is under 100 Kbps upstream & downstream, with an occasional burst of 200Kbps to 1 Mbps.

   - Node.js version to 18.x here: https://nodejs.org/en/download/
      - download and run the appropriate installer.  
         - Be sure to check the box for *"install other necessary software"* and take the defaults
        - Do this *before* upgrading iron fish
   
   - Ironfish version via your typical upgrade mechanism
     - For most participants (Windows, Intel Mac, direct Linux (not Docker), 
       - Upgrade ironfish by `npm install -g ironfish` in a PowerShell or CMD terminal window


 
 - How to get notified about releases and news [here](https://github.com/iron-fish/ironfish/wiki/FAQ#to-get-updates-about-phase-2-visit-the-choose-alerts-discord-channel-and-select-the-notifications-you-want-to-receive)  

## Overview and Table of Contents: 
1.   **[Hardware and Network Bandwidth Requirements - Phase 3](#1-hardware-and-network-bandwidth-requirements---phase-3)**  
1.   ** - Testnet ended 25 Feb.
1.   **[Install Iron Fish](#3-Install-Iron-Fish)**  
1.   **[Configure your node to use your blockGrafitti from your Testnet registration](#4-Configure-your-node-to-use-your-blockGraffiti-from-your-Testnet-registration)**  
1.   **[Start your Node process, optionally download a snapshot, and wait for sync to complete](#5-start-your-node-process-and-wait-for-sync-to-complete)**  
1.   **[Optional Mining on Official Ironfish Pool](#6-optional-mining-on-official-ironfish-pool)** 
1.   **[Mining FAQs](#7-mining-faqs)**  
1.   **[Mining Performance FAQs](#8-mining-performance-faqs)**  
1.   **[Example mining machine performance](#9-example-mining-machine-performance)**  
1.   **[Updating Iron Fish](#10-updating-iron-fish)**  
1.   **[References](#11-references)**  

## Details:  
#### 1. Hardware and Network Bandwidth Requirements - Phase 3
   - Node HW minimum is at least 2 cores at 2.5 GHz or higher, 
     - 4GB if no mining, 8 GB RAM to mine a little to get IRON for transactions & fees (gas)
     - at least 100 GB free space on an SSD or hard disk.
 
   - A good HW choice is 4 cores, 8GB RAM, 100+ GB free space, but the extra 2 cores are not really used unless you do mining 
      - You could mine with 2-3 cores for a few hours on such a system to earn a little IRON for transactions and fees
      - for pool mining instructions, search for `Official Ironfish Pool` below

   - Network bandwidth requirement is low, under 1Mbps upstream and downstream.  
       - Current Phase 3 average node traffic is under 100 Kbps upstream & downstream, with an occasional burst of 200Kbps to 1 Mbps.




#### 3. [Install Ironfish](https://ironfish.network/docs/onboarding/installation-iron-fish)
 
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



#### 4. **[Configure your node to use your blockGraffiti from your Testnet registration](#4-configure-your-node-to-use-your-blockgraffiti-from-your-testnet-registration)**  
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

     - the `ironfish testnet` command also enables Telemetry, needed for getting points for running a node.

   - Q. How can I check that my graffiti is set correctly in my node?
   - A. View them by running `ironfish config:show` from a terminal window 

  
   - **If you [installed from source code](https://ironfish.network/docs/onboarding/installation-iron-fish#from-source), you will run Ironfish commands by typing `yarn start:once <command>` instead of `ironfish <command>`**
 
      - From a terminal window, `cd` to the `ironfish-cli` directory
        - On Windows, this is usually at `C:\Users\<username>\Source\ironfish-cli`
        - On Linux, it's usually at `~\Source\ironfish-cli`
      - Example command:  `yarn start:once config:show`  
      - Yarn Command Reference: [Node and Miner Commands](https://github.com/iron-fish/ironfish/tree/master/ironfish-cli#starting-the-cli) (`yarn start` format) 

#### 5. **Start your Node process, optionally download a snapshot, and wait for sync to complete**  
   - Type one of these in a terminal window:  
      - On an Intel Mac or system installed with `npm` method above: `ironfish start`  
      - If installed from source: `yarn start start`  (most people should not use source method)  

      - Once started, a new node will **sync with the blockchain for at least 2 hours**, up to several hours  
         - Log messages in the node terminal window will show the percent of syncing  
         - You can check status of your node in a separate terminal window with the command `ironfish status -f`  
         - After initial sync, if you stop and re-start your node, it will sync up within seconds or minutes  

     - If syncing is slow, you can jump ahead by stopping your node, downloading a current snapshot of the database, starting node again
      - See [Discord #snapshot-alerts](https://discord.com/channels/771503434028941353/1044346709389627473)
       - Some sync time will still be required to sync from end of snapshot to current Head of blockchain


#### 6. **[Optional Mining on Official Ironfish Pool](#6-optional-mining-on-official-ironfish-pool)**  
  - Mining is not required or rewarded in Phase 3.
   - But there is 1 benefit:
  - You can mine in the Official Ironfish pool to get a little IRON for transaction and fees, as an alternative to `ironfish faucet` command **   
     - you only need to mine a few hours or a day to get plenty of IRON for whole Phase 3 if you use only small amounts when Minting.
       - Beware that continuous mining for many hours or days could get a VPS banned by your hoster.
          - 
      -  CAUTION: Solo mining or your own pool is not recommended in Phase 3. Why?
        - Low chance of earning blocks. 
        - Don't need much IRON for Minting assets and transaction fees
          - Need less than 0.1 IRON for all of phase 3. Don't need a full block reward.
        - Pool mining for a few hours is better and more reliable way to get IRON

       - How does Official Pool mining work?
           - Pool participants receive fractions of mined testnet IRON coins based on their proportion of pool hashpower.  

    - First run Ironfish node on your main machine and wait for full synchronization to the blockchain 
       - (run `ironfish status -f` in a separate terminal, wait for Blockchain line to show (SYNCED) at end

      - See **[Section 5](#5-Start your Node process, optionally download a snapshot, and wait for sync to complete)**  
      
     - Open a separate terminal window
  
     - Find your Phase 3 wallet address by running `ironfish wallet:address`
           - If it says no wallet, you can create a wallet with `ironfish wallet:create`, then repeat `ironfish wallet:address` command.
         - your public address is the long number string. That is where you will receive IRON from the pool or others
         -  start a miner process on Official Pool with one of these commands.  
            - Substitute your public address from `ironfish wallet:address` instead of <public address> below
           -     
             - on a 2-core machine or VPS, mine with 1 thread using:     (-t 1 parameter below means "mine with 1 thread")
               -   `ironfish miners:start -t 1 -p pool.ironfish.network -a <public-address>`  
           -
             - on a 4-core machine or VPS, you can mine with up to 3 threads:   (the -t 3 parameter below means "mine with 3 threads")
               -   `ironfish miners:start -t 3 -p pool.ironfish.network -a <account-public-address>`  

         - To see your mining earnings, you can check your balance every couple of hours with `ironfish wallet:balances`
          - OK to stop if you have 0.1 IRON.  It will last you the whole Phase 3 if you only Mint small amounts at a time.


    - See also the Discord #miningpool-general channel: https://discord.com/channels/771503434028941353/953051680017117235
 
#### 7. **Pool Mining FAQs**  
   - Q. How can I know if my pool miner is working?
   - A. Your miner window will show:
     - '"starting to mine with public address"  (which should match your wallet address above)  
       - `Starting to mine with graffiti: ProductGuy connecting to node`
       - `Connecting to pool...`  
       - `Successfully connected to pool`  
       - `Subscribing to pool to receive work`  
       - `Hashrate... | 3.81 MH/s (38147430
         - The Hashrate line will refresh until your machine wins a share of a block found by the pool.
            - this can take a few minutes or up to an hour

      - Whenever your machine wins a share, it will show:
         - `Found share: 0000000000000006783244 16784 3.78 MH/s`     

    - To see your mining earnings, you can check your balance every couple of hours with `ironfish wallet:balances`
    - The Official Pool pays out shares (fractional IRON) every 2 hours
    - You can see when the pool finds a block and when it pays out in [Mining Pool #alerts](https://discord.com/channels/771503434028941353/953051484008874014)

   - Q. If I stop my miner and restart it, will I lose anything?
   - A. No, only a gap in hashpower for as many minutes as it's stopped.
       - Your submitted transactions are safe and permanent on the blockchain. 
       - Your Testnet points for hosting a node are assigned automatically from telemetry.


#### 8. **Mining Performance FAQs**  
   - Q. How can I know how powerful my machine is?
   - A. The number in your miner command window like "4.2 MH/s" above is your `hashrate`, a measure of the computing power of your machine  
         - Machines with hashrates < 5 MH/s may take 30 minutes or more to find a share in the Official Pool.  
           - Over a few hours you will get enough IRON for transaction fees. 
         - Machines with hashrates > 10 MH/s will usually earn a few shares in an hour. 
           - 2-3 hours of mining should be enough IRON for all of Phase 3 to cover:
            - Fees for Minting, Burning, Sending, if you use a very small fraction of IRON for each week's transaction, such as 0.00001 IRON
 
   - Q. How can I get Testnet Points since mining does not earn points in Phase 3?
   - A. See all the other ways you can contribute and win [Testnet Points](https://testnet.ironfish.network/about)
       - You need to request points for Submitting Pull Requests or Bugs using the buttons on that page.
       - It may take a few days to receive points; the Developers are improving the code _and_ reviewing many submissions
          - Please be patient with them. Thanks!

#### 9. **Example pool mining machine performance**  
   - NOTE - even 2 core machines are OK for Phase 3 to get a little IRON for transactions & fees
   - Q. What are some example machines and their hashrates?
   - A.: 
      - 2-core late 2020 Athlon Silver 2-core, 2-thread laptop chip: 4 MH/s mining with 1 core
          - enough to earn 0.05 to 0.1 IRON per 12 hours in Official Pool in 5 Feb 2023
             - 0.05 IRON is enough for whole Testnet Phase 3 for submitting transactions like minting, burning, sending
               - simply Mint very small amounts like 0.0001 of your Custom Asset. Burn 0.0005, Send 0.0005.
      - 4-core 2012 MacBook Pro: 10 MH/s   - gets hot if mining on all 3 cores
      - 6-core 2018 MacBook Pro: 20 MH/s  - gets hot if mining on 4-5 cores

    - Strong machines are listed below. Such strength is not needed for Phase 3, but can run node and miners well to earn IRON for fees or fun

      - 8-core Ryzen 7 5700G: 70 MH/s at 4.1 GHz on V0.1.64 in Phase 3 - earning about 8 IRON per 12 hours in official pool on 4 Feb 2023
      - 16-core Ryzen 9 5950X: 130+ MH/s 


#### 10. **Updating Iron Fish**  
 - If you originally installed Iron Fish using the command `npm -g install ironfish', then
     -  Stop your node and all other iron fish processes.  
         - You may be able to do Ctrl-C in the windows.
         - On Ubuntu or other Linux, run this in a terminal window:
            - sudo killall node -9

         - npm install -g ironfish

       - Then start your node again (typical command is `ironfish start` in a terminal or PowerShell window)
       - you may want to run another window for status: `ironfish status -f`

 - Ensure you upgrade to Node.js 18.x for Phase 3, else node and miner won't work.
    - go to https://nodejs.org/en/download/, check the box to install other required software  
  
 - If you installed Iron Fish using some other instructions (NodesGuru, Abraham Chase, some video, etc), please see their update instructions.  

 - **If you [installed from source code](https://ironfish.network/docs/onboarding/installation-iron-fish#from-source),
     - Uncommon - developers only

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
