# Contracts (On-chain)

All Gnosis Safe contract state and interactions on-chain can be analyzed via [Dune analytics](https://explore.duneanalytics.com). This includes properties such as:
- Number of Safes deployed
- Safe version
- Number of owners and threshold
- Number of transactions made
- Fund store
- ...

Gnosis Safe dashboards on Dune are tagged with the label `Gnosis Safe`. There is a [main dashboard](https://explore.duneanalytics.com/dashboard/gnosis-safe_2) and a [long list](https://explore.duneanalytics.com/dashboards?tags=Gnosis%20Safe) of dashboards for all kinds of purposes.

# Web (Off-chain)

## General

- Google analytics is used for tracking.
  - [Mainnet](https://analytics.google.com/analytics/web/#/report-home/a83220550w216048681p206493097)
  - [Rinkeby](https://analytics.google.com/analytics/web/#/report-home/a83220550w216025621p206479581)
  - [xDai](https://analytics.google.com/analytics/web/#/report-home/a83220550w247897881p230032492)
  - [EWC](https://analytics.google.com/analytics/web/#/report-home/a83220550w247836524p229984439)
  - [Volta](https://analytics.google.com/analytics/web/#/report-home/a83220550w247907871p230031360)
- Default properties such as device types and operating system are tracked.
  - e.g. Number of unique visitors daily/weekly/monthly or time spent on page
- The landing page is tracked separate from the app:
  - [Landing page](https://analytics.google.com/analytics/web/#/report-home/a83220550w230799977p217024170)
  - [Landing page (Rinkeby)](https://analytics.google.com/analytics/web/#/report-home/a83220550w230830657p217110240)
- Users have to accept the analytics cookie before they show up in the tracking. We don't track users that don't accept.
- Tracking data can best be viewed via Datastudio:
  - [Mainnet](https://datastudio.google.com/reporting/83f8c228-680e-4de2-aeff-11cc4c86cc86)
  - [xDai](https://datastudio.google.com/reporting/66e9971c-e892-4c3d-a64f-b720be74f1a3)

## Custom dimensions
There's a single custom dimension – `chain` – indicating the chain id of the viewed safe.

## Custom events

- Wallet connected
  - `category: 'Wallets'`
  - `action: 'Connect a wallet'`
  - `label: <provider name>`
- Safe created
  - `category: 'User'`
  - `action: 'Created a safe'`
- Navigation (`category: Safe Navigation`)
  - Open Safe list via Sidebar (`action: Safe List Sidebar`)
  - Open coins (`action: Coins`)
  - Open collectibles (`action: Collectibles`)
  - Open transactions (`action: Transactions`)
  - Open address book (`action: AddressBook`)
  - Open Safe apps (`action: Apps`)
    - `label: <Safe app name>`
  - Open settings (`action: Settings`)
    - Details (`label: Details`)
    - Owners (`label: Owners`)
    - Advanced (`label: Advanced`)

## Misc

- Download counts of the desktop app can be found here: https://githubstats0.firebaseapp.com/
- The [Safe transaction service](https://safe-transaction.gnosis.io/) has an endpoint (`/multisig-transactions/analytics/`) to provide data on the number of Safe app transactions based on the `origin` field.


# Mobile (Off-chain)

## General

- [Firebase analytics](https://firebase.google.com/docs/analytics) is used.
- Data is synced to Google analytics
  - [Production Mainnet](https://analytics.google.com/analytics/web/#/p243403902/reports/home)
  - [Production Rinkeby](https://analytics.google.com/analytics/web/#/p243409748/reports/home)
  - [Staging](https://analytics.google.com/analytics/web/#/p243391456/reports/home)
- Default [user properties](https://support.google.com/firebase/answer/6317486?hl=en) are tracked.
- [Personalized advertising features are disabled](https://firebase.google.com/docs/analytics/configure-data-collection?platform=ios#disable_personalized_advertising_features)
- [[How to check tracking events with BigQuery|How-to-check-tracking-events-with-BigQuery]]
- There is a datastudio dashboard for the data: [Mainnet](https://datastudio.google.com/reporting/f1538189-3dbb-4a25-82d5-3f9f0d8a1927)


## Tracking events and user properties

- _[Documentation on user properties](https://firebase.google.com/docs/analytics/user-properties)_
- Every screen should be tracked as separate event.
- These events have the prefix `screen_`
- We cannot use the Firebase native [screen tracking](https://firebase.google.com/docs/analytics/screenviews) since that's not working for us on iOS with SwiftUI. There is an [issue on Github](https://github.com/firebase/firebase-ios-sdk/issues/4838) for this.
- The screen name is set as event name with a `screen_` prefix. [[Overview screen tracking|Overview-screen-tracking]]
- There is a [limit of 500](https://support.google.com/firebase/answer/9237506?hl=en) unique event names on Firebase, afterwards they get dropped ([Error code 8](https://firebase.google.com/docs/analytics/errors))
- There are some [reserved names](https://support.google.com/firebase/answer/6317485) we cannot use.
- Params:
  - `chain_id` (String): 
    - `none` if the chain id is not known yet
    - Chain identifier (e.g. `"1"` for mainnet) if it is already known:
      - By default take it from the currently selected safe chain
      - In the flow of adding a new safe specify it as the future Safe chain id

[Full list of events and user properties](https://docs.google.com/spreadsheets/d/1mj9iQIhpM-Pak7lQMb1dmxhQn1QdJoJyhbc730dZNzA/edit#gid=0)
