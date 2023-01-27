**This is a list of frequent problems that users encounter. It will be expanded over time:**

### 1. I never received testnet points/I am not receiving testnet points for actions I have completed.
**Solution:**
In most cases, this is because you need to link your Iron Fish account to the wallet/node that you are running. To check to see if your wallet is linked: 

 - At the command line, enter `ironfish status` to check the status of your node. In the information returned, you should see information including the version of Iron Fish you have installed, an indication of whether the node is started or stopped, and crucially, the **Node Name** , which should be your **graffiti**

*If you do not see your graffiti listed next to **Node Name**, this means that you have not linked the wallet to the Iron Fish account. To fix this, take the following steps:*  
1. Visit https://testnet.ironfish.network/login, enter your email address and click **Login**.
2. Open your email and click the Iron Fish **login link** sent to you.
3. The page that opens will show the *Iron Fish Leaderboard*.  Hover the mouse over your **graffiti/name** that appears in the upper-right hand corner of the screen and click on it to be taken to your Testnet user page. The URL will read something like: *testnet.ironfish.network/users/12345*.
 
![3-UserProfilePage](https://user-images.githubusercontent.com/118491407/215025628-e45fe2e1-cf3d-4690-8f4c-cba8825e5155.png)

4. Copy **the URL** of your testnet account page.
5. Back at the command line, Type in `ironfish testnet`, and at the prompt, paste **the URL** of your Iron Fish user account page.
6. Type **Y** to register your username
7. At the command line, enter `ironfish status`. You should now see your **graffiti** listed next to Node name. Your actions such as minting, burning etc. will now earn points that will transfer to your Testnet account.****