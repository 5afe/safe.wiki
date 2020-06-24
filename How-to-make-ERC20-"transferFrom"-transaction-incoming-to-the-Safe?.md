# Preparation
I assume you have a metamask account and you selected Rinkeby network.

# Getting ETH to your Metamask.
1. Post a tweet in Twitter mentioning your Metamask address. [Use this link](https://twitter.com/intent/tweet?text=Requesting%20faucet%20funds%20into%200x0000000000000000000000000000000000000000%20on%20the%20%23Rinkeby%20%23Ethereum%20test%20network.)
2. Copy the tweet URL and paste it to the https://faucet.rinkeby.io/ form and select the highest amount of Ether.

# Getting ERC20 token
As of June 23, 2020, I haven't found a publicly available faucets for ERC20 tokens. But it is easy to create your ERC20 token.

1. Go to the https://vittominacori.github.io/erc20-generator/ 
2. Fill out the form:

**Token Details**
  - **Token name**: enter preferred token name
  - **Token symbol**: make it uppercase, 3-5 characters.
  - **Token decimals**: 18 decimals are standard, you can use less (even 0!), this is the number of decimal digits after the "point". For USD, for example, this is 2, as there are only 100 cents. For ETH, 1 ETH has 10^18 "cents" (cents are called Wei for the ETH cryptocurrency). Choose whatever you prefer.
  - **Total supply**: How many tokens there are, in total. Be generous.
  - **Initial supply**: How many tokens your Metamask account will receive. You can be humble, but hey, it is a test net.

**Advanced**
  - **Network**: select "Rinkeby Test Network"
  - **Enable transfer**: keep enabled (checked)
  - **Disable minting**: keep not checked

3. Click "Create Token" and approve the transaction using your Metamask account.
4. Wait when the page will give you the token contract address. Copy that address.

# Creating Safe
(23.06.2020): it works on the dev Safe, in the future it will work in other environments, too.

Navigate to the https://safe-team.dev.gnosisdev.com/app/#/, connect your Metamask account and create a new Safe.
The UI should be easy to follow, you can adjust the Safe settings, but I assume you will create a Safe with your
Metamask account as an owner.

To create a Safe, you'll need to transfer some ETH to the Safe address. Make sure to transfer more than the UI requests,
because the Safe will need to spend ETH in order to execute transactions. 1 or 2 test ETH will be enough for testing.

Again, you can be generous.

# Approving spending of the ERC20 token by other addresses.
We are going to approve spending your example token from the balance of the Metamask account by the Safe you created.

1. Open Etherscan: https://rinkeby.etherscan.io/
2. Enter your ERC20 token contract address in the search field and click "Search"
3. Click on the "Contract" tab that is next to the "Internal Txns" and "Transactions tabs.
4. Click on the "Write Contract" button that is next to the "Code" and "Read Contract" buttons.
5. You'll see the red dot and "Write Contract Connect to Web3" link. Click that link.
6. Click "OK" in the pop-up.
7. Now, we need to approve the spending of the Metamask account's tokens by the Safe. Locate the "1. approve" box on the screen.
8. **spender(address)**: enter your Safe address - it  will spend the tokens from your Metamask account.
9. **amount(uint256)**: enter the amount you would like to approve for spending, in the "cents" denomination. For example, if you had entered "18 decimals" during contract creation, and you want to approve spending 137 tokens, then you need to enter 137 and 18 zeroes: 137000000000000000000
10. Click "Write", approve and execute transaction in Metamask.

Now, we can execute "transferFrom" from the Safe!

# Getting tokens to the Safe by the Safe itself!
1. Open your created Safe at https://safe-team.dev.gnosisdev.com/app/#/
2. Click "Send", select "Contract interaction"
3. **Contract Address**: Enter your ERC20 token contract address 
4. **ABI**: should appear automatically after you enter the contract address and click in the ABI field. If not, you can get the ABI by copying it from the etherscan page of the token contract in the "Contract" -> "Code" and scroll down to copy from the "Contract ABI" box.
5. From the unnamed dropdown, search or select the "transferFrom" item.
6. **from (address)**: enter your Metamask account that approved spending of the tokens.
7. **to (address)**: enter your Safe address.
8. **value (uint256)**: enter the token amount, in "cents". If you approved 137 tokens and want to get 7 tokens, and you have the contract with 18 decimals, you'll need to enter 7000000000000000000, i.e. 7 and 18 zeroes after it. (it's like 7.000000000000000000 but without the dot).
9. Click "Review", and execute the transaction.

When the transaction is executed, after some period when it will get indexed, it will appear in the transactions list. 

