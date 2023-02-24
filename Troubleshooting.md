**This is a list of frequent problems that users encounter. It will be expanded over time:**

### 1. I never received testnet points/I am not receiving testnet points for actions I have completed.
**Solution:**
In most cases, this is because you need to link your Iron Fish account to the wallet/node that you are running. 

Other causes of missing node-running points include:
 -  Your node's Iron Fish version is too old (more than a week behind latest). 
    - **Mandatory upgrade to 1.67 or 1.68 (current) to get node points**  
    - See 11. below to check and fix
 -  Your node's Telemetry setting = false and Telemetry is STOPPED
    - See 9. below for how to check and fix
 - You aren't using your Grafitti as the name of Assets you mint, burn, and send. 
    - This is required.  
      - Enter your registered Grafitti as both "name" and "metatadata" when you Mint an asset. It's case-sensitive
      - Use the same Grafitti for every week's tasks
      - Select your grafitti-named asset when you Burn and Send
         - you can see your custom asset balance(s) and your IRON balance with `ironfish wallet:balances`   
           - `ironfish balance` is different: it only shows IRON balance

To check to see if your node and wallet are linked: 

 - At the command line, enter `ironfish status` to check the status of your node. In the information returned, you should see information including the version of Iron Fish you have installed, an indication of whether the node is started or stopped, and crucially, the **Node Name** , which should be your **graffiti**

*If you do not see your graffiti listed next to **Node Name**, this means that you have not linked the node and wallet to the Iron Fish account. We recommend running through the following steps:*  
1. Visit https://testnet.ironfish.network/login, enter your email address and click **Login**.
2. Open your email and click the Iron Fish **login link** sent to you.
3. The page that opens will show the *Iron Fish Leaderboard*.  Hover the mouse over your **graffiti/name** that appears in the upper-right hand corner of the screen and click on it to be taken to your Testnet user page. The URL will read something like: *testnet.ironfish.network/users/12345*.
 
![3-UserProfilePage](https://user-images.githubusercontent.com/118491407/215025628-e45fe2e1-cf3d-4690-8f4c-cba8825e5155.png)

4. Copy **the URL** of your testnet account page.
5. Back at the command line, Type in `ironfish testnet`, and at the prompt, paste **the URL** of your Iron Fish user account page.
6. Type **Y** to register your username
7. At the command line, enter `ironfish status`. You should now see your **graffiti** listed next to Node name (not used) and Block Grafitti (critically important). Your actions such as minting, burning etc. will now earn points that will transfer to your Testnet account.
The `ironfish testnet` command will also enable your node's Telemetry to report its running hours to earn points. 

8. Is your node's Telemetry disabled? (shows "Telemetry STOPPED" at the bottom when you run `ironfish status`. 
9. You can fix it by running `ironfish config:set enableTelemetry true`

10. Is your node's Iron Fish Version out of date by more than a week?
11. Check the Version shown at the top of the output of `ironfish status`
12. Compare it to the most recent released version listed in the [Announcements Discord Channel](https://discord.com/channels/771503434028941353/816795744680935445)
13. If your node version is lower than the newest release version, and more than a week old, you won't get node-running points.  
14. You should update now to start receiving points again.
15. To update, see https://github.com/iron-fish/ironfish/wiki/Getting-Started#10-updating-iron-fish