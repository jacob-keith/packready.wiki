# Database Schema

[Home](Home) · [Architecture](Architecture) · [Backend Services](Backend-Services)

## Firestore organization

Stow stores user-specific data in Cloud Firestore. Firebase Authentication supplies the user UID, which is used as the user document ID and as the ownership boundary for nested packing lists and templates. Generated record classes describe typed fields, while custom Dart actions and Cloud Functions also read and write additional fields.

```mermaid
flowchart TD
    AUTH[Firebase Auth UID] --> U[users / uid]
    U --> P[packingLists / listId]
    U --> T[checklistTemplates / templateId]
    U --> TOK[fcm_tokens / tokenId]
    P --> I[Embedded PackItem array]
    T --> I2[Embedded PackItem array]
    H[connection_handles] --> U
    C[connections] --> U
    S[shared_items] --> C
    S --> SNAP[Embedded shared snapshot]
    SUB[subscriptions] --> U
    LOCK[demo_entitlement_locks] --> U
    FEED[packReadyCalendarFeedSecrets / uid / feeds] --> U
    Q[ff_push_notifications / id] --> TOK
    UQ[ff_user_push_notifications / id] --> TOK
    UQ -->|sender| U
```

Arrows indicate logical ownership or association, not SQL foreign keys. Not every listed collection is readable by the client under the currently supplied production rules. See [Backend Services](Backend-Services).

## Core collections and paths

| Path | Purpose | Source |
|---|---|---|
| `users/{uid}` | Profile, preferences, demo plan and connection metadata | `users_record.dart` |
| `users/{uid}/packingLists/{listId}` | Saved activities, trip checklists, progress, calendar/reminder metadata | `packing_lists_record.dart`, `save_packing_list.dart` |
| `users/{uid}/checklistTemplates/{templateId}` | Reusable item lists | `checklist_templates_record.dart`, `demo_entitlements.js` |
| `connection_handles/{handleId}` | Handle-to-user mapping | `connection_handles_record.dart` |
| `connections/{connectionId}` | Connection requests and relationship status | `connections_record.dart` |
| `shared_items/{shareId}` | Shared snapshots and import status | `shared_items_record.dart` |
| `subscriptions/{documentId}` | Billing-related record model; distinct from demo plan fields on `users` | `subscriptions_record.dart` |
| `demo_entitlement_locks/{uid}` | Server-side demo limits and transaction coordination | `demo_entitlements.js` |
| `packReadyCalendarFeedSecrets/{uid}/feeds/{feedId}` | Server-side Apple calendar feed configuration | `load_pack_ready_apple_calendars.js` |
| `users/{uid}/fcm_tokens/{tokenId}` | Push registration records | `firebase/functions/index.js` |
| `ff_push_notifications/{id}`, `ff_user_push_notifications/{id}` | Notification queue records | `firebase/functions/index.js` |

## 1. User record

**Path:** `users/{uid}`

| Firestore field(s) | Type | Purpose |
|---|---|---|
| `uid`, `email`, `display_name`, `photo_url`, `phone_number` | String | Account identity and profile metadata |
| `created_time` | Timestamp | Account record creation |
| `gender`, `home_city`, `date_of_birth` | String | Profile details; date of birth is modeled as a string |
| `activities` | Array of strings | Selected activity preferences |
| `defaultReminder` | String | Default reminder selection |
| `profileCompleted`, `rated`, `dailyReminderEnabled` | Boolean | Profile and preference state |
| `profileLevel`, `userProfileTrip` | String | Profile-related state |
| `profilePercentage`, `logincount` | Integer | Profile and login counters |
| `connectionHandle`, `connectionTag` | String | Connection identity |
| `subscriptionPlan` | String | Demo plan: `free`, `monthly` or `yearly` |
| `subscriptionStartedAt`, `subscriptionExpiresAt` | Timestamp | Demo plan validity period |
| `aiSuggestionsEnabled` | Boolean | AI opt-in setting |
| `calendarSections` | Map | Calendar provider/source configuration maintained by custom code |

Missing optional fields may resolve to defaults in the generated Dart model. Avoid treating model getter defaults as proof that a field exists in Firestore. Do not expose real personal data in documentation or test examples.

## 2. Packing list record

**Path:** `users/{uid}/packingLists/{listId}`

| Field(s) | Type | Purpose |
|---|---|---|
| `tripName`, `activity` | String | List title and activity category |
| `createdTime`, `leaveDate`, `reminderTime` | Timestamp | Creation, departure and alert time |
| `completed`, `recurring` | Boolean | Packing completion and recurrence |
| `items` | Array of PackItem maps | Checklist contents |
| `reminderNote` | String | Reminder description |
| `location` | String | Optional destination stored by custom code |
| `endTime` | Timestamp | Optional activity end time |
| `calendarEventKey`, `calendarId`, `calendarEventId`, `calendarEventTitle`, `calendarSource` | String | Optional linked calendar metadata |
| `calendarWeekdays` | Array of integers | Optional weekday recurrence metadata |
| `calendarExcludedDates` | Array of strings | Optional excluded dates |
| `calendarAllDay` | Boolean | Optional all-day event flag |
| `reminderLeadMinutes` | Integer | Optional reminder lead interval |
| `reminderQueuedMs` | Array of integers | Queued reminder timestamps in milliseconds |

The first nine generated model fields are defined in `packing_lists_record.dart`; the additional calendar/reminder fields above are written by `save_packing_list.dart` or associated reminder actions. Additional implementation-specific fields may exist.

### Embedded PackItem

| Field | Type | Purpose |
|---|---|---|
| `name` | String | Item label |
| `detail` | String | Item notes |
| `packed` | Boolean | Packed status |
| `category` | String | Packing group |

A list saved through the creation action is marked complete when it is nonempty and every item is packed. Item updates should use the existing packing action so the persisted status and screen state remain aligned.

### Illustrative JSON document

Timestamps below use ISO 8601 text for readability. Firestore stores actual Timestamp values; this example is not a raw import file.

```json
{
  "tripName": "Weekend camping",
  "activity": "Camping",
  "createdTime": "2026-12-16T14:00:00Z",
  "leaveDate": "2026-12-19T13:00:00Z",
  "completed": false,
  "recurring": false,
  "location": "Example campground",
  "reminderLeadMinutes": 60,
  "reminderQueuedMs": [],
  "items": [
    {"name": "Tent", "detail": "Two-person", "packed": true, "category": "Gear"},
    {"name": "Flashlight", "detail": "Check batteries", "packed": false, "category": "Gear"}
  ]
}
```

## 3. Checklist template record

**Path:** `users/{uid}/checklistTemplates/{templateId}`

| Field | Type | Purpose |
|---|---|---|
| `name` | String | Template name |
| `activity` | String | Activity category |
| `starterName` | String | Associated starter template name |
| `createdTime`, `updatedTime` | Timestamp | Record lifecycle |
| `items` | Array of PackItem maps | Reusable item definitions |
| `finished` | Boolean | Template state |

Templates are distinct from dated packing lists. The `demoEntitlements` function enforces a limit of three templates for non-premium accounts when creating/importing templates through that callable.

## 4. Connections, sharing and plans

| Collection | Fields and types |
|---|---|
| `connection_handles` | `uid`, `handle` (strings) |
| `connections` | `requesterId`, `recipientId`, `requesterHandle`, `recipientHandle`, `status` (strings); `members` (string array); `createdAt` (timestamp) |
| `shared_items` | `senderId`, `recipientId`, `connectionId`, `kind` (strings); `snapshot` (map); `added` (boolean); `createdAt`, `addedAt` (timestamps) |
| Shared snapshot | `name`, `activity` (strings); `items` (PackItem array) |
| `subscriptions` | `uid`, `billingPlan`, `playProductId` (strings); `premiumUntil` (timestamp); `billingCanceled` (boolean) |
| `demo_entitlement_locks` | `freeRecipient` (string) and/or `lastTemplateAt` (timestamp), written by server-side logic |

The generated `subscriptions` model does not establish a live billing integration. The demonstration entitlement checks read `subscriptionPlan`, `subscriptionExpiresAt` and `aiSuggestionsEnabled` from the user document instead.

## JSON Schema representation

The following Draft 2020-12 schema documents the core packing list shape as JSON (timestamps represented as date-time strings). It is a developer-facing schema, not the Firestore security policy, and is intentionally permissive for optional or future metadata. Actual database documents should use Firestore native timestamps and types. The example schema does not claim to be a deployed validator.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Stow packing list",
  "type": "object",
  "properties": {
    "tripName": {"type": "string"},
    "activity": {"type": "string"},
    "createdTime": {"type": "string", "format": "date-time"},
    "leaveDate": {"type": "string", "format": "date-time"},
    "completed": {"type": "boolean"},
    "recurring": {"type": "boolean"},
    "reminderTime": {"type": "string", "format": "date-time"},
    "reminderNote": {"type": "string"},
    "location": {"type": "string"},
    "items": {
      "type": "array",
      "items": {"$ref": "#/$defs/packItem"}
    }
  },
  "$defs": {
    "packItem": {
      "type": "object",
      "properties": {
        "name": {"type": "string"},
        "detail": {"type": "string"},
        "packed": {"type": "boolean"},
        "category": {"type": "string"}
      }
    }
  }
}
```

## Queries, indexes and integrity

Home, history and activity catalog watchers subscribe to user-scoped records. The exported `firestore.indexes.json` contains no declared composite indexes; it includes a collection-group index override for `fcm_tokens.fcm_token`. Verify actual production indexes against the queries used by new features. An exported file is not a live index inventory.

Use UID ownership checks, transaction-based limits where applicable, server-side validation and the narrowest necessary permissions. Avoid granting access to all user documents to resolve a permission error.

**Source references:** [Record models](https://github.com/jacob-keith/packready/tree/62ebc76577b439448b1393ba348f88991a1b953c/lib/backend/schema) · [Save action](https://github.com/jacob-keith/packready/blob/62ebc76577b439448b1393ba348f88991a1b953c/lib/custom_code/actions/save_packing_list.dart) · [Entitlement function](https://github.com/jacob-keith/packready/blob/62ebc76577b439448b1393ba348f88991a1b953c/firebase/custom_cloud_functions/demo_entitlements.js)
