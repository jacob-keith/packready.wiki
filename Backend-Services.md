# Backend Services

[Home](Home) · [Architecture](Architecture) · [Database Schema](Database-Schema) · [API Documentation](API-Documentation)

## Firebase service inventory

| Service | Role in Stow | Source evidence |
|---|---|---|
| Authentication | Identity, sign-in and user-specific access | `lib/auth/`, Firebase auth manager, Google sign-in action |
| Cloud Firestore | Profiles, packing lists, templates, connections and application metadata | `lib/backend/schema/`, Firestore actions and functions |
| Cloud Functions | AI, demonstration entitlements, calendar feeds, connection tags, push services | `firebase/custom_cloud_functions/`, `firebase/functions/` |
| Cloud Storage | Application upload support, including profile media workflows | `lib/backend/firebase_storage/`, `firebase/storage.rules` |
| Cloud Messaging | FCM registration and push notification processing | `lib/backend/push_notifications/`, `firebase/functions/index.js` |
| Analytics | Authentication, screen and packing metrics | `lib/backend/firebase_analytics/`, `begin_packing_visit.dart` |
| Remote Config | Configurable appearance and category grouping | `lib/flutter_flow/firebase_remote_config_util.dart` and action/widget call sites |
| Test Lab | Cloud device testing and Robo exploration | Project testing workflow; live results must be supplied separately |

The inspected Firebase client configuration points to `packready-df249`. This documentation intentionally omits keys, account credentials and private service information. Deployment state is not established by the source alone.

See [Metrics](Metrics) for how we collect data and evaluate our proposed A/B tests.

Stow uses Firebase Remote Config to change certain features without requiring an app update. All three parameters default to `false`, and the app checks for updated values at startup with a one-hour minimum fetch interval. In our proposed A/B tests, Firebase would assign some users to the `true` group and compare their Analytics events with those of the `false` control group.

`group_by_category` groups packing lists containing at least 10 items into collapsible categories. Keep grouping enabled if users begin packing sooner and check more items per visit. Otherwise, return to the original layout.

`color_change` changes the color of the Login, Sign Up, Submit, Skip for now and Save Changes buttons. Keep the alternate color enabled if sign-up and profile setup completion improve. Otherwise, set it back to `false`.

`show_bottom_nav` is currently defined as `false` but isn't connected to the navigation system. Keep it `false` until navigation switching is implemented in code.

## Authentication and authorization

Stow supports email and password or Google sign-in. Firebase Authentication supplies the current user UID. User-owned document paths use that UID; navigation guards improve the UI experience but do not enforce database authorization. Firestore and Storage security rules protect direct client operations. Callable functions using the Admin SDK bypass client rules and therefore must perform their own authorization, input validation and ownership checks.

Stow checks for an active demo plan (`monthly` or `yearly` with a future `subscriptionExpiresAt`) and `aiSuggestionsEnabled == true` before sending an AI request, and the AI Cloud Functions verify Firebase Authentication. Connection and entitlement functions implement operation-specific validation. Because user documents currently allow broad owner writes in the supplied live rules, entitlement fields are not independently protected against direct client modification. Demo plan controls are not suitable as the only protection for a paid commercial service.

## Cloud Functions organization

`firebase/firebase.json` declares two function codebases:

| Codebase | Source directory | Responsibility |
|---|---|---|
| `custom_cloud_functions` | `firebase/custom_cloud_functions/` | Stow-specific callable functions |
| `functions` | `firebase/functions/` | Generated Firebase support functions |

The custom codebase declares Node.js 22, `firebase-admin`, `firebase-functions` and `node-ical` in `package.json`. Its `index.js` initializes the Admin app and exports the six Stow-specific functions.

### Stow custom functions

| Function | Server responsibility |
|---|---|
| `packReadyAiOrchestrator` | Validate and sanitize an AI-generated app-wide action plan |
| `packReadyAiTripDraft` | Generate and normalize packing/template drafts |
| `packReadyAiTranscribe` | Validate recorded audio and request provider transcription |
| `demoEntitlements` | Enforce selected demo plan, template and sharing operations via transactions |
| `packReadyEnsureConnectionTag` | Reserve/retrieve a unique user connection tag |
| `loadPackReadyAppleCalendars` | Manage authorized user's calendar feed configuration and parse events |

See [API Documentation](API-Documentation) for payloads and error conditions.

### Generated functions

| Function | Responsibility |
|---|---|
| `addFcmToken` | Register a device token for notifications |
| `sendPushNotificationsTrigger` | Process general push notification records |
| `sendUserPushNotificationsTrigger` | Process user-targeted push notifications |
| `sendScheduledPushNotifications` | Scheduled processing of due push notifications (source interval: one minute) |
| `onUserDeleted` | Delete the corresponding `users/{uid}` document on auth deletion |

Deleting a Firestore parent document does not automatically delete its subcollections. Verify the full account-deletion/data retention workflow before promising complete deletion of user-owned data.

## Security rules: source versus live environment

**Important release note (December 16, 2026):** The exported `firebase/firestore.rules` in the inspected commit differs from the production rules supplied by the project team. Do not deploy the exported rules blindly.

| Collection | Exported rule behavior for ordinary authenticated client | Team-supplied live rule behavior |
|---|---|---|
| `users/{uid}` | No matching allow rule; denied | Owner read/write/create/delete |
| `users/{uid}/packingLists/{id}` | Owner access | Owner access |
| `users/{uid}/checklistTemplates/{id}` | No matching allow rule; denied | Owner access |
| `subscriptions/{id}` | Owner read based on `uid`; writes denied | No specific allow rule; denied |
| `connections`, `connection_handles`, `shared_items` | No matching allow rule; denied | No specific allow rule; denied |
| `ff_user_push_notifications/{id}` | Restricted sender-based creation; other access denied | No specific ordinary-user allow rule |

The supplied live rules additionally include a broad FlutterFlow service-account email exception and a default-deny fallback. Overlapping Firestore rules are ORed; a deny-all match does not cancel an applicable allow. Review the integration exception and least-privilege access before a commercial launch. This table is a comparison of provided rules text and checked-in source, not a live console inspection.

Deployment of the exported rules could break authentication-linked profile setup, templates, plan activation and AI settings. Some sharing/reminder client operations may also require correctly scoped rules or server mediation. Avoid fixing permission errors by granting unrestricted access; test the intended UID, document path and operation.

### Storage rules

The checked-in Storage rules grant public reads to paths under `users/{userId}/...` and owner writes, with a default-deny rule for other paths. Verify whether those files are intentionally public before storing sensitive media there. The live Storage rules were not inspected.

## Secrets and integration configuration

- The AI planning functions bind `ANTHROPIC_API_KEY` as a server secret.
- Voice transcription reads `GROQ_API_KEY` from the server environment.
- Google Calendar uses read-only OAuth authorization; review client setup and consent.
- Apple calendar feed URLs should remain server-side and user scoped.
- Firebase client identifiers are not substitutes for authorization rules. Never store service-account credentials, private provider tokens, test passwords or private feed links in the repository.

## Deployment and verification workflow

The project maintains Development and Production environment configurations. The inspected export identifies itself as Production. Source control integration, web publication and backend deployment are separate activities; check automation and target configuration before assuming they are independent in a particular environment.

### Before releasing a web build

1. Verify the FlutterFlow Production environment targets the intended Firebase project.
2. Run the latest build against the intended backend using a dedicated test account.
3. Compare the checked-in and published Firestore/Storage rules; retain the known-working production rules until a reviewed change is tested.
4. Verify required callable functions and server configuration in the Firebase console. In particular, check `demoEntitlements` and the three AI functions.
5. Review callable errors, Firestore permissions and build logs before publishing.
6. Publish the web build only after the relevant tests pass; do not redeploy rules or functions solely because a GitHub merge was completed.

### Backend smoke tests

| Test | Expected outcome | Service |
|---|---|---|
| Register/sign in with test account | Authenticated session and correct user profile | Auth + Firestore |
| Save profile preferences | Owner record updates and survives refresh | Firestore |
| Create/reopen packing list | Saved list and packed states persist | Firestore |
| Create/retrieve template | Callable/write succeeds within demo limit; visible to owner | Functions + Firestore |
| Activate demo Premium and enable AI | User entitlement and preference are reflected | Firestore/Functions |
| Generate AI plan / checklist | Valid response or explicit recoverable error | AI callables |
| Check weather for known location | Valid forecast when within supported window; graceful missing state otherwise | External HTTP APIs |
| Create reminder | Stored reminder; delivery tested separately on supported platform | Firestore + notification functions |
| Test connection and sharing | Authorized sharing works; unauthorized access denied | Firestore + callables |
| Open Help Center | Help topics and FAQ controls load | Client UI |

Record actual result, build identifier, environment, timestamp and evidence. Use the Firebase console's Rules Playground or an emulator to verify owner/non-owner/unauthenticated cases without publishing unreviewed rules. Review Cloud Functions logs for backend errors, browser console for permission/network errors, and Test Lab reports for runtime device evidence.

## Known limitations and maintenance priorities

- The exported Firestore rules are not the supplied production rules; reconcile them only through a reviewed change.
- Demo entitlements are not a commercial billing integration; restrict demo access and protect entitlement fields before real monetization.
- Verify functions, provider configuration and any platform-specific permissions (including microphone and notifications) in the target environment.
- Repository inspection cannot establish live deployment status, full runtime coverage, successful notification delivery or a completed security audit.

## Source references

- [`firebase/firebase.json`](https://github.com/jacob-keith/packready/blob/62ebc76577b439448b1393ba348f88991a1b953c/firebase/firebase.json)
- [`firebase/firestore.rules`](https://github.com/jacob-keith/packready/blob/62ebc76577b439448b1393ba348f88991a1b953c/firebase/firestore.rules)
- [`firebase/storage.rules`](https://github.com/jacob-keith/packready/blob/62ebc76577b439448b1393ba348f88991a1b953c/firebase/storage.rules)
- [Custom function exports](https://github.com/jacob-keith/packready/blob/62ebc76577b439448b1393ba348f88991a1b953c/firebase/custom_cloud_functions/index.js)
- [Generated functions](https://github.com/jacob-keith/packready/blob/62ebc76577b439448b1393ba348f88991a1b953c/firebase/functions/index.js)
