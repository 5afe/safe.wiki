**Links**   
[1 - Owners don’t know what they’re signing](https://docs.google.com/document/d/1aW0hFvw-Vp-kW0I1IHU4wDr5BNP-FdJF8EVTdfNE5fw/edit#) 📆   

**Mobile**   
[Data decoding v2 - Special handling for multisends #350](https://github.com/gnosis/safe/issues/350) 🐱  
[Data decoding v3 - More info in Multisends #351](https://github.com/gnosis/safe/issues/351) 🐱  
[Data decoding v2 and v3 - Special handling for multisends](https://docs.google.com/document/d/1-yuljSCgmVvEn8Y6dWzjrYotn9UgSxcDC1h74kF08T8/edit?usp=sharing) 📆   
[Show decoded function & params on tx details v1 #329](https://github.com/gnosis/safe/issues/329) 🐱  
[Multisend Miro board](https://miro.com/app/board/o9J_kk63gVk=/) 📌  

**Web**  
[Decoding Transaction Information in Tx List #882](https://github.com/gnosis/safe-react/issues/882) 🐱  
[Decode multiSend tx details #1106](https://github.com/gnosis/safe-react/pull/1106) 🐱  

**Platform:** web, mobile.  

**App version:** Android 2.3.0, iOS 2.5.0, web 2.9.0.  

**Which problem do we solve?**  
Owners don’t know what they’re signing (see [1 - Owners don’t know what they’re signing](https://docs.google.com/document/d/1aW0hFvw-Vp-kW0I1IHU4wDr5BNP-FdJF8EVTdfNE5fw/edit#) 📆). Transaction data is cryptic.  

**How does the feature fit into the product and larger product decisions?**  
This feature adds special handling for multisend transactions. Mobile and web are not quite aligned on this. Web already decodes multisend since v2.9.0.  
 
**What are the metrics and KPIs we will be measuring for this feature?**  
See [Data decoding v2 - Special handling for multisends #350](https://github.com/gnosis/safe/issues/350) 🐱   

**Is there user research or quantitative data informing decisions made here?**  
[Data from discovery interviews Q1 2020](https://dovetailapp.com/projects/afb325b8-a689-4739-8f00-f42acf9aae58/data/b/f7373368-d254-4396-8db1-44bcf3ff9d9c) 💡    
[Insights from discovery interviews Q1 2020](https://docs.google.com/presentation/d/13eQT0Z-ixOLt3-QWokzV57V8n-9tJOMrPjrHV-7HHCs/edit?usp=sharing) 💡    
[Roadmap Q3/Q4 2020](https://docs.google.com/presentation/d/1Ys9bYlaoEl_KyBQri3IjeI_x438mNsExMWgh32sy_T0/edit?usp=sharing) 📆    

## Screens  

### 1. Web – transaction details  

![](https://i.imgur.com/rkuhadu.png)   


![](https://i.imgur.com/cR7n7uj.png)  

### 2. Mobile – multisend transaction details  

![](https://i.imgur.com/YM8oJH1.png)  

### 3. Non-multisend action details   
Changes after v1: add data on top of screen for every non-multisend action.   

![](https://i.imgur.com/wee7CXL.png)   

## Main design decisions   

### 1. Show ‘Action 1, Action 2, ...’ (like web interface does) or show identicons, addresses and function names in the actions list.   
Web interface shows ‘Action 1, Action 2, ...’ and function names in parentheses.   

![](https://i.imgur.com/UT2Y51m.png)   

On mobile we decided to reuse existing elements from transactions list because less additional implementation is needed for this.   

![](https://i.imgur.com/hn8AtsS.png)   

### 2. Show transaction type in the actions list or not   
There could be different transaction types in the Multisend actions list.   

![](https://i.imgur.com/9VI3dw4.png)   

We removed transaction type icon in the actions list in v2 for simplicity. Don’t show token and amount in case of transfers, only show function called.   
Web is not aligned on this and shows custom tx icon for all actions, doesn’t show identicons.   

![](https://i.imgur.com/fzncw1A.png)   

### 3. Show ‘0 ETH’ header everywhere, for every multisend action   
* It’s simpler (same element for all action types)   
* Amount could be non-zero   
* It could be ERC-20 token in the future (in v2 it can only be ETH transfer)   

![](https://i.imgur.com/0mP2p7G.png)   

### 4. What to show when method is not available  
Show ‘Action #’ in the list. When there's no method, there will be no parameters as well. Show undecoded data on details screen in this case.   

![](https://i.imgur.com/EqSMROr.png)   

![](https://i.imgur.com/XNOyhqY.png)   

### 5. Always show undecoded data on multisend action details screen   
Because sometimes parameters are unavailable.   

![](https://i.imgur.com/DPIavth.png)   

### 6. Which identicons to show   
For v2 the identicon in the list should be the ‘to’ identicon of the inner transaction.   

![](https://i.imgur.com/woZPJTZ.png)   

In case of ‘fallback handler’ or ‘mastercopy’ actions the identicon is also the ‘to’ from action details. The address to which 0 ETH was sent is the recipient of actions ‘change mastercopy’ and ‘set fallback handler’.  
In the normal tx list it’s different, we show identicons of new mastercopy and fallback handler in the list.  

![](https://i.imgur.com/YC9MzI7.png)  

### 7. Nested multisends  
Decode only 1 level.   

![](https://i.imgur.com/XC24bL8.png)   

### 8. Non-multisend action details: show undecoded data   
Show undecoded data on top of non-multisend action details screen.   
* Because sometimes parameters are unavailable.   

![](https://i.imgur.com/wee7CXL.png)   

## User tests – insights, changes after user tests   
tbd   

## Changes after release, metrics   
tbd   
