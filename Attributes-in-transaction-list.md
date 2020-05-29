What data do we need to display in the tx list?
See https://zpl.io/aNQGYve for the design.

## History 
- Transfer
  - Incoming/Outgoing
  - Other address
  - Value
  - Currency (ETH/Tokenname)
  - Date
  - Status (Success, Cancelled and Failed)
- Change Setting
  - Change type (Add owner, remove owner and replace owner)
  - Date
  - Status (Success, Cancelled and Failed)
- Change Mastercopy 
  - Version
  - New address
  - Date
  - Status (Success, Cancelled and Failed)
- Custom Transaction 
  - Other address
  - Value 
  - Currency (ETH/Tokenname) 
  - Date
  - Size (in bytes)
  - Status (Success, Cancelled and Failed)

![image](https://user-images.githubusercontent.com/246473/83238718-21f41780-a197-11ea-8674-ed8e94a03fb4.png)


## Queued (Same as History but additionally):
- Transfer / Change Setting / Change mastercopy / Custom Transaction
  - Nonce
  - X confirmations of Y
  - Status (awaiting confirmations, awaiting execution, Pending)

![image](https://user-images.githubusercontent.com/246473/83238760-33d5ba80-a197-11ea-9a99-49b854da6de9.png)