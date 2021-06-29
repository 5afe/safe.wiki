Note: This process will not work with all networks and all Safes. A list of networks that are compatible to Mainnet are listed below.

## Process

1. Identify the creation parameters for a Safe transaction
     1. Lookup creation tx ![image](https://user-images.githubusercontent.com/2896048/123793775-64c87780-d8e2-11eb-92fd-77a5a66465af.png)
     1. Lookup factory address ![image](https://user-images.githubusercontent.com/2896048/123794108-c5f04b00-d8e2-11eb-86db-01576f7b49e1.png)
     1. Lookup factory call parameter ![image](https://user-images.githubusercontent.com/2896048/123793983-a35e3200-d8e2-11eb-83df-7e5583b1750d.png)
1. Open factory on other network 
     - ![image](https://user-images.githubusercontent.com/2896048/123794381-0fd93100-d8e3-11eb-9771-3f847a01e219.png)
1. Call factory method with original parameters
     - ![image](https://user-images.githubusercontent.com/2896048/123794892-a9084780-d8e3-11eb-92df-5e418b7468c0.png)
     - Note: Make sure that you are connected with your wallet

## Compatible Networks 
Note: the listed version is the version of the FACTORY contract.

- Polygon: [1.1.1](https://github.com/gnosis/safe-deployments/blob/main/src/assets/v1.1.1/proxy_factory.json), [1.3.0](https://github.com/gnosis/safe-deployments/blob/main/src/assets/v1.3.0/proxy_factory.json)
- xDai: [1.3.0](https://github.com/gnosis/safe-deployments/blob/main/src/assets/v1.3.0/proxy_factory.json)
- Rinkeby: [1.1.1](https://github.com/gnosis/safe-deployments/blob/main/src/assets/v1.1.1/proxy_factory.json), [1.3.0](https://github.com/gnosis/safe-deployments/blob/main/src/assets/v1.3.0/proxy_factory.json)
- ... (TODO: add more)