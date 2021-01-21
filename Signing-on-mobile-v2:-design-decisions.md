**Links**  
[Mobile signing v2 #380](https://app.zenhub.com/workspaces/safe-multisig---mobile-5c1b98250e13551e8aae81eb/issues/gnosis/safe/380) 🐱  
[Settings UI changes after user tests #388](https://app.zenhub.com/workspaces/safe-multisig---mobile-5c1b98250e13551e8aae81eb/issues/gnosis/safe/388) 🐱   
[2021-01-07 Kick off: Mobile signing v2](https://docs.google.com/document/d/1vjDlJpTGJld0mQRUwjkmY2_SS7yMPRqtADaCEeXM9QY/edit) 📆   

**Platform:** iOS, Android.   

**App version:** tbd.   

**Which problem do we solve?**   
See [Gnosis Safe - 5 Inconvenient multisig signature collection on-the-go](https://docs.google.com/document/d/13EN-1B73sp3Gt3DfQTZ9zsCraX4clT6lFjL2kWcYRIQ/edit?usp=sharing) 📆   

**What are the metrics and KPIs we will be measuring for this feature?**   
See tracking in [Mobile signing v2 #380](https://app.zenhub.com/workspaces/safe-multisig---mobile-5c1b98250e13551e8aae81eb/issues/gnosis/safe/380) 🐱.   

**Is there user research or quantitative data informing decisions made here?**   
[#27 Signing On Mobile Insights](https://docs.google.com/presentation/d/1exhyCWYZXq4aXUVrhijNkoz9yfNuTqEU6kb-_iSuLjU/edit?usp=sharing) 💡   
[#28 Live Signing script & notes](https://docs.google.com/document/d/1A4hJzshmHoK-Wu3njUb3IUAqMvzNZlxYSjvTINjCi68/edit) 📋   
[#28 Live Signing insights](https://docs.google.com/presentation/d/1o27W8Ir89JtHpbYyiEvVAfjH-1bz8Wy8IxBf2YqoH3w/edit?usp=sharing) 💡   

## Screens

1. Import owner key   
2. Discoverability   
3. Sign transaction – the last confirmation before execution   
4. Sign transaction – not the last confirmation before execution   
5. Remove owner   

### 1. Import owner key   

![Import](https://i.imgur.com/15mogG7.png)   

### 2. Discoverability    

![Discoverability](https://i.imgur.com/58EfzSp.png)   

### 3. Sign transaction – the last confirmation before execution   

![Sign](https://i.imgur.com/TvcA0b0.png)   

### 4. Sign transaction – not the last confirmation before execution   

![Sign](https://i.imgur.com/fkffOH6.png)   

### 5. Remove owner   
 
![Remove owner](https://i.imgur.com/uRysbGv.png)   

## Main design decisions   

### 1. Add onboarding screen before importing owner   

![Onboarding](https://i.imgur.com/6CHh7kZ.png)   

Reasoning:    
* This was recommended after [user tests](https://docs.google.com/presentation/d/1exhyCWYZXq4aXUVrhijNkoz9yfNuTqEU6kb-_iSuLjU/edit?usp=sharing). A user expected their Metamask balances to be added to Safe assets.
* Users wondered if we store a private key or a seed phrase and how secure is that.   
* We only support hardware wallets and Metamask, it should be explicitly stated somewhere.   

The alternative was to show onboarding slides with the same information:   

![Onboarding slides](https://i.imgur.com/JOgLTGg.png)   

Single screen was selected because:   
* This is an overused pattern and people click through these screens without reading. With a single screen it’s more likely that people will read.   

### 2. Show onboarding screen once or every time?   
Show it every time the user imports an owner. Reasoning:   
* Faster shipping: not implementing additional logic.   

### 3. Hide derived keys under 'Show more derived keys' button   

![Show more](https://i.imgur.com/MQgs4WN.png)   

In v2 to view derived keys you have to tap ‘Show more derived keys’. The first version displayed derived keys upfront. Reasoning:   
* It’s an advanced feature. Less advanced users were confused about derived keys during user tests.    
* Most users will import a default owner key.   

### 4. Allow import private key   

In the first version you could only import a seed phrase. We don’t store seed phrase in the app, we only store private key. In v2 you can enter either a seed phrase or a private key.   

![Enter key or seed](https://i.imgur.com/aFRDu6w.png)   

Reasoning:    
* Seed phrase import was chosen for faster shipping in v1, we agreed to add more options later.   
* It is more convenient to export private key from MetaMask than a seed phrase.   
* Security: it may be more secure to import just a private key without seed phrase because seed phrase will provide access to all derived keys.   

### 5. Allow users to select what they want to import – seed or private key? Single field or separate fields?   

Initially there was a version where the user chooses what they want to import and they are taken to the respective flow.   






