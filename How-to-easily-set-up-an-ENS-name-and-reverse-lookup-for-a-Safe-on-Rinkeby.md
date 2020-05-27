1. Go to https://app.ens.domains/.
2. Use your Metamask set to the Rinkeby network.
3. Search for an available ENS name (e.g. `mysafe.eth`)

  <img src="https://user-images.githubusercontent.com/1380529/83022236-809c8280-a02b-11ea-9ca3-5b9256a7bd9c.png" height="200" />

4. Register the name. 
5. Go to the management page. You should see something like this: 

    <img src="https://user-images.githubusercontent.com/1380529/83022827-63b47f00-a02c-11ea-9e41-bb85e28fd29d.png" height="200" />

5. ENS sets the resolver record automatically to your Metamask account. Change this to your Safe address (e.g. `0x9D2407C6b6c1C307AB54Adb01627Ba0845e3Cddf`)

    <img src="https://user-images.githubusercontent.com/1380529/83023008-a413fd00-a02c-11ea-8411-28802727019a.png" height="100" />

6. Now there is an ENS name pointing to your Safe.
7. Reverse records can only be set by the controller of an ENS name. Therefore change the controller to your Safe address:

    <img src="https://user-images.githubusercontent.com/1380529/83023103-c3ab2580-a02c-11ea-95fc-79ee82e71666.png" height="100" />

8. Now open your Safe with the web interface (e.g. https://rinkeby.gnosis-safe.io/app/#/safes/0x9D2407C6b6c1C307AB54Adb01627Ba0845e3Cddf/)
9. Click `Send -> Contract interaction`
10. Enter `0x6f628b68b30dc3c17f345c9dbbb1e483c2b7ae5c` as contract address. That's the address of the ENS ReverseRegistrar on Rinkeby.
11. The ABI should now be pulled automatically from Etherscan.
12. Select the method `setName` from the drop down.
13. Enter your ENS name (e.g. `mysafe.eth`) as `name`.

    <img src="https://user-images.githubusercontent.com/1380529/83023489-4633e500-a02d-11ea-99c3-d29526ff49ab.png" height="400" />

12. Review and submit the transaction.
13. Confirm the tx potentially with more owners and make sure it's executed.
14. Done :-)
15. You can double check if all is good via https://rinkeby.etherscan.io/enslookup

    <img src="https://user-images.githubusercontent.com/1380529/83023742-9e6ae700-a02d-11ea-8d0a-edd349c06303.png" height="500" />