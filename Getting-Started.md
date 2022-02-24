1. Sign up for Iron Fish Testnet https://testnet.ironfish.network/signup
   - Q. What should I put for Graffiti?
   - A. It doesn't matter. The graffiti is how we credit you for mined blocks. 
      - Maximum graffiti length is 32 chars. 
      - The registration page checks that your graffiti is unique.
   - Q. How can I verify my registration and graffiti?
   - A. Log into the [Leaderboard](https://testnet.ironfish.network/leaderboard). Search for your graffiti, click into your line.
      - Tip: you can bookmark your Leaderboard page (ending in your user ID number)  


1. Install Iron Fish https://ironfish.network/docs/onboarding/installation-iron-fish
3. Setup your node to mine for the Testnet by running `ironfish testnet`
   - The `User ID` it is asking you for is your URL to your testnet user, like `https://testnet.ironfish.network/users/1080`
   - Q. How can I find my User ID?
   - A. Find your user ID by searching for your blockGraffiti in the [Leaderboard](https://testnet.ironfish.network/leaderboard) and clicking into your line
   - Setting your graffiti in the node is **very important**. Without it, blocks you mine **will not be credited to you**, and **cannot be retroactively added**. Your blocks are permanently stored into the blockchain with your graffiti.
   - Q. How can I check that my graffiti was set correctly in my node?
   - A. View it by running `ironfish config:show` from a terminal window 

  
1. If you [installed from source code](https://ironfish.network/docs/onboarding/installation-iron-fish#from-source), you will run Ironfish commands by typing `yarn start:once <command>` instead of `ironfish <command>`
 
   - From a terminal window, `cd` to the `ironfish-cli` directory
     - On Windows, this is usually at `C:\Users\<username>\Source\ironfish-cli`
     - On Linux, it's usually at `~\Source\ironfish-cli`
   - Example command:  `yarn start:once config:show`  

1. [Standard CLI commands reference](https://ironfish.network/docs/onboarding/iron-fish-cli) (`ironfish <command>` format)  

1. [Node and Miner Commands](https://github.com/iron-fish/ironfish/tree/master/ironfish-cli#starting-the-cli) (`yarn start` format) if you [installed from source](https://ironfish.network/docs/onboarding/installation-iron-fish#from-source)  


You can ask questions in our discord at https://discord.com/channels/771503434028941353/828767731305676810  
