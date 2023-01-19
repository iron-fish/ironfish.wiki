## I sent my transactions, but I am not getting any points!

A few things could be going wrong:
1. **Asset name does not equal graffiti.** Check the asset you minted has the asset name equal to your graffiti. If it is not, remake your asset with the name of graffiti and send your transactions again.

2. **Burn/Send with your custom asset**. Check that your burn/send was for your custom asset, not IRON. Burning or sending IRON will not grant you testnet points. Resend transactions with your custom asset.

3. **Your node is not in sync with the network**. You can check this by running `ironfish status` command. You should see a row
`Blockchain 00000000003eaf7bf17d3a77bff7aea944ac0d487f31dd831dab66a95e166e5b (3629), Since HEAD: 1m 51s (SYNCED)`
Make sure that your chain height (in the example above it is 3629) is close to the same height seen at [the block explorer homepage.](https://explorer.ironfish.network/) If it is not, wait for your node to sync.

4. Please wait! It can take up to 15 minutes for your leaderboard points to accurately reflect the blockchain.