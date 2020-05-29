The transaction service returns a list of transactions with certain attributes. How do we determine what kind of tx a certain transaction is? Here is a list of types we need to distinguish between

# History
## Transfers
|Type| From   ->| To | in/out | Currency |
|:-|:---------|:---|:----|:---------|
|1| Safe | Safe | in/out |ETH |
|2| EOA | Safe | in |ETH |
|3| Safe | EOA | out |ETH |
|||||
|4| Safe | Safe | in/out |ERC20 |
|5| EOA | Safe | in |ERC20 |
|6| Safe | EOA | out |ERC20 |
|||||
|7| Safe | Safe | in/out |ERC712 |
|8| EOA | Safe | in |ERC712 |
|9| Safe | EOA | out |ERC712 |


## Settings Change
### Add owner / Remove Owner / Replace Owner
tbc
### Change Mastercopy
tbc
## Custom transactions
tbc

# Queeud
## Transfers
|Type| From   ->| To | in/out | Currency |
|:-|:---------|:---|:----|:---------|
|1| Safe | Safe | in/out |ETH |
|2| EOA | Safe | in |ETH |
|3| Safe | EOA | out |ETH |
|||||
|4| Safe | Safe | in/out |ERC20 |
|5| EOA | Safe | in |ERC20 |
|6| Safe | EOA | out |ERC20 |
|||||
|7| Safe | Safe | in/out |ERC712 |
|8| EOA | Safe | in |ERC712 |
|9| Safe | EOA | out |ERC712 |
