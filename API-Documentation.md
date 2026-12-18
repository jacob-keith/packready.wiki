# API Documentation

[Home](Home) · [Architecture](Architecture) · [Backend Services](Backend-Services)

## Integration overview

Stow uses Firebase callable Cloud Functions and external web APIs. Callable functions are invoked using the Firebase SDK; they are not ordinary unauthenticated REST endpoints. The custom callables in the inspected source use region `us-central1`. The Firebase SDK manages the callable envelope and supplies the authenticated user's token when available.

All request examples use fictional values and omit credentials. The interfaces below describe the source contracts, not a guarantee that the corresponding production functions have been deployed.

## Callable functions

| Callable | Purpose | Principal access requirements |
|---|---|---|
| `packReadyAiOrchestrator` | Plan app-wide edits, deletes and drafts from a natural-language request | Authenticated user, active demo Premium, AI Suggestions enabled |
| `packReadyAiTripDraft` | Generate or modify checklist/template drafts | Same AI requirements |
| `packReadyAiTranscribe` | Convert a voice prompt to text | Same AI requirements |
| `demoEntitlements` | Demo plan activation, preferences, template creation/import and sharing limits | Authenticated user; operation-specific checks |
| `packReadyEnsureConnectionTag` | Reserve or retrieve a connection tag | Authenticated user |
| `loadPackReadyAppleCalendars` | Manage Apple calendar feed sources and retrieve events | Authenticated user |

### 1. AI orchestrator

**Callable:** `packReadyAiOrchestrator`  
**Server file:** `pack_ready_ai_orchestrator.js`  
**Provider:** Anthropic Messages API

| Request field | Type / constraint |
|---|---|
| `prompt` | Nonempty string, maximum 500 characters |
| `today` | String, `YYYY-MM-DD` in the user's local date |
| `calendars` | Array, defaults to empty |
| `calendarSeries` | Array, defaults to empty |
| `calendarEvents` | Array, defaults to empty |
| `activities` | Array, defaults to empty |
| `templates` | Array, defaults to empty |

The combined JSON snapshot is limited to 250,000 UTF-8 bytes. Stow checks that the user has an active monthly or yearly demo plan and AI Suggestions enabled before sending the request. The planner verifies that the user is signed in, validates the request and checks that the proposed changes reference existing activities or templates where required.

Example request payload:

```json
{
  "prompt": "Create a packing list for camping this Saturday",
  "today": "2026-12-16",
  "calendars": [],
  "calendarSeries": [],
  "calendarEvents": [],
  "activities": [],
  "templates": []
}
```

The planner returns a `summary` and up to eight `actions`. The `plannedCount` field indicates how many actions are included in the plan. If the planner needs more information, cannot validate the plan or finds no matching activities or templates, the `actions` array is empty.

Stow displays the proposed changes for review and only saves them to Firestore after the user confirms them. The supported action types are listed in the JSON schema below.

Runtime settings: 45-second callable timeout; two maximum instances; 35-second upstream request timeout. The function uses the configured `ANTHROPIC_API_KEY` secret. No key value belongs in the app or Wiki.

### 2. AI trip/checklist draft

**Callable:** `packReadyAiTripDraft`  
**Server file:** `pack_ready_ai_trip_draft.js`

| Request field | Type / constraint |
|---|---|
| `prompt` | Nonempty string, maximum 500 characters |
| `today` | `YYYY-MM-DD` string |
| `sources` | Array, up to 42 entries; each must have a nonempty string `id` |
| `pickSourceItems` | Boolean; true selects item-level source mode |
| `savedTemplateCount` | Optional integer; valid range 0–30, otherwise derived from sources |
| `templateMode` | Boolean; true requests a template draft |
| `currentChecklist` | Optional existing checklist input, sanitized by server |

The serialized sources/current checklist payload is limited to 220,000 UTF-8 bytes. Example request:

```json
{
  "prompt": "Make a gym packing checklist",
  "today": "2026-12-16",
  "sources": [],
  "pickSourceItems": false,
  "savedTemplateCount": 0,
  "templateMode": false
}
```

The normalized response includes fields such as `title`, `activityDate`, `repeatRule`, `sourceIds`, `starterItems` and `extras`. Depending on request mode it may include `sourceItems`. Date and recurrence fields may be null in template/modify mode. Source IDs are filtered against known sources; results are capped and sanitized. The client must handle null values and review the draft before saving it.

### 3. Voice transcription

**Callable:** `packReadyAiTranscribe`  
**Server file:** `pack_ready_ai_transcribe.js`  
**Provider endpoint:** `POST https://api.groq.com/openai/v1/audio/transcriptions`

Input: `{ "audio": "<base64-encoded WAV>" }`. The server validates a 44-byte-header PCM WAV recording, mono, 16 kHz, 16-bit audio, with a maximum duration of three minutes. It forwards the audio using multipart form data and model `whisper-large-v3-turbo`.

Output:

```json
{"text":"Create a packing list for my weekend trip"}
```

The callable timeout is 60 seconds and the upstream timeout is 45 seconds. `GROQ_API_KEY` is read from the server environment; confirm it is configured securely. Audio is transmitted to the transcription provider, so ensure recording permission and appropriate privacy disclosure.

### 4. Demonstration entitlements

**Callable:** `demoEntitlements`  
**Server file:** `demo_entitlements.js`

| `operation` | Additional request fields | Intended effect |
|---|---|---|
| `activate` | `plan`: `free`, `monthly`, `yearly` | Update demo plan validity and AI preference state |
| `preference` | `enabled`: boolean | Update AI Suggestions for eligible users |
| `template` | `payload`: `name`, `items`, optional `activity`, `starterName` | Create a reusable template subject to plan limit |
| `importTemplate` | `payload.id`: shared item document ID | Import a template for its intended recipient |
| `share` | `payload.edge`, `payload.kind`, `payload.snapshot` | Validate accepted connection and create shared content |
| `demoShare` | `payload.recipient`: supported demo connection identifier | Enforce demo recipient limit |

Returns boolean `true` on successful completion. Uses Firestore transactions and entitlement lock documents. Free accounts have a three-template limit and a one-recipient sharing limit when these callable paths are used. The source also contains direct client writes for plan activation and AI preferences; the existence of the callable does not mean that all entitlement mutations currently pass through it. These are demo plans rather than verified payment processing.

### 5. Connection tags

**Callable:** `packReadyEnsureConnectionTag`  
**Server file:** `pack_ready_ensure_connection_tag.js`

Input: optional `fallbackName` string. The server reserves or retrieves a tag using the authenticated user's profile and the `connection_handles` collection. Returns an object containing `tag` when reservation succeeds. The client should not generate arbitrary tags that bypass collision checks.

### 6. Apple calendar integration

**Callable:** `loadPackReadyAppleCalendars`  
**Server file:** `load_pack_ready_apple_calendars.js`

| Operation | Principal input | Response purpose |
|---|---|---|
| `list` | `operation: "list"` | List available feed sources |
| `add` | `link`, optional `name`, `color` | Validate and add a feed; return source metadata |
| `events` | `ids` array and either a valid `from`/`to` range of at most 460 days or a valid `anchor` date | Returns `events` from successful feeds and `failed`, the number of feeds that failed |
| `disconnectPreview` | `sources` | Preview linked activity impact |
| `disconnect` | `sources`, `disposition`: `keep` or `remove` | Disconnect and handle associated records |

Calendar links are sensitive, because possession of a private feed URL may grant access. The function stores feed configuration in server-side user-scoped collections. Do not include feed URLs in logs, screenshots or examples.

## External HTTP APIs

### Open-Meteo — geocoding and weather

The custom `load_home_forecast.dart` action resolves destination cities using Open-Meteo geocoding and obtains forecast data using the coordinates. A generated `WeatherCall` also exists with a fixed-coordinate three-day forecast; the custom action is the more flexible location-aware implementation.

| Interface | Method | URL |
|---|---|---|
| Geocoding | GET | `https://geocoding-api.open-meteo.com/v1/search` |
| Forecast | GET | `https://api.open-meteo.com/v1/forecast` |

Geocoding request: `name`, `count=5`, `language=en`, `format=json`. The action reads candidate `results` including `latitude`, `longitude`, `name`, `admin1`, `country`, and `country_code` and uses a region hint where available.

Forecast request example (query parameters):

```text
latitude=41.48
longitude=-71.52
hourly=temperature_2m,weather_code,wind_speed_10m
daily=temperature_2m_max,temperature_2m_min,weather_code,wind_speed_10m_max
timezone=auto
forecast_days=16
temperature_unit=fahrenheit
wind_speed_unit=mph
```

The response's `daily` and `hourly` arrays are parsed into forecast information associated with date/time; custom code also requests a configured past-day interval. It caches forecasts and handles failed/non-200 requests, including reuse of an existing cache entry when appropriate. A location may not resolve or a date may fall outside the forecast window; display a missing-data state instead of an invented forecast.

### BigDataCloud — reverse geocoding

**Method:** GET  
**Endpoint:** `https://api.bigdatacloud.net/data/reverse-geocode-client`

`current_city_and_country.dart` uses device location to resolve a city/country. The response fields used include `city` (falling back to `locality`) and `countryName`. Location permissions and a network connection affect availability.

### Google Calendar — read-only integration

`connect_google_pack_ready_calendars.dart` uses Google authorization and the calendar adapter to retrieve source lists and events. Requested OAuth scopes:

- `https://www.googleapis.com/auth/calendar.events.readonly`
- `https://www.googleapis.com/auth/calendar.calendarlist.readonly`

These are read-only scopes, not authority to modify Google Calendar events. Store application-specific packing associations separately in Firestore. Verify OAuth configuration and account consent for each environment.

### Anthropic — server-side AI

**Method:** POST  
**Endpoint:** `https://api.anthropic.com/v1/messages`

The AI callables send JSON with a model identifier, messages, system instructions and structured tool definitions. The server reads the configured secret and validates the structured result. The orchestrator source specifies `claude-haiku-5-5`; verify actual provider model availability before deploying. The provider model and request configuration are implementation details, not a client API guarantee.

## JSON requests and responses

The following table lists the request and response schemas for each Firebase callable function. The [Firebase SDK](https://firebase.google.com/docs/functions/callable-reference) sends a POST request using `Content-Type: application/json` and the signed-in user's `Authorization: Bearer <Firebase ID token>` header. Requests are wrapped in `data`, and successful responses are returned in `result`. The schemas below describe the contents of those fields.

| Callable or operation | Request | Response |
| --- | --- | --- |
| `packReadyAiOrchestrator` | `PlanRequest` | `PlanResponse` |
| `packReadyAiTripDraft` | `DraftRequest` | `DraftResponse` |
| `packReadyAiTranscribe` | `VoiceRequest` | `TextResponse` |
| `demoEntitlements` | `DemoRequest` | `DemoResponse` |
| `packReadyEnsureConnectionTag` | `TagRequest` | `TagResponse` |
| `loadPackReadyAppleCalendars` (`list`) | `ListRequest` | `ListResponse` |
| `loadPackReadyAppleCalendars` (`add`) | `AddRequest` | `AddResponse` |
| `loadPackReadyAppleCalendars` (`events`) | `EventsRequest` | `EventsResponse` |
| `loadPackReadyAppleCalendars` (`disconnectPreview`) | `PreviewRequest` | `PreviewResponse` |
| `loadPackReadyAppleCalendars` (`disconnect`) | `DisconnectRequest` | `DisconnectResponse` |
| `addFcmToken` | `TokenRequest` | `TokenResponse` |

<details>
<summary>View JSON schemas and request details for callables and external APIs</summary>

Each request and response has a corresponding definition in the JSON schema below. For example, `#/$defs/EventsRequest` describes a request for Apple Calendar events. External providers may return additional fields.

The AI planner requires `prompt` and `today`. Stow also provides information about the user's activities, templates and calendars. The `workspaceContext` field indicates which operations the app supports and can include a previous request and clarification.

Recurring activities share a `repeatSeriesId`. Users can modify an entire series, individual dates or selected weekdays within a date range. Excluded dates take priority. Stow leaves events in external calendars unchanged.

The Trip Draft function can return up to 24 starter items for a new checklist or 40 when editing an existing checklist.

When sharing a checklist through `demoEntitlements`, the server verifies an accepted connection before saving the shared item.

Apple Calendar requests accept up to 12 feed IDs. When using a date range, the end date must be later than the start date. When using an anchor date, events are retrieved from 30 days before through 60 days after that date. Each unique feed is checked once. A missing saved feed returns no events and does not increase the failed count.

The `addFcmToken` function registers a device for push notifications. The user document path must match the signed-in user. The function returns a status message indicating whether registration succeeded, was rejected or was already completed.

Open-Meteo uses GET requests without an API key for location search and daily weather forecasts (dates, high and low temperatures and weather codes, including `past_days=7` where needed).

BigDataCloud uses GET requests with latitude and longitude rounded to three decimal places and `localityLanguage=en`. No API key is required.

Google Calendar requests use `Authorization: Bearer <OAuth access token>`. The calendar list request uses `minAccessRole=reader` and `maxResults=250`. Event requests use `timeMin`, `timeMax`, `maxResults=2500`, `singleEvents=true`, `showDeleted=false` and `orderBy=startTime`. Both requests support pagination using `nextPageToken`.

Anthropic requests use `content-type: application/json`, `anthropic-version: 2023-06-01` and an `x-api-key` stored as a server secret. The server processes the returned tool input before sending the resulting plan to Stow.

Groq requests use `Authorization: Bearer <GROQ_API_KEY>`. The multipart POST request includes a WAV audio file, the model and `response_format=json`. Stow reads the transcribed text from the response.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$defs": {
    "Strings": {"type":"array","items":{"type":"string"}},
    "Weekday": {"type":"integer","minimum":1,"maximum":7},
    "Date": {"type":"string","pattern":"^[0-9]{4}-[0-9]{2}-[0-9]{2}$"},
    "Prompt": {"type":"string","pattern":"\\S","maxLength":500},
    "PlanRequest": {"type":"object","required":["prompt","today"],"properties":{"prompt":{"$ref":"#/$defs/Prompt"},"today":{"$ref":"#/$defs/Date"},
      "calendars":{"type":"array","items":{"type":"object","properties":{"id":{"type":"string"},"provider":{"type":"string"},"name":{"type":"string"},
      "workspaceContext":{"type":"object","properties":{"scopedOperations":{"type":"boolean"},"draftExtraItems":{"type":"boolean"},
      "previousRequest":{"type":"string"},"clarification":{"type":"string"}}}}}},"calendarSeries":{"type":"array","items":{"type":"object",
      "properties":{"seriesId":{"type":"string"},"provider":{"type":"string"},"calendarId":{"type":"string"},"calendarName":{"type":"string"},
      "title":{"type":"string"},"weekdays":{"type":"array","items":{"$ref":"#/$defs/Weekday"}},"sampleDates":{"$ref":"#/$defs/Strings"}}}},
      "calendarEvents":{"type":"array","items":{"type":"object","properties":{"eventId":{"type":"string"},"seriesId":{"type":"string"},
      "provider":{"type":"string"},"calendarId":{"type":"string"},"calendarName":{"type":"string"},"title":{"type":"string"},"date":{"type":"string"},
      "endDate":{"type":"string"},"weekday":{"$ref":"#/$defs/Weekday"},"allDay":{"type":"boolean"},"startTime":{"$ref":"#/$defs/Time"},
      "endTime":{"$ref":"#/$defs/Time"},"location":{"type":"string"}}}},"activities":{"type":"array","items":{"type":"object",
      "properties":{"id":{"type":"string"},"tripName":{"type":"string"},"activity":{"type":"string"},"leaveDate":{"type":"string"},
      "endDate":{"type":"string"},"recurring":{"type":"boolean"},"items":{"$ref":"#/$defs/Strings"},"calendarSource":{"type":"string"},
      "calendarId":{"type":"string"},"calendarEventKey":{"type":"string"},"calendarEventId":{"type":"string"},"calendarEventTitle":{"type":"string"},
      "repeatSeriesId":{"type":"string"},"repeatOriginalDate":{"type":"string"},"repeatRule":{"type":"object"},"calendarWeekdays":{"type":"array",
      "items":{"$ref":"#/$defs/Weekday"}},"calendarExcludedDates":{"type":"array","items":{"$ref":"#/$defs/Date"}},"allDay":{"type":"boolean"},
      "startTime":{"$ref":"#/$defs/Time"},"endTime":{"$ref":"#/$defs/Time"},"location":{"type":"string"}}}},"templates":{"type":"array",
      "items":{"type":"object","properties":{"id":{"type":"string"},"name":{"type":"string"},"activity":{"type":"string"},
      "items":{"$ref":"#/$defs/Strings"}}}}}},
    "PlanResponse": {"type":"object","required":["summary","actions"],"properties":{"summary":{"type":"string"},"actions":{"type":"array",
      "items":{"$ref":"#/$defs/Action"},"maxItems":8},"plannedCount":{"type":"integer","minimum":0,"maximum":8},"partial":{"const":true},
      "status":{"const":"clarification"},"unresolved":{"const":["no_actions"]}},"if":{"anyOf":[{"required":["status"]},{"required":["partial"]},
      {"required":["unresolved"]}]},"then":{"properties":{"actions":{"maxItems":0},"plannedCount":{"const":0}}},
      "else":{"required":["plannedCount"]}},
    "PlanSchedule": {"type":"object","required":["endDate","startTime","endTime","weekdays","excludeHolidays"],
      "properties":{"endDate":{"anyOf":[{"$ref":"#/$defs/Date"},{"type":"null"}]},"startTime":{"anyOf":[{"$ref":"#/$defs/Time"},{"type":"null"}]},
      "endTime":{"anyOf":[{"$ref":"#/$defs/Time"},{"type":"null"}]},"weekdays":{"type":"array","items":{"$ref":"#/$defs/Weekday"},"uniqueItems":true},
      "excludeHolidays":{"type":"boolean"}}},
    "Action": {"oneOf":[{"type":"object","required":["type","label","activityIds"],"properties":{"type":{"const":"delete_activities"},
      "label":{"type":"string"},"activityIds":{"type":"array","items":{"type":"string"},"minItems":1}}},{"type":"object","required":["type","label",
      "templateIds"],"properties":{"type":{"const":"delete_templates"},"label":{"type":"string"},"templateIds":{"type":"array","items":{"type":"string"},
      "minItems":1}}},{"type":"object","required":["type","label","activityId","addItems","removeItems"],
      "properties":{"type":{"const":"edit_activity_items"},"label":{"type":"string"},"activityId":{"type":"string"},"addItems":{"type":"array",
      "items":{"type":"string"},"maxItems":16},"removeItems":{"type":"array","items":{"type":"string"},"maxItems":16}}},{"type":"object","required":["type",
      "label","templateId","addItems","removeItems"],"properties":{"type":{"const":"edit_template_items"},"label":{"type":"string"},
      "templateId":{"type":"string"},"addItems":{"type":"array","items":{"type":"string"},"maxItems":16},"removeItems":{"type":"array",
      "items":{"type":"string"},"maxItems":16}}},{"type":"object","required":["type","label","activityId","dates"],
      "properties":{"type":{"const":"exclude_calendar_dates"},"label":{"type":"string"},"activityId":{"type":"string"},"dates":{"type":"array",
      "items":{"$ref":"#/$defs/Date"},"maxItems":24,"uniqueItems":true,"minItems":1}}},{"type":"object","required":["type","label","draftPrompt","scope",
      "provider","calendarId","seriesId","eventTitleMatch","weekdays","dates","excludedDates","extraItems","eventId"],
      "properties":{"type":{"const":"draft_calendar_events"},"label":{"type":"string"},"draftPrompt":{"type":"string"},"scope":{"enum":["series","weekdays",
      "dates"]},"provider":{"type":"string"},"calendarId":{"type":"string"},"seriesId":{"type":"string"},"eventTitleMatch":{"type":"string"},
      "weekdays":{"type":"array","items":{"$ref":"#/$defs/Weekday"}},"dates":{"type":"array","items":{"$ref":"#/$defs/Date"},"maxItems":12,
      "uniqueItems":true},"excludedDates":{"type":"array","items":{"$ref":"#/$defs/Date"},"maxItems":24,"uniqueItems":true},"extraItems":{"type":"array",
      "items":{"type":"string"},"maxItems":10},"eventId":{"type":"string"}}},{"type":"object","required":["type","label","draftPrompt","date",
      "excludedDates","alsoSaveTemplate","title","schedule"],"properties":{"type":{"const":"draft_activity"},"label":{"type":"string"},
      "draftPrompt":{"type":"string"},"date":{"anyOf":[{"$ref":"#/$defs/Date"},{"type":"null"}]},"excludedDates":{"type":"array",
      "items":{"$ref":"#/$defs/Date"},"maxItems":24,"uniqueItems":true},"alsoSaveTemplate":{"type":"boolean"},"title":{"type":"string","maxLength":72},
      "extraItems":{"type":"array","items":{"type":"string"},"maxItems":40},"schedule":{"anyOf":[{"$ref":"#/$defs/PlanSchedule"},{"type":"null"}]}}},
      {"type":"object","required":["type","label","draftPrompt","activity","title"],"properties":{"type":{"const":"draft_template"},
      "label":{"type":"string"},"draftPrompt":{"type":"string"},"activity":{"type":"string"},"title":{"type":"string","maxLength":72},
      "extraItems":{"type":"array","items":{"type":"string"},"maxItems":40}}},{"type":"object","required":["type","label","activityId","scope",
      "excludedDates"],"properties":{"type":{"enum":["delete_activity_series","edit_activity_series"]},"label":{"type":"string"},
      "activityId":{"type":"string"},"scope":{"enum":["series","dates"]},"dates":{"type":"array","items":{"$ref":"#/$defs/Date"},"maxItems":24,
      "uniqueItems":true,"minItems":1},"date":{"$ref":"#/$defs/Date"},"schedule":{"$ref":"#/$defs/PlanSchedule"},"excludedDates":{"type":"array",
      "items":{"$ref":"#/$defs/Date"},"maxItems":24,"uniqueItems":true},"addItems":{"type":"array","items":{"type":"string"},"maxItems":16},
      "removeItems":{"type":"array","items":{"type":"string"},"maxItems":16}},"if":{"properties":{"type":{"const":"edit_activity_series"}}},
      "then":{"required":["addItems","removeItems"]},"oneOf":[{"properties":{"scope":{"const":"series"},"date":false,"dates":false,"schedule":false}},
      {"required":["dates"],"properties":{"scope":{"const":"dates"},"date":false,"schedule":false}},{"required":["date","schedule"],
      "properties":{"scope":{"const":"dates"},"dates":false,"schedule":{"properties":{"endDate":{"$ref":"#/$defs/Date"},"startTime":{"type":"null"},
      "endTime":{"type":"null"},"weekdays":{"minItems":1}}}}}]},{"type":"object","required":["type","label","activityId","dates","date","startTime",
      "endTime"],"properties":{"type":{"const":"reschedule_activity"},"label":{"type":"string"},"activityId":{"type":"string"},"dates":{"type":"array",
      "items":{"$ref":"#/$defs/Date"},"maxItems":24,"uniqueItems":true},"date":{"anyOf":[{"$ref":"#/$defs/Date"},{"type":"null"}]},
      "startTime":{"anyOf":[{"$ref":"#/$defs/Time"},{"type":"null"}]},"endTime":{"anyOf":[{"$ref":"#/$defs/Time"},{"type":"null"}]}},
      "anyOf":[{"properties":{"date":{"$ref":"#/$defs/Date"}}},{"properties":{"startTime":{"$ref":"#/$defs/Time"}}}]},{"type":"object","required":["type",
      "label","activityId","instruction"],"properties":{"type":{"const":"set_reminder"},"label":{"type":"string"},"activityId":{"type":"string"},
      "instruction":{"type":"string"}}}]},
    "Item": {"type":"object","properties":{"name":{"type":"string"},"detail":{"type":"string"},"category":{"type":"string"},
      "packed":{"type":"boolean"}}},
    "DraftRequest": {"type":"object","required":["prompt","today","sources"],"properties":{"prompt":{"$ref":"#/$defs/Prompt"},
      "today":{"$ref":"#/$defs/Date"},"sources":{"type":"array","items":{"type":"object","required":["id"],
      "properties":{"id":{"type":"string","minLength":1},"kind":{"type":"string"},"name":{"type":"string"},
      "activity":{"type":"string"},"location":{"type":"string"},"date":{"type":"string"},"items":{"$ref":"#/$defs/Strings"}}},
      "maxItems":42},"pickSourceItems":{"type":"boolean"},"savedTemplateCount":{"type":"integer"},"templateMode":{"type":"boolean"},
      "currentChecklist":{"anyOf":[{"type":"null"},{"type":"object","required":["items"],"properties":{"title":{"type":"string"},
      "items":{"type":"array","items":{"anyOf":[{"type":"string"},{"type":"object","required":["name"],
      "properties":{"name":{"type":"string"},"detail":{"type":"string"},"category":{"type":"string"}}}]},"maxItems":100}}}]}}},
    "DraftResponse": {"type":"object","required":["title","activityDate","repeatRule","sourceIds","starterItems","extras"],
      "properties":{"title":{"type":"string","minLength":1},"activityDate":{"anyOf":[{"$ref":"#/$defs/Date"},{"type":"null"}]},
      "repeatRule":{"anyOf":[{"type":"null"},{"$ref":"#/$defs/Repeat"}]},"sourceIds":{"type":"array","items":{"type":"string"},
      "maxItems":4},"starterItems":{"type":"array","items":{"type":"string"},"maxItems":40},"extras":{"type":"array",
      "items":{"type":"string"},"maxItems":3},"sourceItems":{"type":"array","items":{"type":"object",
      "required":["sourceId","itemName"],"properties":{"sourceId":{"type":"string"},"itemName":{"type":"string"}}},"maxItems":16}}},
    "Repeat": {"type":"object","required":["weekdays","startTime","endTime","startDate","endDate","excludeHolidays","dayExceptions"],
      "properties":{"weekdays":{"type":"array","items":{"$ref":"#/$defs/Weekday"},"minItems":1},"startTime":{"$ref":"#/$defs/Time"},
      "endTime":{"$ref":"#/$defs/Time"},"startDate":{"type":"string"},"endDate":{"type":"string"},
      "excludeHolidays":{"type":"boolean"},"dayExceptions":{"type":"array","items":{"anyOf":[{"type":"object",
      "required":["weekday","addItems","removeItems"],"properties":{"weekday":{"$ref":"#/$defs/Weekday"},
      "addItems":{"$ref":"#/$defs/Strings"},"removeItems":{"$ref":"#/$defs/Strings"}}},{"type":"object",
      "required":["date","addItems","removeItems"],"properties":{"date":{"type":"string"},"addItems":{"$ref":"#/$defs/Strings"},
      "removeItems":{"$ref":"#/$defs/Strings"}}}]}}}},
    "Time": {"type":"string","pattern":"^([01][0-9]|2[0-3]):[0-5][0-9]$"},
    "VoiceRequest": {"type":"object","required":["audio"],"properties":{"audio":{"type":"string","minLength":64,
      "contentEncoding":"base64","maxLength":7680060}}},
    "TextResponse": {"type":"object","required":["text"],"properties":{"text":{"type":"string"}}},
    "Template": {"type":"object","required":["name","items"],"properties":{"name":{"type":"string"},"activity":{"type":"string"},
      "starterName":{"type":"string"},"items":{"type":"array","items":{"$ref":"#/$defs/Item"}}}},
    "DemoRequest": {"oneOf":[{"type":"object","required":["operation","plan"],"properties":{"operation":{"const":"activate"},
      "plan":{"enum":["free","monthly","yearly"]}}},{"type":"object","required":["operation","enabled"],
      "properties":{"operation":{"const":"preference"},"enabled":{"type":"boolean"}}},{"type":"object",
      "required":["operation","payload"],"properties":{"operation":{"const":"template"},"payload":{"$ref":"#/$defs/Template"}}},
      {"type":"object","required":["operation","payload"],"properties":{"operation":{"const":"importTemplate"},
      "payload":{"type":"object","required":["id"],"properties":{"id":{"$ref":"#/$defs/DocId"}}}}},{"type":"object",
      "required":["operation","payload"],"properties":{"operation":{"const":"share"},"payload":{"type":"object",
      "required":["edge","kind","snapshot"],"properties":{"edge":{"$ref":"#/$defs/DocId"},"kind":{"enum":["activity","template"]},
      "snapshot":{"$ref":"#/$defs/Template"}}}}},{"type":"object","required":["operation","payload"],
      "properties":{"operation":{"const":"demoShare"},"payload":{"type":"object","required":["recipient"],
      "properties":{"recipient":{"enum":["demo:maya","demo:jordan","demo:avery","demo:casey"]}}}}}]},
    "DocId": {"type":"string","pattern":"^[^/]+$"},
    "DemoResponse": {"const":true},
    "TagRequest": {"type":"object","properties":{"fallbackName":{"type":"string"}}},
    "TagResponse": {"type":"object","required":["tag"],"properties":{"tag":{"type":"string",
      "pattern":"^[^#/\\u0000-\\u001f\\u007f]{1,80}#[0-9]{4}$"}}},
    "TokenRequest": {"type":"object","required":["userDocPath","fcmToken","deviceType"],"properties":{"userDocPath":{"type":"string",
      "pattern":"^users/[^/]+$"},"fcmToken":{"type":"string","minLength":1},"deviceType":{"enum":["iOS","Android"]}}},
    "TokenResponse": {"type":"string"},
    "AppleId": {"type":"string","pattern":"^[0-9a-f]{24}$"},
    "AppleSource": {"type":"object","required":["id","provider","name","color"],"properties":{"id":{"$ref":"#/$defs/AppleId"},
      "provider":{"const":"apple"},"name":{"type":"string"},"color":{"type":"string"}}},
    "ListRequest": {"type":"object","required":["operation"],"properties":{"operation":{"const":"list"}}},
    "ListResponse": {"type":"object","required":["sources"],"properties":{"sources":{"type":"array",
      "items":{"$ref":"#/$defs/AppleSource"},"maxItems":12}}},
    "AddRequest": {"type":"object","required":["operation","link"],"properties":{"operation":{"const":"add"},"link":{"type":"string",
      "minLength":1,"maxLength":2048},"name":{"type":"string"},"color":{"type":"string"}}},
    "AddResponse": {"type":"object","required":["source"],"properties":{"source":{"$ref":"#/$defs/AppleSource"}}},
    "EventsRequest": {"type":"object","required":["operation","ids"],"properties":{"operation":{"const":"events"},
      "ids":{"type":"array","items":{"$ref":"#/$defs/AppleId"},"maxItems":12},"from":{"type":"string","minLength":1},
      "to":{"type":"string","minLength":1},"anchor":{"type":"string"}},"anyOf":[{"required":["from","to"]},{"required":["anchor"],
      "properties":{"anchor":{"type":"string","minLength":1}}}]},
    "EventsResponse": {"type":"object","required":["events","failed"],"properties":{"events":{"type":"array",
      "items":{"$ref":"#/$defs/AppleEvent"}},"failed":{"type":"integer","minimum":0,"maximum":12}}},
    "AppleEvent": {"type":"object",
      "required":["id","provider","calendarId","calendarName","title","start","end","location","notes","allDay","seriesId"],
      "properties":{"id":{"type":"string"},"provider":{"const":"apple"},"calendarId":{"$ref":"#/$defs/AppleId"},
      "calendarName":{"type":"string"},"title":{"type":"string"},"start":{"type":"string"},"end":{"type":"string"},
      "location":{"type":"string"},"notes":{"type":"string"},"allDay":{"type":"boolean"},"seriesId":{"type":"string"}}},
    "Selection": {"type":"array","items":{"anyOf":[{"type":"object","required":["provider","id"],
      "properties":{"provider":{"const":"apple"},"id":{"$ref":"#/$defs/AppleId"}}},{"type":"object","required":["provider","id"],
      "properties":{"provider":{"const":"google"},"id":{"type":"string","minLength":1}}},{"type":"object",
      "required":["provider","id"],"properties":{"provider":{"const":"demo"},"id":{"const":"demo"}}}]},"minItems":1},
    "PreviewRequest": {"type":"object","required":["operation","sources"],"properties":{"operation":{"const":"disconnectPreview"},
      "sources":{"$ref":"#/$defs/Selection"}}},
    "PreviewResponse": {"type":"object","required":["count"],"properties":{"count":{"type":"integer","minimum":0}}},
    "DisconnectRequest": {"type":"object","required":["operation","sources","disposition"],
      "properties":{"operation":{"const":"disconnect"},"sources":{"$ref":"#/$defs/Selection"},
      "disposition":{"enum":["keep","remove"]}},"if":{"properties":{"sources":{"contains":{"type":"object",
      "required":["provider","id"],"properties":{"provider":{"const":"demo"},"id":{"const":"demo"}}}}}},
      "then":{"properties":{"disposition":{"const":"keep"}}}},
    "DisconnectResponse": {"type":"object","required":["disconnected"],"properties":{"disconnected":{"const":true}}},
    "Geocoding": {"type":"object","properties":{"results":{"type":"array","items":{"type":"object",
      "required":["latitude","longitude"],"properties":{"latitude":{"type":"number"},"longitude":{"type":"number"},
      "name":{"type":"string"},"admin1":{"type":"string"},"country":{"type":"string"},"country_code":{"type":"string"}}}}}},
    "Values": {"type":"array","items":{"type":["number","null"]}},
    "Forecast": {"type":"object","required":["daily"],"properties":{"daily":{"type":"object","required":["time"],
      "properties":{"time":{"$ref":"#/$defs/Strings"},"temperature_2m_max":{"$ref":"#/$defs/Values"},
      "temperature_2m_min":{"$ref":"#/$defs/Values"},"weather_code":{"$ref":"#/$defs/Values"},
      "wind_speed_10m_max":{"$ref":"#/$defs/Values"}}},"hourly":{"type":"object","required":["time"],
      "properties":{"time":{"$ref":"#/$defs/Strings"},"temperature_2m":{"$ref":"#/$defs/Values"},
      "weather_code":{"$ref":"#/$defs/Values"},"wind_speed_10m":{"$ref":"#/$defs/Values"}}}}},
    "City": {"type":"object","required":["countryName"],"properties":{"city":{"type":"string"},"locality":{"type":"string"},
      "countryName":{"type":"string"}},"anyOf":[{"required":["city"]},{"required":["locality"]}]},
    "GoogleCalendars": {"type":"object","properties":{"items":{"type":"array","items":{"type":"object","required":["id"],
      "properties":{"id":{"type":"string"},"summary":{"type":"string"},"summaryOverride":{"type":"string"},
      "backgroundColor":{"type":"string"},"accessRole":{"type":"string"},"selected":{"type":"boolean"},"primary":{"type":"boolean"},
      "hidden":{"type":"boolean"},"deleted":{"type":"boolean"}}}},"nextPageToken":{"type":"string"}}},
    "GoogleTime": {"type":"object","properties":{"date":{"type":"string"},"dateTime":{"type":"string"}},
      "anyOf":[{"required":["date"]},{"required":["dateTime"]}]},
    "GoogleEvents": {"type":"object","properties":{"items":{"type":"array","items":{"type":"object","required":["id","start","end"],
      "properties":{"id":{"type":"string"},"status":{"type":"string"},"summary":{"type":"string"},"location":{"type":"string"},
      "description":{"type":"string"},"recurringEventId":{"type":"string"},"start":{"$ref":"#/$defs/GoogleTime"},
      "end":{"$ref":"#/$defs/GoogleTime"}}}},"nextPageToken":{"type":"string"}}},
    "ToolName": {"enum":["submit_trip_draft","submit_orchestrator_plan"]},
    "MessagesRequest": {"type":"object","required":["model","max_tokens","system","messages","tools","tool_choice"],
      "properties":{"model":{"const":"claude-haiku-5-5"},"max_tokens":{"const":4096},"system":{"type":"string"},
      "messages":{"type":"array","items":{"type":"object","required":["role","content"],"properties":{"role":{"const":"user"},
      "content":{"type":"string"}}},"minItems":1,"maxItems":1},"tools":{"type":"array","items":{"type":"object",
      "required":["name","description","input_schema"],"properties":{"name":{"$ref":"#/$defs/ToolName"},
      "description":{"type":"string"},"strict":{"const":true},"input_schema":{"type":"object"}}},"minItems":1,"maxItems":1},
      "tool_choice":{"type":"object","required":["type","name","disable_parallel_tool_use"],"properties":{"type":{"const":"tool"},
      "name":{"$ref":"#/$defs/ToolName"},"disable_parallel_tool_use":{"const":true}}}}},
    "PlannerOperation": {"enum":["delete_activities","delete_templates","edit_activity_items","edit_template_items","exclude_calendar_dates",
      "draft_calendar_events","draft_activity","draft_template","delete_activity_series","edit_activity_series","reschedule_activity",
      "set_reminder"]},
    "MessagesResponse": {"type":"object","required":["stop_reason","content"],"properties":{"stop_reason":{"const":"tool_use"},
      "content":{"type":"array","contains":{"oneOf":[{"type":"object","required":["type","name","input"],"properties":{"type":{"const":"tool_use"},
      "name":{"const":"submit_orchestrator_plan"},"input":{"type":"object","required":["templateTargets","clarification","requestedOperations","summary",
      "actions"],"properties":{"templateTargets":{"type":"array","items":{"type":"object","required":["templateId","intent","reusableRoleQuote"],
      "properties":{"templateId":{"type":"string"},"intent":{"enum":["keep","source","edit_items","delete"]},"reusableRoleQuote":{"type":"string"}}}},
      "clarification":{"type":"boolean"},"requestedOperations":{"type":"array","items":{"$ref":"#/$defs/PlannerOperation"}},"summary":{"type":"string"},
      "actions":{"type":"array","items":{"type":"object","required":["type","label"],"properties":{"type":{"$ref":"#/$defs/PlannerOperation"},
      "label":{"type":"string"}}}}}}}},{"type":"object","required":["type","name","input"],"properties":{"type":{"const":"tool_use"},
      "name":{"const":"submit_trip_draft"},"input":{"type":"object","required":["title","sourceIds","starterItems","extras","activityDate","repeatRule"],
      "properties":{"title":{"type":"string","minLength":1},"sourceIds":{"$ref":"#/$defs/Strings"},"starterItems":{"$ref":"#/$defs/Strings"},
      "extras":{"$ref":"#/$defs/Strings"},"activityDate":{"anyOf":[{"type":"null"},{"type":"string"}]},"repeatRule":{"anyOf":[{"type":"null"},
      {"$ref":"#/$defs/Repeat"}]},"sourceItems":{"type":"array","items":{"type":"object","required":["sourceId","itemName"],
      "properties":{"sourceId":{"type":"string"},"itemName":{"type":"string"}}}}}}}}]}}}}
  }
}
```

</details>

## Error handling

| Error code / condition | Expected client response |
|---|---|
| `unauthenticated` | Ask user to sign in |
| `permission-denied` | Check entitlement, ownership or security rules |
| `failed-precondition` | Check settings, plan limits or required backend configuration |
| `invalid-argument` | Validate prompt, dates, audio and payload structure |
| `unavailable` | Report temporary failure; allow retry or manual alternative |
| HTTP non-200, timeout or empty location result | Handle missing weather/calendar data without assuming success |

**Sources:** [Callable exports](https://github.com/jacob-keith/packready/blob/62ebc76577b439448b1393ba348f88991a1b953c/firebase/custom_cloud_functions/index.js) · [Custom Cloud Functions](https://github.com/jacob-keith/packready/tree/62ebc76577b439448b1393ba348f88991a1b953c/firebase/custom_cloud_functions) · [Dart integration actions](https://github.com/jacob-keith/packready/tree/62ebc76577b439448b1393ba348f88991a1b953c/lib/custom_code/actions) · [Generated API calls](https://github.com/jacob-keith/packready/blob/62ebc76577b439448b1393ba348f88991a1b953c/lib/backend/api_requests/api_calls.dart)
