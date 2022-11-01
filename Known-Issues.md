These known issues are things we know about and are addressing.

**Have something new? https://github.com/iron-fish/ironfish/issues**

## Known Issues
 * Running `npm install -g ironfish` fails with `command failed`
   * Status: We're fixing this right now. You can install v49 to try and help
   * https://github.com/iron-fish/ironfish/issues/2473
 * When I send a transaction my balance increases
   * Status: We’re looking into this issue and have no further information as of now.
   * Issue: https://github.com/iron-fish/ironfish/issues/2322
 * Syncing is very slow or does not start
   * Status: We’re looking into this issue and have no further information as of now.
   * Issue: https://github.com/iron-fish/ironfish/issues/2236
 * Depositing is very slow
   * Status: Largely fixed with Wallet 2.0. The team is looking at speeding up fee estimation, reducing confirmation time for final optimizations.
   * Issue: https://github.com/iron-fish/ironfish/issues/2336
 * When mining, my miner drops to 0 hash rate and needs to be restarted
   * Status: Not actively investigating
   * Issue: https://github.com/iron-fish/ironfish/issues/1618
 * The accounts head falls behind the blockchain and gets stuck
   * Status:
   * Issue: https://github.com/iron-fish/ironfish/issues/2306
 * After using `chain:download` it says database files are missing
   * Status: Fixed and waiting to be released in version 50
   * Issue: https://github.com/iron-fish/ironfish/issues/1690
 * `ironfish accounts:rescan --reset` is VERY slow
   * Status: Not actively working on this
   * Issue: https://github.com/iron-fish/ironfish/issues/2059