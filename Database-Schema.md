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
| `aiTutorialSeen` | Boolean | Whether the AI tutorial has been shown |
| `aiTurnHistoryRecords` | Map | AI request IDs mapped to Blobs of gzipped JSON for saved changes and Undo |
| `aiTurnHistory` | Blob | Older AI history stored as one gzipped JSON array |
| `calendarSections` | Map | Calendar provider/source configuration maintained by custom code |

Each `calendarSections` key is stored as `provider:id`. Each section contains `id`, `provider`, `name` and `color` as strings and `enabled` as a boolean. Cached sections can also contain `events` as compressed JSON stored in a Blob, `syncVersion` as an integer and `syncedAt`, `syncStart` and `syncEnd` as timestamps.

`appleCalendarSectionsImported` is a boolean that tracks whether Apple Calendar sections have been migrated.

Missing optional fields may resolve to defaults in the generated Dart model. Avoid treating model getter defaults as proof that a field exists in Firestore. Do not expose real personal data in documentation or test examples.

## 2. Packing list record

**Path:** `users/{uid}/packingLists/{listId}`

| Field(s) | Type | Purpose |
|---|---|---|
| `tripName`, `activity` | String | List title and activity category |
| `createdTime`, `leaveDate`, `reminderTime` | Timestamp | Creation, departure and alert time |
| `completed`, `recurring` | Boolean | Packing completion and recurrence |
| `repeatSeriesId` | String | Shared series ID |
| `repeatOriginalDate` | String | Original occurrence date (YYYY-MM-DD) |
| `repeatRule` | Map | Schedule and exceptions for a recurring activity |
| `originEventKey` | String | Original calendar event key when an occurrence or part of a series is split off |
| `originCalendarSource` | String | Original calendar provider when an occurrence or part of a series is split off |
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

`packing_lists_record.dart` defines nine fields. Custom actions also save optional location, calendar, recurrence and reminder fields.

Stow saves a separate packing list for each included date in a recurring activity. These lists share a `repeatSeriesId` without requiring a separate parent document.

The `repeatRule` map can contain `weekdays` (integer array, Monday = 1), `startDate` and `endDate` (inclusive date strings), `startTime` and `endTime` (local HH:mm strings), `excludeHolidays` (boolean), `excludedDates` (array of date strings) and `dayExceptions` (array of maps containing a date or weekday and lists of items to add or remove).

For linked calendars, `calendarPackingMinute` stores the number of minutes after midnight. `calendarFrom` and `calendarUntil` are date strings marking the inclusive start and exclusive end. `calendarSkipFrom` maps weekdays to stop dates, while `calendarExcludedDates` identifies individual dates to skip. When an occurrence is separated from a series, `calendarParentId` can reference the original packing list's document ID under the same user.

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

The lowercase connection tag is the handle document ID. Its `uid` identifies the user. A connection request uses `requesterId~recipientId` as its document ID and stores both user IDs in `members`. A shared item's `connectionId` identifies the accepted connection. When a user imports a shared item, Stow copies its contents into their templates or packing lists and marks the share as added.

The generated `subscriptions` model does not establish a live billing integration. The demonstration entitlement checks read `subscriptionPlan`, `subscriptionExpiresAt` and `aiSuggestionsEnabled` from the user document instead.

## 5. Calendar feeds and notifications

| Path | Fields and types |
|---|---|
| `packReadyCalendarFeedSecrets/{uid}/feeds/{feedId}` | `link`, `name`, `color` (strings). The feed ID matches the Apple source ID in the user's calendar sections. Keep the feed link private. |
| `users/{uid}/fcm_tokens/{tokenId}` | `fcm_token`, `device_type` (strings), `created_at` (server timestamp). A user can register multiple devices. |
| `ff_push_notifications/{id}` | Common notification fields below. Without explicit recipients, the function filters tokens by `target_audience` (string, `All` or a device type). It can split the query using `batch_index` and `num_batches` (integers). |
| `ff_user_push_notifications/{id}` | Common notification fields plus `sender` (reference to a user document) and `timestamp` (creation timestamp). The function skips entries without `user_refs`. |

Both notification queues use `notification_title` and `notification_text` (strings). Optional string fields include `notification_image_url`, `notification_sound`, `initial_page_name`, `parameter_data` (JSON text) and `user_refs` (comma-separated user document paths). The function looks up the notification tokens associated with each recipient. A `scheduled_time` timestamp allows notifications to be sent later.

Packing reminders store the packing list path as `listRef` in `parameter_data` and the scheduled time in the list's `reminderQueuedMs` array. The function processes entries with a missing or empty `status` or a status of `started`. It updates `status` to `succeeded` and records `num_sent` (integer) or sets it to `failed` with an optional `error` message (string).

## JSON Schema representation

The following Draft 2020-12 schema documents the core packing list shape as JSON (timestamps represented as date-time strings). It is a developer-facing schema, not the Firestore security policy, and is intentionally permissive for optional or future metadata. Actual database documents should use Firestore native timestamps and types. The example schema does not claim to be a deployed validator.

In JSON, document references use path strings and Blobs use base64 strings. Maps become objects and lists become arrays. Milliseconds stay integers.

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
    "endTime": {"type": "string", "format": "date-time"},
    "calendarEventKey": {"type": "string"},
    "calendarId": {"type": "string"},
    "calendarEventId": {"type": "string"},
    "calendarEventTitle": {"type": "string"},
    "calendarSource": {"type": "string"},
    "calendarParentId": {"type": "string"},
    "calendarAllDay": {"type": "boolean"},
    "reminderLeadMinutes": {"type": "integer"},
    "calendarPackingMinute": {"type": "integer"},
    "calendarExcludedDates": {"type": "array", "items": {"type": "string"}},
    "calendarFrom": {"type": "string", "format": "date"},
    "calendarUntil": {"type": "string", "format": "date"},
    "calendarWeekdays": {"type": "array", "items": {"type": "integer"}},
    "calendarSkipFrom": {"type": "object", "additionalProperties": {"type": "string", "format": "date"}},
    "reminderQueuedMs": {"type": "array", "items": {"type": "integer"}},
    "repeatSeriesId": {"type": "string"},
    "repeatOriginalDate": {"type": "string", "format": "date"},
    "repeatRule": {"type": "object"},
    "originEventKey": {"type": "string"},
    "originCalendarSource": {"type": "string"},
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

<details>
<summary>View additional collection JSON Schemas</summary>

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$defs": {
    "user": {
      "type": "object",
      "properties": {
        "uid": {"type": "string"},
        "email": {"type": "string"},
        "display_name": {"type": "string"},
        "photo_url": {"type": "string"},
        "phone_number": {"type": "string"},
        "gender": {"type": "string"},
        "home_city": {"type": "string"},
        "date_of_birth": {"type": "string"},
        "defaultReminder": {"type": "string"},
        "profileLevel": {"type": "string"},
        "userProfileTrip": {"type": "string"},
        "connectionHandle": {"type": "string"},
        "connectionTag": {"type": "string"},
        "subscriptionPlan": {"type": "string"},
        "activities": {"type": "array", "items": {"type": "string"}},
        "profilePercentage": {"type": "integer"},
        "logincount": {"type": "integer"},
        "profileCompleted": {"type": "boolean"},
        "rated": {"type": "boolean"},
        "dailyReminderEnabled": {"type": "boolean"},
        "aiSuggestionsEnabled": {"type": "boolean"},
        "aiTutorialSeen": {"type": "boolean"},
        "aiTurnHistoryRecords": {"type": "object", "additionalProperties": {"type": "string", "contentEncoding": "base64"}},
        "aiTurnHistory": {"type": "string", "contentEncoding": "base64"},
        "appleCalendarSectionsImported": {"type": "boolean"},
        "created_time": {"type": "string", "format": "date-time"},
        "subscriptionStartedAt": {"type": "string", "format": "date-time"},
        "subscriptionExpiresAt": {"type": "string", "format": "date-time"},
        "calendarSections": {"type": "object", "additionalProperties": {"$ref": "#/$defs/calendarSection"}}
      }
    },
    "calendarSource": {
      "type": "object",
      "properties": {
        "id": {"type": "string"},
        "provider": {"type": "string"},
        "name": {"type": "string"},
        "color": {"type": "string"},
        "enabled": {"type": "boolean"}
      }
    },
    "calendarSection": {
      "allOf": [
        {"$ref": "#/$defs/calendarSource"},
        {
          "type": "object",
          "properties": {
            "syncVersion": {"type": "integer"},
            "syncedAt": {"type": "string", "format": "date-time"},
            "syncStart": {"type": "string", "format": "date-time"},
            "syncEnd": {"type": "string", "format": "date-time"},
            "events": {"type": "string", "contentEncoding": "base64"}
          }
        }
      ]
    },
    "checklistTemplate": {
      "type": "object",
      "properties": {
        "name": {"type": "string"},
        "activity": {"type": "string"},
        "starterName": {"type": "string"},
        "createdTime": {"type": "string", "format": "date-time"},
        "updatedTime": {"type": "string", "format": "date-time"},
        "finished": {"type": "boolean"},
        "items": {"type": "array", "items": {"$ref": "#/$defs/packItem"}}
      }
    },
    "connectionHandle": {"type": "object", "properties": {"uid": {"type": "string"}, "handle": {"type": "string"}}},
    "connection": {
      "type": "object",
      "properties": {
        "requesterId": {"type": "string"},
        "recipientId": {"type": "string"},
        "requesterHandle": {"type": "string"},
        "recipientHandle": {"type": "string"},
        "status": {"type": "string"},
        "members": {"type": "array", "items": {"type": "string"}},
        "createdAt": {"type": "string", "format": "date-time"}
      }
    },
    "sharedItem": {
      "type": "object",
      "properties": {
        "senderId": {"type": "string"},
        "recipientId": {"type": "string"},
        "connectionId": {"type": "string"},
        "kind": {"type": "string"},
        "added": {"type": "boolean"},
        "createdAt": {"type": "string", "format": "date-time"},
        "addedAt": {"type": "string", "format": "date-time"},
        "snapshot": {
          "type": "object",
          "properties": {
            "name": {"type": "string"},
            "activity": {"type": "string"},
            "items": {"type": "array", "items": {"$ref": "#/$defs/packItem"}}
          }
        }
      }
    },
    "subscription": {
      "type": "object",
      "properties": {
        "uid": {"type": "string"},
        "billingPlan": {"type": "string"},
        "playProductId": {"type": "string"},
        "premiumUntil": {"type": "string", "format": "date-time"},
        "billingCanceled": {"type": "boolean"}
      }
    },
    "demoEntitlementLock": {
      "type": "object",
      "properties": {
        "freeRecipient": {"type": "string"},
        "lastTemplateAt": {"type": "string", "format": "date-time"}
      }
    },
    "appleFeed": {
      "type": "object",
      "properties": {"link": {"type": "string"}, "name": {"type": "string"}, "color": {"type": "string"}}
    },
    "fcmToken": {
      "type": "object",
      "properties": {
        "fcm_token": {"type": "string"},
        "device_type": {"type": "string"},
        "created_at": {"type": "string", "format": "date-time"}
      }
    },
    "notification": {
      "type": "object",
      "properties": {
        "notification_title": {"type": "string"},
        "notification_text": {"type": "string"},
        "notification_image_url": {"type": "string"},
        "notification_sound": {"type": "string"},
        "initial_page_name": {"type": "string"},
        "parameter_data": {"type": "string"},
        "user_refs": {"type": "string"},
        "status": {"type": "string"},
        "error": {"type": "string"},
        "scheduled_time": {"type": "string", "format": "date-time"},
        "num_sent": {"type": "integer"}
      }
    },
    "ff_push_notifications": {
      "allOf": [
        {"$ref": "#/$defs/notification"},
        {
          "type": "object",
          "properties": {
            "target_audience": {"type": "string"},
            "batch_index": {"type": "integer"},
            "num_batches": {"type": "integer"}
          }
        }
      ]
    },
    "ff_user_push_notifications": {
      "allOf": [
        {"$ref": "#/$defs/notification"},
        {
          "type": "object",
          "properties": {"sender": {"type": "string"}, "timestamp": {"type": "string", "format": "date-time"}}
        }
      ]
    },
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

</details>

## Queries, indexes and integrity

Home, history and activity catalog watchers subscribe to user-scoped records. The exported `firestore.indexes.json` contains no declared composite indexes; it includes a collection-group index override for `fcm_tokens.fcm_token`. Verify actual production indexes against the queries used by new features. An exported file is not a live index inventory.

Use UID ownership checks, transaction-based limits where applicable, server-side validation and the narrowest necessary permissions. Avoid granting access to all user documents to resolve a permission error.

**Source references:** [Record models](https://github.com/jacob-keith/packready/tree/62ebc76577b439448b1393ba348f88991a1b953c/lib/backend/schema) · [Save action](https://github.com/jacob-keith/packready/blob/62ebc76577b439448b1393ba348f88991a1b953c/lib/custom_code/actions/save_packing_list.dart) · [Entitlement function](https://github.com/jacob-keith/packready/blob/62ebc76577b439448b1393ba348f88991a1b953c/firebase/custom_cloud_functions/demo_entitlements.js)
