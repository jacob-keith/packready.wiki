# Metrics

[Home](Home) · [Architecture](Architecture) · [Backend Services](Backend-Services)

## Evaluation strategy

Stow uses the HEART framework to connect user experience goals with observable product metrics. Firebase Analytics and Remote Config support instrumentation and interface experiments. Firestore provides persisted checklist/account data where appropriate. The team maintains a [metrics specification](https://github.com/jacob-keith/packready/blob/main/docs/METRICS.md) and [A/B test designs](https://github.com/jacob-keith/packready/blob/main/docs/ABTEST.md).

Distinguish **implemented code**, **planned measurement**, and **collected results**. The source review establishes selected event implementations but does not establish dashboard data, an active experiment, sample size or statistically reliable outcomes.

## HEART framework and KPIs

| HEART dimension | Goal | Proposed metric and measurement |
|---|---|---|
| Happiness | Users find packing easier | We measure NPS using the 0–10 recommendation question in our beta survey. The five-star rating collected within Stow measures user enjoyment separately. NPS: % promoters (9–10) minus % detractors (0–6); review optional feedback separately |
| Engagement | Users actively use packing features | Daily active users; average lists created per active user; items packed per visit; template CTR = selections / impressions |
| Adoption | New users reach their first useful outcome | First-list adoption = new users creating a first list / registered users in the same cohort; inspect onboarding funnel |
| Retention | Users return for future activities | D1, D7 and D30 retention = returning members of signup cohort / eligible cohort size |
| Task Success | Users create and complete checklists efficiently | Creation success = completed creation attempts / starts; packing completion = completed lists / eligible lists; median seconds to first item packed |

Define the reporting interval, eligible cohort, event deduplication and denominator before comparing metrics. The existing specification proposes a median time to first item under 30 seconds. Other numeric threshold placeholders in the specification are not finalized targets.

## Analytics implementation

| Event or flag | Evidence in inspected source | Meaning |
|---|---|---|
| `screen_view` | Profile setup widget logs screen name | Screen visit |
| `Completed_onboarding` | Saving the profile logs `gender` and `reminders`. Skip for now bypasses this event. | Actual source spelling differs from planned `onboarding_complete` |
| `sign_up` / `login` | `analytics.dart` compares account creation and last sign-in times. | Matching times mean `sign_up`. Otherwise the event is `login`. Both include `method`. |
| `nps` | The in-app prompt sends a five-star enjoyment rating in `rating`. | Separate from survey NPS and the proposed `nps_submitted` event. |
| `first_item_packed` | `begin_packing_visit.dart` logs first new packed item in a visit | Parameters: `seconds_to_first_check`, `total_items`, `group_by_category` |
| `items_packed_per_visit` | Same action logs on route completion when grouping state is known | Parameters: `items_packed`, `total_items`, `group_by_category` |
| `completed_list` | Tapping Done on Packing List or Checklist Run logs this event when every item on a nonempty list is packed. | Tapping Done again can count the same list twice. The event has no list ID. |
| `group_by_category` | Remote Config read in packing visit logic | Grouping applies when enabled and list has at least ten items |
| `color_change` | Remote Config read in profile setup widget | Evidence of configuration-controlled appearance |

The app measures time from opening the packing list to the first check of each visit. Unchecking and rechecking an item adds another check. When the screen closes and the grouping setting is known, the app reports the count even if it is zero. Visits with no checks have no first-item time. Verify event receipt in GA4 DebugView and reconcile event names/casing with the reporting plan before using them in funnels.

## Planned events and reporting

The metrics specification proposes the following additional analytics events or event names. Their complete instrumentation has not been independently verified.

| Purpose | Planned events |
|---|---|
| Onboarding and adoption | `onboarding_complete`, `first_checklist_created` |
| Checklist creation funnel | `checklist_started`, `checklist_step_viewed`, `checklist_created`, `checklist_abandoned` |
| Template engagement | `template_impression`, `template_selected` |
| Satisfaction | `nps_submitted` |
| Retention | `session_start` and signup cohort properties |

Use GA4 to count daily active users and check which users in each signup cohort return for a session on days 1, 7 and 30. For lists per active user, divide the number of lists created in Firestore by the number of active users in GA4 for the same period. Estimate adoption by finding the share of new accounts with a saved list. Deleted lists can lower that estimate. Use each list's `completed` field for its current packing status.

Use Firebase/GA4 custom definitions for relevant custom parameters. Do not publish names, emails, precise locations or free-text packing contents to analytics. Optional demographic analytics require appropriate disclosure/consent and should not be assumed enabled merely because the planning document mentions them.

## A/B test designs

| Experiment | A | B | Intended evaluation |
|---|---|---|---|
| Navigation | Large create-template button | Bottom navigation | Template CTR, task success, satisfaction, seven-day retention |
| Theme contrast | Standard colors | Higher-contrast colors in light/dark modes | Readability, satisfaction and task performance |
| Progress feedback | Plain checklist | Packing progress indicator | Completion and engagement |
| Checklist organization | Flat list | Collapsible category groups | Time to first check and items packed per visit |

The category-group test design specifies a 50/50 split for lists containing at least ten items and predicts a 20% improvement in time to first pack, with median under 25 seconds. This is a **hypothesis**, not a result. The source includes a corresponding grouping flag and analytics events; actual assignment, experiment launch and outcomes require console verification. Earlier A/B designs also contain unresolved user story placeholders; confirm mappings rather than inventing them.

## Analysis and improvement workflow

1. Define a user story, baseline and success criterion.
2. Confirm the associated event fires once per intended action and parameters are correct.
3. Configure the experiment or cohort reporting in Firebase/GA4.
4. Collect sufficient observations and compare like-for-like cohorts; consider uncertainty and guardrail metrics.
5. Record the result, decision, follow-up issue and any resulting code change.

If retention is low, investigate repeat value; if adoption is low, inspect onboarding; if checklist success is low, inspect funnel drop-offs; if time to first item is high, review ordering and presentation. Do not choose a winning variant based solely on an expected result or a small convenience sample.

## Source references

- [Metrics specification](https://github.com/jacob-keith/packready/blob/main/docs/METRICS.md)
- [A/B test designs](https://github.com/jacob-keith/packready/blob/main/docs/ABTEST.md)
- [Packing visit analytics](https://github.com/jacob-keith/packready/blob/62ebc76577b439448b1393ba348f88991a1b953c/lib/custom_code/actions/begin_packing_visit.dart)
- [Analytics helper](https://github.com/jacob-keith/packready/blob/62ebc76577b439448b1393ba348f88991a1b953c/lib/backend/firebase_analytics/analytics.dart)
