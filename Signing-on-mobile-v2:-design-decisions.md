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

**1. Import owner key**   
**2. Discoverability**   
**3. Sign transaction – the last confirmation before execution**   
**4. Sign transaction – not the last confirmation before execution**   
**5. Remove owner**   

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

![](https://i.imgur.com/DEtIese.png)   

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

![Enter options](https://i.imgur.com/aAQZYxV.png)   

When importing a private key they were supposed to paste their private key from clipboard. When importing seed phrase they were supposed to type their seed phrase manually.   

![Paste](https://i.imgur.com/MdQVsQI.png)   

We decided for a combined input field where you can both paste by long tap and type manually.   

![Paste](https://i.imgur.com/3LhVmib.png)   

Reasoning:   
* It’s possible to implement.   
* No need for additional step (choosing what you want to import).   

### 6. Info about where execution needs to happen   

It wasn’t clear for the users that execution is not possible in the mobile app. After user tests it was recommended to add info about where execution needs to happen.    

Final decision: add an alert icon and text to confirmation timeline.   

![Execution](https://i.imgur.com/D62lrkA.png)   

The alternative was to add screens with a horizontal timeline (like in confirmation popups in the web interface). The timeline shows where the user is in the process of submitting a transaction:   

![Web timeline](https://i.imgur.com/AQKnFPB.png)   

Decision: don’t add these screens for faster shipping.   

### 7. Discoverability   

In v1 the entry point for importing an owner was in the app settings. It’s not the most prominent place. Not that many users imported an owner ([source](https://app.slack.com/client/T58NW6E06/CQB729LLF/thread/CQB729LLF-1609952598.391600) 📣). After user tests it was recommended to add more entry points for better discoverability.    
The options were:   

1. Offer to import an owner on Success screen after loading Safe. Only applies to users who load Safe.    
2. Banner on Assets. Only applies to users who have Safes loaded.   
3. Ask before loading the first Safe what they want to do, do they want to load a Safe only or an owner key too. Only applies to new users who don't have Safes loaded.    
4. Onboarding with info about features before we offer to load the first Safe. Only applies to new users who don't have Safes loaded.   

![Discoverability](https://i.imgur.com/GzTXhda.png)   

Decision: options 1 – offer to import an owner after loading Safe and 2 – banner.   

![](https://i.ibb.co/pzvZBrF/discoverability-final.png)   

Reasoning:   
* These options cover both new users and users who have Safes loaded.   
* Straightforward and rather prominent.    
* People have to dismiss the banner so they will most likely read it.    
* Banner on assets tab was used in the legacy app to offer contract upgrade.    
* There were 6 votes for option 1 and 4 votes for option 2.   

### 8. When to offer to import an owner? Show only once or every time the user adds Safe?   

Importing an owner is offered if no owner key has ever been added. Only offer once, don't show anything for subsequent Safes.   

If the user already imported an owner key and is adding a new Safe, don’t offer to import an owner key.   

If the user had a key imported in the past but removed it, don’t offer to import an owner key.   

### 9. Allow to dismiss banner? How many times to show banner after it’s dismissed?   

There is a ‘Close’ button. The banner is shown to users who already have a Safe **and** never imported an owner key **and** never dismissed the banner. Only show once.    
After an app update we can only detect whether an owner is imported at the moment. We don’t detect whether a key was imported and removed in the past. So if there is no owner imported at the moment of update the user will see the banner even when they have removed an owner in the past.   

### 10. Safe version   

Rename ‘contract version’ to ‘Safe version’ in Safe settings.   

![](https://i.ibb.co/M98XKws/safe-version.png)   

Reasoning:   
* One user didn’t know what a contract version is.   
* In the web interface it’s called ‘Safe version’.   

### 11. Explain what is fallback handler   

Add link to help article in advanced app settings.   

![](https://i.ibb.co/xm8C5nt/fallback-help.png)   

Reasoning:   
* One user didn’t know what fallback handler is.   

### 12. Make section headers more prominent   

Don’t use ‘Overline 2’ type style on Android and ‘Caption 2’ on iOS, use larger styles instead.   

![](https://i.ibb.co/cLhn5jm/section-headers.png)   

Reasoning:   
* One user failed to connect ‘reverse record not set’ text with its section header ‘ENS name’.   

## User tests – insights, changes after user tests   

tbd    

## Changes after release, metrics   
tbd   