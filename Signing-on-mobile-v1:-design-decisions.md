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

**App version:** tbd  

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

![](https://imgur.com/a/UDnDXrf)  

### 2. Sign transaction  

![](https://imgur.com/a/96xkPj2)

