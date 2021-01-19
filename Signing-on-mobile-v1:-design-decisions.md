**Links**  
[Signing on mobile v1 #348](https://github.com/gnosis/safe/issues/348) 🐱  
[Kickoff meeting](https://docs.google.com/document/d/1Q5Y3iicOnu9xwK05w5754JRhHxpHQxMyEI9RKj3ZWVQ/edit#) 📆  
[Hypothetical press release](https://docs.google.com/document/d/1rzn4-GITyiai5bDt68PE2ya3RrJZmc9-_YZTDxKqXsM/edit#) 📆  
[Specs doc](https://docs.google.com/document/d/1pc-2aZyFCGRmwzwqexXd3I_YDmVTBcmGVai4HJQrGkE/edit) 📆  
[Gnosis Safe - 5 Inconvenient multisig signature collection on-the-go](https://docs.google.com/document/d/13EN-1B73sp3Gt3DfQTZ9zsCraX4clT6lFjL2kWcYRIQ/edit?usp=sharing) 📆  
[Miro Dima, Dirk, Mouaz Signing on mobile](https://miro.com/app/board/o9J_koMAUTY=/) 📌  
[iOS Invision](https://invis.io/4EYSS957HQX) 💖  
[Android Invision](https://invis.io/A3YSSA5TQ9E) 💖  

**User tests**  
[#27 Signing on mobile test script](https://docs.google.com/document/d/1pCcQBd2ukup6A2vyxK5Y35nhDRK-jhoj4Ya9LOEyPxI/edit) 📋  
[#27 Prototype A](https://invis.io/4XYNSVSKBWT) 💖  
[#27 Prototype B](https://invis.io/Z8YNUD8FX9C) 💖  
[Dovetail project](https://dovetailapp.com/projects/20fc9eec-f53c-4c0e-9b82-ac927391424d/data/b/6218ed58-f288-49ad-a97d-4999ef8f3623) 💡  

**Past ideas**  
[Authorize mobile device for Safe #310](https://app.zenhub.com/workspaces/safe-multisig---mobile-5c1b98250e13551e8aae81eb/issues/gnosis/safe/310) 🐱  
[Dapp interaction via WalletConnect #294](https://app.zenhub.com/workspaces/safe-multisig---mobile-5c1b98250e13551e8aae81eb/issues/gnosis/safe/294) 🐱  
[Safe Multisig mobile post phase 1](https://docs.google.com/document/d/1RFxz6deIL16c85zlbi4_Wr2giRP4NuqQvBUoZCfOntI/edit?usp=sharing) 📆  
[Authorized device & initiate tx via WalletConnect](https://docs.google.com/document/d/1El-9ODgO1rk0SPXpXPVPExOvXbUEWNkJoHJmkMs8CtY/edit) 📆  
[Miro Tobi’s wireframes WalletConnect](https://miro.com/app/board/o9J_kqwCrFY=/) 📌  

**Platform:** iOS, Android  

**App version:** iOS 2.5.0, Android 2.5.0.    

**Which problem do we solve?**  
Inconvenient multisig signature collection on-the-go (see [Gnosis Safe - 5 Inconvenient multisig signature collection on-the-go](https://docs.google.com/document/d/13EN-1B73sp3Gt3DfQTZ9zsCraX4clT6lFjL2kWcYRIQ/edit?usp=sharing) 📆 and [Signing on mobile v1 #348](https://github.com/gnosis/safe/issues/348) 🐱). 

**What are the metrics and KPIs we will be measuring for this feature?**  
Funnel: how many users achieve successful owner import (owner_enter_seed -> owner_select_account -> success).

**Is there user research or quantitative data informing decisions made here?**  
[Data from discovery interviews Q1 2020](https://dovetailapp.com/projects/afb325b8-a689-4739-8f00-f42acf9aae58/data/b/f7373368-d254-4396-8db1-44bcf3ff9d9c) 💡  
[Insights from discovery interviews Q1 2020](https://docs.google.com/presentation/d/13eQT0Z-ixOLt3-QWokzV57V8n-9tJOMrPjrHV-7HHCs/edit?usp=sharing) 💡  
[Insights from #18 Safe Keys mobile prototype](https://docs.google.com/presentation/d/1gZtmzXEZF_ksDBGwlqxLbiu5Lf9X70N0mHGp7k09-b8/edit?usp=sharing) 💡  
[Insights from #19 Android Basics mobile prototype](https://docs.google.com/presentation/d/140A7hMKva0EIFE0JSoQXCMejtD38c0GFVJqqN7zgO3E/edit?usp=sharing) 💡  
[Roadmap Q3/Q4 2020](https://docs.google.com/presentation/d/1Ys9bYlaoEl_KyBQri3IjeI_x438mNsExMWgh32sy_T0/edit?usp=sharing) 📆  
[Insights from #23 Read-Only mobile prototype](https://docs.google.com/presentation/d/1xbTo3h_MQiv2lzfP8Xh3VRiWzfLBTmPYSVljZZofEHA/edit?usp=sharing) 💡  
[Insights from #27 Signing on mobile iOS](https://docs.google.com/presentation/d/1exhyCWYZXq4aXUVrhijNkoz9yfNuTqEU6kb-_iSuLjU/edit?usp=sharing) 💡  
 
## User flows  

1. Import owner key  
2. Sign transaction  
3. Remove owner  
4. Import owner when no Safe is loaded  

### 1. Import owner key  

![](https://i.imgur.com/xKJSHrl.png)  

### 2. Sign transaction  

![](https://i.imgur.com/dtJq5Rt.png)  

### 3. Remove owner  

![](https://i.imgur.com/cUJt7wD.png)  

### 4. Import owner when no Safe is loaded  

![](https://i.imgur.com/QtjaauN.png)  

## Main design decisions  

### 1. Do we allow transaction confirmation only or confirmation & execution? Rejections?  
Leave out transaction execution and rejections in the first version for simplicity. Execution should happen in the web interface. There are no proper rejections on mobile yet. We’ll introduce execution and rejections on mobile later.  

### 2. One app-specific owner key vs multiple keys  
Start with one app-specific owner key for simplicity.  

* We don’t have data about how users want to use their owner keys on mobile.  

* 90% of Safe owners have access to 1 Safe only ([source](https://gnosisinc.slack.com/archives/C63LQTGNB/p1598361353176200)). Which means that 90% of the Safes don't share owner keys with other Safes.  

* Multiple owner accounts for the same Safe on one phone could result in loss of funds if someone takes hold of the phone. 
 
* Counter-argument – reusing the same account for multiple Safes is bad for privacy.  

### 3. Add owner via the app settings vs Safe settings  
We agreed not to add owner from Safe settings. The same key is used for all loaded Safes.  

* It is simpler for the first version, no premature optimisation  

* This is close to how web interface with external wallet behaves  

* It’s too early to assume most users have multiple Safes that have different signer keys each  

* We are flexible to optimise it later  
 
### 4. Do we need password/PIN protection?  
In the first version – no, because phone is already locked. Go with “Are you sure?” dialog to prevent accidental signing, add biometry/password in later iterations.  

![](https://i.imgur.com/LU14KNH.png)  

### 5. Wallet vs key vs account  
Let’s call it 'owner key' instead of 'account', 'owner account' or 'wallet'. It’s not very consistent in the web interface either, a question to consider later.  

* [Difference between address, account and wallet](https://twitter.com/pedrouid/status/1295789310042673157?s=20)  

* You’re not really importing a ‘wallet’  

* In the web interface we call it ‘owner’, ‘wallet’, ‘owner wallet’, ‘connected wallet’.  

* In the future we might rename it ‘signer’, ‘key’ or ‘signing key’ everywhere.  

* During user tests there was no strong preference among the users. So far in the tests they have followed the language used by the interface.  

### 6. Entry point  
The decision was to import owner key from app settings. The alternatives were:  

![](https://i.imgur.com/dkipw9P.png)  

* ‘App settings’ and ‘bottom sheet’ were selected for ‘Prototype A’ and ‘Prototype B’ respectively.  

* ‘App settings’ is simpler to implement but has low discoverability.  

* ‘Bottom sheet’ is more prominent but the relation between Safes and keys might be less clear.  

* User test insights: both options were discoverable, although most users looked in the settings first.  

### 7. To improve discoverability or not  
There were some ideas on improving discoverability of this feature:  

* Suggest to import wallet right after the user loaded the first Safe  

* In case there are Safes show a banner on Balances screen  

![](https://i.imgur.com/vN7Yf3b.png)  

* Decision: not in v1. 

### 8. Loading state – full screen loader vs just the timeline  
After the confirmation has been submitted we show full screen loader. Reasoning:  

* There are multiple requests.  

* To avoid multiple loaders.  

![](https://i.imgur.com/hRsA2A4.png)  

### 9. Success screen vs snackbar  
Show snackbar after the owner key has been imported. Reasoning:   

* You can’t go back from success screen, the key is already imported.  

* ‘Finish’ button does nothing.  

![](https://i.imgur.com/O53sZOF.png)  

### 10. Remove button vs swipe to remove  
Remove text button 'Remove owner' below the list item, replace Etherscan link with Delete icon. No swipe to remove. Reasoning:  

* It’s a list item.  

* Users will hit ‘Remove’ button accidentally.  

* Swipe would be an option if all list items were the same and without chevrons.  

![](https://i.imgur.com/XZBMvST.png)  

## User tests – insights, changes after user tests  
[#27 Signing On Mobile Insights](https://docs.google.com/presentation/d/1exhyCWYZXq4aXUVrhijNkoz9yfNuTqEU6kb-_iSuLjU/edit?usp=sharing) 💡   
Recommendations:  
* Rename 'contract version' → 'Safe version' in the Safe settings  
* Hide derived keys under 'Show more keys'  
* Move entry point to Safe settings  
* Add info about where the execution needs to happen  
* Add info that importing a key will not add anything to the assets  

## Changes after release, metrics  
See [Mobile signing v2 #380](https://app.zenhub.com/workspaces/safe-multisig---mobile-5c1b98250e13551e8aae81eb/issues/gnosis/safe/380) 🐱