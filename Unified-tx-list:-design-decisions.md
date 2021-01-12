**Links**  
[Uniform transaction list view #353](https://app.zenhub.com/workspaces/safe-multisig---mobile-5c1b98250e13551e8aae81eb/issues/gnosis/safe/353undefined) 🐱  
[Uniform transaction list view (Transaction List v2) #820](https://app.zenhub.com/workspaces/safe-multisig---web-5ce554debb310a35b2f8b6f8/issues/gnosis/safe-react/820undefined) 🐱   
[Problem and proposal + kickoff meeting](https://docs.google.com/document/d/1IFewa3cqblEC4TG_cjjFJ6wJUXcRP0luw39QuKua3eU/edit?usp=sharing) 🐱   
[Hypothetical press release](https://docs.google.com/document/d/1QwQy9J3nyTASKsd0z-5zhXRB-ojpU6jUP47XICNUAXA/edit) 📆   
[2020-11-11 Refinement](https://docs.google.com/document/d/1DI2x4QbhG9gOCuieHk__ZJy_8yXXsOYgmlP3qaBl1OY/edit?usp=sharing) 📆   
[2020-12-01 Refinement](https://docs.google.com/document/d/1f_OIcyqHPoOeIYMEg7EhE8i1Y5jjl5cpen_t2ViOGqg/edit) 📆   
[Voting on Slack](https://gnosisinc.slack.com/messages/CQB729LLF/p1606391049085400?thread_ts=1606322938.074900) 📣   

**Platform:** web, mobile   

**App version:** iOS 2.8.0, Android 2.8.0, web: tbd.    

**Which problem do we solve?**  
See [4 Same view on all platforms (e.g. Transactions)](https://docs.google.com/document/d/1_-XPm24eYLuc-9qqQrb3VZk0Ywkpy_eH2SXEm_uka2o/edit#) 📆. 

**How does the feature fit into the product and larger product decisions?**  
See [Uniform transaction list view #353](https://app.zenhub.com/workspaces/safe-multisig---mobile-5c1b98250e13551e8aae81eb/issues/gnosis/safe/353undefined) 🐱

**What are the metrics and KPIs we will be measuring for this feature?**  
tbd

**Is there user research or quantitative data informing decisions made here?**  
[#24 Safe Apps & Layout Redesign user tests insights](https://docs.google.com/presentation/d/1zIi1uJrzLOS6T9B2qFgMr6_-gxXpYrvY5dWh-FUAbEw/edit) 💡  
[#26 Safe Multisig Transactions user tests insights](https://docs.google.com/presentation/d/12ZRbsU8lQAldaWiUllIfwRWpqt6dEoXxqw9tyFmdX5A/edit?usp=sharing) 💡   
[#29 Quick Transaction List tests insights](https://docs.google.com/document/d/1t4_pumT-XO-cva6hBwjm4Am1RjryyVWjflzpuyh_Oh0/edit#) 💡   
[#30 Rejections & Advanced Parameters user tests insights](https://docs.google.com/presentation/d/1rOGaE9u7Q3R_yW_eN4kalCKlAZK6sAFEFFGN4l20Qps/edit?usp=sharing) 💡   
 
## Screens   

### 1. Queue  

![Queue](https://i.imgur.com/chRqHWk.png)   

### 2. History  

![History](https://i.imgur.com/YysMLS2.png)   

### 3. Only one next transaction   

![Only one next transaction](https://i.imgur.com/l0uu8A8.png)   

### 4. Nothing in queue   

![Nothing in queue](https://i.imgur.com/JDCjHEl.png)   

## Main design decisions  

### 1. Structure with two lists  

Previously, there was a single list on web and mobile. Web had column sorting and pagination. Mobile had 2 sections – ‘Queue’ for awaiting transactions and ‘History’ for past transactions:   

![Previous version](https://i.imgur.com/7FTzhLI.png)   

After several iterations and a quick round of user tests we chose a structure with 2 separate tabs: ‘Queue’ and ‘History’. ‘Queue’ tab has 2 sections – ‘Next transaction’ for a transaction that needs to be executed first (with the lowest nonce) and ‘Queue’ for other awaiting transactions. Reasoning:  
* Faster implementation. Nonces in the queue are sorted ascending, in history they are sorted descending. Two different sortings in one list could cause problems with pagination and therefore are harder to implement.    
* UX argument: it’s easier to find awaiting transactions than when there’s one list. It’s easy to see a transaction that needs to be executed first.   
* Results of quick user tests: 4 out of 5 users preferred the version with 2 lists.   
The alternatives were:   
1. Switch between queue and history in the sidebar:   

![Sidebar](https://i.imgur.com/CpVI2Jo.png)   

2. Fixed ‘Next transaction’ on top, tabs below:   

![Fixed 'Next'](https://i.imgur.com/ercvUpf.png)   

3. Single list, next transaction on top, ‘Show more’ button to expand all queued transactions, history below:   

![Show more](https://i.imgur.com/r2NQCI7.png)   

### 2. Which tab to open first  

Queue tab always opens first on session start. Switching Safes does not alter the selection of the tabs (on mobile only). Switch between bottom tabs resets the tab to the “queued” (Android only). Reasoning:   
* This is predictable behaviour. There are no examples of apps which open different tabs depending on the content. 
Queue is more important. People probably check it more often than history.   
* On mobile, ‘Settings’ and ‘Assets’ tabs work the same: on session start the first tab opens.   
* This option won [voting on Slack](https://gnosisinc.slack.com/archives/CQB729LLF/p1606391049085400?thread_ts=1606322938.074900&cid=CQB729LLF) 📣.  
* However, one person during Rejections user tests saw an empty state and didn’t notice there were two tabs (see [insights](https://docs.google.com/presentation/d/1rOGaE9u7Q3R_yW_eN4kalCKlAZK6sAFEFFGN4l20Qps/edit?usp=sharing) 💡). People who participated in quick user tests didn’t see an empty state so their choice was probably not informed.   
The alternatives were:   
1. Always open history, no matter if the queue is empty or not.   
2. Open history when the queue is empty, open queue if it's not empty.   
3. Open the queue when it's not empty, but hide tabs (and thereby open history) when the queue is empty.   
4. Remember your last viewed tab from the last session.   

### 3. ...   

...
 
### 4. ...    
...



## User tests – insights, changes after user tests  
[#27 Signing On Mobile Insights](https://docs.google.com/presentation/d/1exhyCWYZXq4aXUVrhijNkoz9yfNuTqEU6kb-_iSuLjU/edit?usp=sharing) 💡   
Recommendations:  
...

## Changes after release, metrics  
tbd   