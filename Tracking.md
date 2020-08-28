## General

- [Firebase analytics](https://firebase.google.com/docs/analytics) is used.
- Default [user properties](https://support.google.com/firebase/answer/6317486?hl=en) are tracked.
- [Personalized advertising features are disabled](https://firebase.google.com/docs/analytics/configure-data-collection?platform=ios#disable_personalized_advertising_features)
- [[How to check tracking events with BigQuery|How-to-check-tracking-events-with-BigQuery]]


## Custom user properties
_[Docs](https://firebase.google.com/docs/analytics/user-properties)_

User properties should be tracked with every single event.

#### `num_safes`
- Integer (Tracked as String though since Firebase only allows Strings for user properties.)
- Should be the number of Safes that the user has added on their device.
- Number is 0 after fresh install
- Number is increased when adding a Safe to the device
- Number is decreased when removing a Safe from the device.

#### `push_info`
- string
- `unknown` if we haven't asked for push access yet (iOS only since we have push permission on Android by default)
- `enabled` if we have push notification permission (or enabled it after previously denying)
- `disabled` if the user denied push permission (or removed it after previously allowing)

## Screen view tracking

- Every screen should be tracked as separate event.
- We cannot use the Firebase native [screen tracking](https://firebase.google.com/docs/analytics/screenviews) since that's not working for us on iOS with SwiftUI. There is an [issue on Github](https://github.com/firebase/firebase-ios-sdk/issues/4838) for this.
- The screen name is set as event name with a `screen_` prefix. [[Overview screen tracking|Overview-screen-tracking]]
- There is a [limit of 500](https://support.google.com/firebase/answer/9237506?hl=en) unique event names on Firebase, afterwards they get dropped ([Error code 8](https://firebase.google.com/docs/analytics/errors))
- There are some [reserved names](https://support.google.com/firebase/answer/6317485) we cannot use.