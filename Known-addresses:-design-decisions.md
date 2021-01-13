**Links**  
[Display human readable names for known addresses #337](https://app.zenhub.com/workspaces/safe-multisig---mobile-5c1b98250e13551e8aae81eb/issues/gnosis/safe/337undefined) 🐱   
[Display human readable names for known addresses #1638](https://app.zenhub.com/workspaces/safe-multisig---web-5ce554debb310a35b2f8b6f8/issues/gnosis/safe-react/1638) 🐱   
[2020-11 Kickoff: Known addresses](https://docs.google.com/document/d/198DfSRBvyT8UTF8ynNMrcHMFu_2z_d5PFtAgyHs1TAc/edit?usp=sharing) 📆   
[Hypothetical press release](https://docs.google.com/document/d/11ABA0Nj9gQ_yyCTn-4vgNfJ5XqqputXENTNUcIe03E8/edit) 📆   
[List of known contracts](https://docs.google.com/spreadsheets/d/1JVvwTfp3WNQ1CXMx8xVQ2n7Aj-u0KDiXxGHNW5OjHb4/edit#gid=0) 📆   
[Spec: Human readable names for Known addresses](https://docs.google.com/document/d/1kY7KQ0x135z4TzUsqjAdQ-7z42oKe7-pY89BfOkHkfE/edit?usp=sharing) 📆   

**Platform:** web, mobile   

**App version:** tbd.    

**Which problem do we solve?**  
See [1 - Owners don’t know what they’re signing](https://docs.google.com/document/d/1aW0hFvw-Vp-kW0I1IHU4wDr5BNP-FdJF8EVTdfNE5fw/edit#) 📆.   

**How does the feature fit into the product and larger product decisions?**  
This will change the appearance of addresses in transactions list, details and in address book.   

**What are the metrics and KPIs we will be measuring for this feature?**  
tbd

**Is there user research or quantitative data informing decisions made here?**  
[Data from discovery interviews Q1 2020](https://dovetailapp.com/projects/afb325b8-a689-4739-8f00-f42acf9aae58/data/b/f7373368-d254-4396-8db1-44bcf3ff9d9c) 💡   
[Insights from discovery interviews Q1 2020](https://docs.google.com/presentation/d/13eQT0Z-ixOLt3-QWokzV57V8n-9tJOMrPjrHV-7HHCs/edit?usp=sharing) 💡   
 
## Screens   

### 1. Contract interaction (undecoded data) – known address   

![Undecoded data](https://i.imgur.com/KE0ZRGA.png)   

### 2. Contract interaction (data decoded) – known address   

![Decoded data](https://i.imgur.com/LJA6sWV.png)   

### 3. Contract interaction (ERC20 token approval) – known address   

![ERC-20 approval](https://i.imgur.com/4vUaq7O.png)   

### 4. Send – known address   

![Send](https://i.imgur.com/OgZr9LX.png)   

### 5. Settings change – add owner   

![Add owner](https://i.imgur.com/ljlPVyg.png)   

### 6. Safe app transaction – known address   

![Safe app](https://i.imgur.com/tzUyHGK.png)   

### 7. NFT transfer – known address   

![NFT](https://i.imgur.com/xgkaZFq.png)   

### 8. Contract interaction when known address is in an address book   

![Address book](https://i.imgur.com/Iex0bHb.png)   

### 9. Contract interaction, known address is in an address book (approveHash call of an imported Safe to another imported Safe)   

![approveHash](https://i.imgur.com/29u8b7s.png)   

### 10. Contract interaction when there is no mapping   

![No mapping](https://i.imgur.com/cxzg0aN.png)   

### 11. Replace owner – known address   

![Replace owner](https://i.imgur.com/N0OUoJz.png)   

### 12. Remove owner – known address   

![Remove owner](https://i.imgur.com/jLx7prf.png)   

### 13. Set fallback handler – known address   

![Set fallback handler](https://i.imgur.com/X0RzTgJ.png)   

### 14. Change mastercopy – known address   

![Mastercopy](https://i.imgur.com/Pm1R2ZI.png)   

### 15. Safe creation – known address   

![Create Safe](https://i.imgur.com/l70ffDK.png)   

### 16. Enable module – known address   

![Enable module](https://i.imgur.com/XC0Uz8O.png)   

### 17. Disable module – known address   

![Disable module](https://i.imgur.com/WLg9KWE.png)   

## Main design decisions  

### 1. How to display known addresses  

The simplest solution is to change the name and swap the identicon for a logo:   

![Address](https://i.imgur.com/B6hSOv2.png)    

The alternatives were to show different labels and checkmarks:   

![Badges](https://i.imgur.com/tsb8YO8.png)   

### 2. To show mapping or not when a parameter inside decoded data is a known address  

Don’t look for addresses inside decoded data in the first version.  

![Inside decoded](https://i.imgur.com/7fNfyKA.png)      

### 3. How to differentiate from address book entries   

In the first version there is no visual differentiation. Reasoning:   

* Faster shipping: reuse existing UI.    

However, in the future the user should be able to visually differentiate between local address book entries, safe app names and known contracts. If the same Safe is observed by different owners with different address books they could have different appearance for the same contracts. This can be confusing.   
 
Not applicable on mobile because there is no address book.   

### 4. Does address book or backend have a priority   

Local address book name has a priority over the name that came from backend. We show identicon and custom name when the user has added a known contract to the address book:   

![Address book](https://i.imgur.com/2EiSFya.png)   

Reasoning:   

* Faster shipping: reuse existing UI.    
* If the backend had a priority over custom names it could cause confusion.   
 
Not applicable on mobile because there is no address book.   

### 5. To show Safe app logo for Safe apps transactions or not   

Safe apps transactions are a different feature and part of the unified transaction list issue. We show them as contract interactions.   

![Safe apps](https://i.imgur.com/gA4IiGE.png)   

## User tests – insights, changes after user tests  
tbd

## Changes after release, metrics  
tbd   