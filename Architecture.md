# Architecture

[Home](Home) · [UX Flow](UX-Flow) · [Database Schema](Database-Schema) · [Backend Services](Backend-Services)

## System overview

Stow uses a Flutter client generated and maintained through FlutterFlow, with custom Dart actions for domain logic and Firebase services for persistence, identity and server-side processing. The client communicates directly with Firestore where authorized, calls Firebase callable functions for selected protected operations and AI, and uses external calendar and weather integrations.

```mermaid
flowchart TD
    U[User] --> UI[Flutter screens and components]
    UI --> STATE[FFAppState and screen models]
    UI --> ACTIONS[Custom Dart actions]
    UI --> AUTH[Firebase Authentication]
    ACTIONS --> DB[(Cloud Firestore)]
    ACTIONS --> CF[Callable Cloud Functions]
    ACTIONS --> WX[Open-Meteo and reverse geocoding]
    ACTIONS --> GC[Google Calendar API]
    CF --> DB
    CF --> AI[Anthropic API]
    CF --> STT[Groq transcription API]
    CF --> ICAL[Apple calendar feeds]
    UI --> STORAGE[Firebase Storage]
    UI --> ANALYTICS[Firebase Analytics and Remote Config]
    DB --> PUSH[Notification functions / FCM]
```

The diagram shows the principal paths found in source; it is not an exhaustive network map or an assertion that every service is deployed.

## Layers and responsibilities

| Layer | Responsibilities | Key source locations |
|---|---|---|
| Presentation | Screens, forms, navigation and reusable components | `lib/main_screens/`, `lib/activities_&_packing/`, `lib/help_screens/`, `lib/components/` |
| Application state | Persisted preferences and transient screen/domain state | `lib/app_state.dart`, screen `*_model.dart` files |
| Domain logic | List persistence, packing progress, weather, calendar adapters, AI planning, reminders and sharing | `lib/custom_code/actions/`, `lib/custom_code/functions/` |
| Data models | Typed Firestore records and serializable nested structures | `lib/backend/schema/`, `lib/backend/schema/structs/` |
| Integration | Firebase SDK, auth, callable services, analytics, storage, push notifications | `lib/auth/`, `lib/backend/` |
| Server | Callable functions and generated notification functions | `firebase/custom_cloud_functions/`, `firebase/functions/` |
| Platform | Native Android/iOS and web runners, application assets | `android/`, `ios/`, `web/`, `assets/` |

## Application startup and state

`lib/main.dart` initializes environment values, Firebase, theme, persisted app state and Firebase Remote Config before presenting the application. `FFAppState` is a `ChangeNotifier`; it stores cross-screen state and persists selected preferences, including `weatherIntegrationEnabled`, using shared preferences. Screen models retain UI-specific state. Firestore is the source of truth for saved user and packing records; local UI state is not a substitute for persisted data.

`lib/flutter_flow/nav/nav.dart` registers the GoRouter routes and controls authentication requirements. See [UX Flow](UX-Flow) for the screen-level design.

## Packing list data flow

```mermaid
sequenceDiagram
    actor U as User
    participant UI as Activity / checklist screen
    participant A as Dart custom action
    participant F as Firestore
    U->>UI: Create or edit a list
    UI->>A: Submit trip details and items
    A->>F: Write user-owned packingLists record
    F-->>A: Write result
    A-->>UI: Return reference or outcome
    UI->>F: Subscribe to relevant records
    F-->>UI: Snapshot updates
    U->>UI: Check an item
    UI->>A: Update packed state
    A->>F: Persist change
```

Relevant actions include `save_packing_list.dart`, `set_packing_item_packed.dart`, `watch_home_timeline.dart` and `watch_history.dart`. Packing items are embedded structures; completion is computed from item states during list creation. Custom calendar and reminder metadata extends the generated record fields.

## AI planning data flow

The app-wide AI workspace assembles relevant calendar/activity/template context, then calls the AI orchestrator. The server checks authentication, active demo entitlement and the AI Suggestions setting, validates the input, calls Anthropic, and sanitizes the resulting plan. The specialized trip-draft function produces checklist or template drafts. Client-side custom actions handle the workspace and related application mutations; the model response itself is not a direct database write by the external AI provider.

```mermaid
flowchart LR
    P[Prompt or voice text] --> W[AI workspace]
    W --> O[AI orchestrator]
    O --> E[Entitlement and input validation]
    E --> L[Anthropic messages API]
    L --> S[Sanitized plan]
    S --> W
    W --> D[Trip draft / application actions]
    D --> F[(Firestore)]
```

See [API Documentation](API-Documentation) for exact callable fields and limits.

## Development environments and version control

- `main` is the integration baseline; `flutterflow` receives generated source exports.
- `lib/environment_values.dart` reads `assets/environment_values/environment.json`; the inspected export sets `currentEnvironment = 'Production'` and exposes `developmentnotice` and `showDiagnostics`.
- Development and Production are configured separately in FlutterFlow. Verify the selected target project before testing or deploying; the inspected production Firebase project is `packready-df249`.
- A GitHub merge does not by itself prove that Firebase functions, security rules or the web app have been deployed. Verify hosting configuration and any external automation separately.
- Keep original internal identifiers unless intentionally migrating package IDs, OAuth configuration and backend resources.

## Reliability and maintenance

Handle network errors, unavailable forecasts, expired entitlements and missing permissions explicitly. Reuse existing watcher/action paths rather than adding parallel data mutations. Generated files can be overwritten during subsequent FlutterFlow exports, so make durable application changes in the appropriate FlutterFlow/custom-code source and preserve non-generated documentation in version control.

## Source references

- [`lib/main.dart`](https://github.com/jacob-keith/packready/blob/62ebc76577b439448b1393ba348f88991a1b953c/lib/main.dart)
- [`lib/app_state.dart`](https://github.com/jacob-keith/packready/blob/62ebc76577b439448b1393ba348f88991a1b953c/lib/app_state.dart)
- [`lib/custom_code/actions`](https://github.com/jacob-keith/packready/tree/62ebc76577b439448b1393ba348f88991a1b953c/lib/custom_code/actions)
- [`firebase/firebase.json`](https://github.com/jacob-keith/packready/blob/62ebc76577b439448b1393ba348f88991a1b953c/firebase/firebase.json)
