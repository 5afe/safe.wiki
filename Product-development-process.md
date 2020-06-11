## Team :bowling:

- Software engineers :hammer_and_wrench:
- Product managers :rocket:
- UX/UI designers, UX researchers :dart:
- QA engineers (?)

## Cycle

We are doing sprints with a length of 2 weeks (10 working days).

| Week    | Day       | Activities Sprint A                                            | Activities Sprint B                                            | Activities Sprint C                                           | ... |
|:--------|:----------|:---------------------------------------------------------------|:---------------------------------------------------------------|:--------------------------------------------------------------|:----|
| :one:   | Monday    |                                                                |                                                                |                                                               |     |
|         | Tuesday   | (Estimation :balance_scale:), Sprint planning :bookmark_tabs:  |                                                                |                                                               |     |
|         | Wednesday |                                                                |                                                                |                                                               |     |
|         | Thursday  |                                                                |                                                                |                                                               |     |
|         | Friday    |                                                                |                                                                |                                                               |     |
| :two:   | Monday    |                                                                | Work on requirements :black_nib:                               |                                                               |     |
|         | Tuesday   |                                                                | Work on reqs :black_nib:                                       |                                                               |     |
|         | Wednesday |                                                                | Work on reqs :black_nib:                                       |                                                               |     |
|         | Thursday  |                                                                | Reqs final at 3pm :black_nib:                                  |                                                               |     |
|         | Friday    | QA :rotating_light:                                            |                                                                |                                                               |     |
| :three: | Monday    | Release :ship:                                                 |                                                                |                                                               |     |
|         | Tuesday   | Sprint review :vertical_traffic_light:, retro :roller_coaster: | (Estimation :balance_scale:), Sprint planning :bookmark_tabs:  |                                                               |     |
|         | Wednesday |                                                                |                                                                |                                                               |     |
|         | Thursday  |                                                                |                                                                |                                                               |     |
|         | Friday    |                                                                |                                                                |                                                               |     |
| :four:  | Monday    |                                                                |                                                                | Work on requirements :black_nib:                              |     |
|         | Tuesday   |                                                                |                                                                | Work on reqs :black_nib:                                      |     |
|         | Wednesday |                                                                |                                                                | Work on reqs :black_nib:                                      |     |
|         | Thursday  |                                                                |                                                                | Reqs final at 3pm :black_nib:                                 |     |
|         | Friday    |                                                                | QA :rotating_light:                                            |                                                               |     |
| :five:  | Monday    |                                                                | Release :ship:                                                 |                                                               |     |
|         | Tuesday   |                                                                | Sprint review :vertical_traffic_light:, retro :roller_coaster: | (Estimation :balance_scale:), Sprint planning :bookmark_tabs: |     |

Meeting outside of sprint cycle: Gnosis Safe Team weekly every Tuesday.

## Activities

### Work on requirements :black_nib:

- Product managers :rocket: define requirements
- Product manager prioritizes tickets
  - Always make sure that tickets are prioritized properly.
- Software engineers :hammer_and_wrench: add technical details and split epics up into tech tasks
- UX researchers perform research and tests
- UX/UI designers :dart: refine screens
  - Prototypes on Invision
  - Later stages on Zeplin
- Software engineers :hammer_and_wrench: discuss technical details
- The entire team :bowling: thrives for clarifying open questions and thriving for adding details to requirements
- The requirements should be final from product the week before a start of a sprint at Thursday 3pm.

### Estimation :balance_scale:

- Estimate implementation effort for features
- Run by Software engineers :hammer_and_wrench:
- Doesn't have to happen Tuesday as indicated in the table above. This is just the last possible moment.

### Sprint planning :bookmark_tabs:

- Team :bowling: commits to a set of features
- Potentially reprioritize tickets based on estimations
- Ideally no technical discussions

### QA :rotating_light:

- The specific QA process is to be defined.
- Types of QA that make sense:
  - Feature QA
  - Release QA
  - Regression tests

### Release :ship:

- Requires release notes and potentially updated store assets
- Mobile apps are release to the store
- Further activities to be defined, e.g.
  - Internal announcement on Slack
  - External accouncement on Twitter


### Sprint review :vertical_traffic_light:

- Meeting for the entire team :bowling:
- Review features and completion.
- Demo current state and new features.


### Retro :roller_coaster:

- Meeting for the entire team :bowling:
- Reflect on performance and collaboration during the last 2 weeks
- Decide on process changes.
- Specific retro format to be defined

### Team weekly

- Team meeting with the entire Gnosis Safe team :bowling:
- Independent of the sprint activities


## Tickets and agile board

- We are using a [Zenhub agile board](https://app.zenhub.com/workspaces/gnosis-safe-5c1b98250e13551e8aae81eb/board?filterLogic=any&repos=156711728).

### Epics

- Epics for features reside in https://github.com/gnosis/safe/.
- Epics describe product features to be implemented.
- Epics are generally created by the product manager.
- Epics are refined by the product manager together with the rest of the team.
- Epics in the `Product backlog` column are not prioritized and work in progress.
- Epics in the `Specs to review` column are sorted by priority and ready for feedback and development.
- Epic labels
  -  `Android/iOS 🏗`: Epic is in to do or implementation is in progress on Android/iOS - **added by product manager**
  -  `Android/iOS ready for QA 🙏`: Epic is marked as ready for QA by devs on Android/iOS  - **added by dev team**
  -  `Android/iOS ✅`: Marked as done by QA on Android - **added by QA**
- Epic is closed when it is done on both platforms - **moved/closed by product manager**


### Technical tasks

- Client repos: https://github.com/gnosis/safe-android/ & https://github.com/gnosis/safe-ios/
- Dev teams splits up epics into technical tasks that get estimated.
- Client tasks are connected to the epic.
- After implementation, devs move tickets to `Ready for QA`
- QA either closes the ticket when happy, otherwise ticket gets reopened and moved to `Dev backlog`

### Bugs

- Bugs are created on the respective client repo.
- When a ticket is part of the current sprint, it is re-opened. When it was part of a past sprint, a bug ticket is created instead.