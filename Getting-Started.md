1. Sign up for Iron Fish Testnet https://testnet.ironfish.network/signup
   1. Q. What should I put for Graffiti?
   2. A. It doesn't matter. The graffiti is how we credit you for mined blocks. 
         The only limit is length <= 32 chars. The registration page checks that your graffiti is unique.
   1. Q. How can I verify my registration?
   2. A. Verify your registration by logging into the [Leaderboard](https://testnet.ironfish.network/leaderboard)


1. Install Iron Fish https://ironfish.network/docs/onboarding/installation-iron-fish
3. Setup your node to mine for the Testnet by running `ironfish testnet`
   1. The `User ID` it is asking you for is your URL to your testnet user, like `https://testnet.ironfish.network/users/1080`
   2. Q. How can I find my User ID?
   2. A. Find your userID by searching for your blockGraffiti in the [Leaderboard](https://testnet.ironfish.network/leaderboard) and clicking into your line
   3. Setting your graffiti in the node is **very important**. Without it, blocks you mine **will not be credited to you**, and cannot be retroactively added.
   4. Q. How can I check that my graffiti was set correctly in my node?
   4. A. Check it by running `ironfish config:show`
  
1. If you installed from source, you will run commands by typing `yarn start:once <command>` instead of `ironfish <command>`
 
   2.    From a terminal window, `cd` to the `ironfish-cli` directory
   2.    Example:  `yarn start:once config:show`



You can ask questions in our discord at https://discord.com/channels/771503434028941353/828767731305676810