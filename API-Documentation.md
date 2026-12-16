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

The combined JSON snapshot is limited to 250,000 UTF-8 bytes. The server validates the input, checks entitlement and AI opt-in, asks the provider for structured actions, and sanitizes returned action identifiers against the supplied snapshot.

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

Response: a sanitized object containing `summary` and `actions`. Action types represented in the server's planner include `draft_activity`, `draft_template`, `draft_calendar_events`, `edit_activity_items`, `edit_template_items`, `delete_activities`, `delete_templates` and `exclude_calendar_dates`. Client-side workspace logic handles the resulting actions. Do not assume that a generated plan is already applied to Firestore.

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
| `share` | `payload.edge`, `kind`, `snapshot` | Validate accepted connection and create shared content |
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
| `events` | `ids` array; optional `from`/`to` or `anchor` date input | Retrieve and normalize calendar events |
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
