These known issues are things we know about and are addressing.

**Update: Testnet Phase 3 ends *EARLY* - now on Saturday 23feb23** 
  -  Reason: to botnet /sybill attack - bad actors unfairly getting points diluting real users share of mainnet tokens!

**Check the official FAQ: https://testnet.ironfish.network/faq**

** See also the Troubleshooting page: https://github.com/iron-fish/ironfish/wiki/Troubleshooting

**Have something new? https://github.com/iron-fish/ironfish/issues**

## Known Issues
 * #### I am not receiving Node-running points, or not receiving any $IRON from the faucet
   * Type the command: `ironfish status`
   * Check that you are running version 0.1.67 or greater. Older versions won't get points. 
    * 1.68 was released 21 Feb and is required starting 28 Feb to get node points
     * You must upgrade to current version within 1 week of release.  
     * See [#announcements](https://discord.com/channels/771503434028941353/816795744680935445) channel in Discord to find when latest version was released
     * See [Updating Iron Fish](https://github.com/iron-fish/ironfish/wiki/Getting-Started#10-updating-iron-fish)    
   * If no faucet, check that your blockchain is "(SYNCED)" in the output of `ironfish status`
 * #### I am receiving an "invalid email address" error when trying to use the faucet
   * The faucet has limits on how often you can request funds from it.
   * If you have requested more than 2 times in the last 3 days, you will need to wait.
 
 * #### I am not receiving points on the leaderboard for a successful mint/burn
   * Check that the asset name matches your graffiti on the testnet website. If you have quotes around your asset name, you should re-create it.
   * `ironfish wallet:balances`
 * #### I am not receiving points on the leaderboard for a successful send
   * Check that you are sending to the correct address.
   * https://testnet.ironfish.network/faq#how-to-send
 * #### My node is crashing with a "segmentation fault (core dumped)" error
   * This was fixed in v0.1.62