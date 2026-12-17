# UX Flow

[Home](Home) · [Architecture](Architecture) · [Database Schema](Database-Schema)

## Navigation map

Stow's primary bottom navigation exposes Home, Create, Reminders, Calendar, AI and Connections. Home also exposes Activities, History and Templates, and provides access to profile/settings. The following is a conceptual screen map derived from the inspected route registry and app screenshots, not a pixel-level reproduction of every transition.

```mermaid
flowchart TD
    START[Launch] --> AUTH{Authenticated?}
    AUTH -->|No| LOGIN[Login / Sign up]
    LOGIN --> SETUP[Profile setup for new users]
    SETUP --> HOME[Home dashboard]
    AUTH -->|Yes| HOME
    HOME --> CREATE[Create activity / packing list]
    CREATE --> EDIT[Activity or template editor]
    EDIT --> CHECK[Checklist / packing list]
    HOME --> ACTIVITIES[Activities and templates]
    ACTIVITIES --> EDIT
    HOME --> HISTORY[History]
    HISTORY --> CHECK
    HOME --> REMINDERS[Reminders]
    HOME --> CAL[Calendar]
    HOME --> AI[Stow AI]
    AI --> CONFIRM[AI confirmation / review]
    CONFIRM -->|Apply Changes| AI
    HOME --> CONNECT[Connections]
    HOME --> SETTINGS[Profile and settings]
    SETTINGS --> PLANS[Demo subscription plans]
    SETTINGS --> HELP[Help Center]
    HELP --> GUIDES[Getting started / packing lists / smart features / history]
```

Most application routes explicitly require authentication in `lib/flutter_flow/nav/nav.dart`. Login, sign-up, test page and help routes in the inspected registry do not declare that requirement. Do not infer backend access from route visibility; Firestore and callable functions enforce their own authorization.

## Principal screens

| Screen / group | User goal | Flutter widget |
|---|---|---|
| Login and signup | Authenticate or create an account | `LoginWidget`, `SignupWidget` |
| Profile setup | Establish user details and preferences | `ProfileSetupInfoWidget` |
| Home | Review timeline, weather and packing status | `MainscreenWidget` |
| Activities and templates | Browse or manage reusable content | `ActivitiesWidget`, `MyActivitiesWidget`, `TemplatesWidget` |
| Editing | Create or customize items and schedules | `ActivityEditorWidget`, `TemplateEditorWidget` |
| Packing | Check off items and review a saved list | `PackingListWidget`, `ChecklistRunWidget` |
| History | Browse saved trips, filter by activity and view totals | `HistoryPageWidget` |
| Calendar | View activities and connected calendar information | `CalendarWidget` |
| Reminders | Manage alerts and suggested reminders | `RemindersPageWidget` |
| Stow AI | Submit natural-language planning requests | `PackReadyAiWidget`, `PackReadyAiConfirmationWidget` |
| Connections | Manage connection tags, requests and shared content | `ConnectionsWidget` |
| Profile and settings | Update profile, preferences and demo plan | `ProfileWidget`, `EditpageWidget`, `SettingsWidget`, `SubscriptionPlansWidget` |
| Help | Browse topics and FAQs | `HelpPageWidget` and four topic-specific help widgets |

## Golden path: manual packing

1. Authenticate and complete profile setup if required.
2. Open Create or choose a reusable activity template.
3. Set the activity/trip name, date and relevant details; add or adjust items.
4. Save the packing list. The list is associated with the signed-in user.
5. Open the list from Home, activities or History and check off individual items.
6. Verify the packing status updates and remains correct after navigating away and reopening.

Acceptance evidence should include the saved list, item state and history entry, rather than merely reaching a screen.

## Golden path: AI-assisted planning

1. Sign in, activate the appropriate demo Premium plan and enable AI Suggestions in Settings.
2. Open Stow AI and submit a specific prompt, such as a request to prepare for a camping trip.
3. Review the generated plan or checklist draft and any relevant schedule information.
4. Tap Apply Changes to save your changes and return to Stow AI. Your request will appear under Recent Requests.
5. Go back to Home and open Activities or Templates to find your saved list or template.

The AI flow depends on callable deployment, provider availability and entitlement state. Manual packing remains an alternative. Do not treat generated content as automatically correct.

## Supporting user journeys

| Journey | Expected workflow |
|---|---|
| Schedule an activity | Open Calendar or Create, select date/time, save the activity, verify the timeline |
| Set a reminder | Open Reminders, choose New or a suggested activity, configure timing and verify the alert record |
| Review history | Open History, select a category or saved trip, inspect packed state and totals |
| Manage settings | Open Settings, adjust weather or AI preferences, leave and reopen to verify persistence |
| Share supported content | Open Packing List, My Activities or Templates, select Share and choose a recipient. The recipient opens Connections to view the shared content. |
| Find help | Open Settings → Help Center, select a topic or expand an FAQ |

## Screen references

| Home | Calendar | Help Center |
|---|---|---|
| <img src="https://raw.githubusercontent.com/jacob-keith/packready/62ebc76577b439448b1393ba348f88991a1b953c/docs/res/images/home.jpg" width="210" alt="Home"> | <img src="https://raw.githubusercontent.com/jacob-keith/packready/62ebc76577b439448b1393ba348f88991a1b953c/docs/res/images/calendar.jpg" width="210" alt="Calendar"> | <img src="https://raw.githubusercontent.com/jacob-keith/packready/62ebc76577b439448b1393ba348f88991a1b953c/docs/res/images/help-center.jpg" width="210" alt="Help Center"> |

| Create packing list | Stow AI | Confirm AI plan |
|---|---|---|
| <a href="https://raw.githubusercontent.com/wiki/jacob-keith/packready/Create.png"><img src="https://raw.githubusercontent.com/wiki/jacob-keith/packready/Create.png" width="210" alt="Create packing list"></a> | <a href="https://raw.githubusercontent.com/wiki/jacob-keith/packready/StowAi.png"><img src="https://raw.githubusercontent.com/wiki/jacob-keith/packready/StowAi.png" width="210" alt="Stow AI"></a> | <a href="https://raw.githubusercontent.com/wiki/jacob-keith/packready/ConfirmAiPlan.png"><img src="https://raw.githubusercontent.com/wiki/jacob-keith/packready/ConfirmAiPlan.png" width="210" alt="Confirm AI plan"></a> |

| Packing List | Reminders | Connections |
|---|---|---|
| <a href="https://raw.githubusercontent.com/wiki/jacob-keith/packready/PackingList.png"><img src="https://raw.githubusercontent.com/wiki/jacob-keith/packready/PackingList.png" width="210" alt="Packing List"></a> | <a href="https://raw.githubusercontent.com/jacob-keith/packready/62ebc76577b439448b1393ba348f88991a1b953c/docs/res/images/reminders.jpg"><img src="https://raw.githubusercontent.com/jacob-keith/packready/62ebc76577b439448b1393ba348f88991a1b953c/docs/res/images/reminders.jpg" width="210" alt="Reminders"></a> | <a href="https://raw.githubusercontent.com/jacob-keith/packready/62ebc76577b439448b1393ba348f88991a1b953c/docs/res/images/connections.jpg"><img src="https://raw.githubusercontent.com/jacob-keith/packready/62ebc76577b439448b1393ba348f88991a1b953c/docs/res/images/connections.jpg" width="210" alt="Connections"></a> |

You can view our original wireframes [here](https://designer.flutterflow.io/d/1b8e07fb-2492-4382-8280-f3180a29be28). Some internal labels in the calendar still use PackReady.

<details>
<summary>View all wireframes</summary>

### Original wireframes

#### Sign in and create an account

| Login | Sign-up options | Create account |
|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/jacob-keith/packready/Wireframes/Originals/Login.jpg" width="210" alt="Login"> | <img src="https://raw.githubusercontent.com/wiki/jacob-keith/packready/Wireframes/Originals/SignUp.jpg" width="210" alt="Sign-up options"> | <img src="https://raw.githubusercontent.com/wiki/jacob-keith/packready/Wireframes/Originals/CreateAccount.jpg" width="210" alt="Create account"> |

#### Set up and view a profile

| Profile setup | Profile preview | Profile (alternate) |
|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/jacob-keith/packready/Wireframes/Originals/ProfileSetupInfo.jpg" width="210" alt="Profile setup"> | <img src="https://raw.githubusercontent.com/wiki/jacob-keith/packready/Wireframes/Originals/ProfilePreview.jpg" width="210" alt="Profile preview"> | <img src="https://raw.githubusercontent.com/wiki/jacob-keith/packready/Wireframes/Originals/NewScreen1.jpg" width="210" alt="Profile (alternate)"> |

#### Home and navigation

| Selection menu | Home | Home dashboard |
|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/jacob-keith/packready/Wireframes/Originals/SelectionMenu.jpg" width="210" alt="Selection menu"> | <img src="https://raw.githubusercontent.com/wiki/jacob-keith/packready/Wireframes/Originals/NewScreen5.jpg" width="210" alt="Home"> | <img src="https://raw.githubusercontent.com/wiki/jacob-keith/packready/Wireframes/Originals/NewScreen6.jpg" width="210" alt="Home dashboard"> |

#### Create a packing list

| New list | Manual packing list | AI list generator |
|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/jacob-keith/packready/Wireframes/Originals/NewScreen4.jpg" width="210" alt="New list"> | <img src="https://raw.githubusercontent.com/wiki/jacob-keith/packready/Wireframes/Originals/NewScreen3.jpg" width="210" alt="Manual packing list"> | <img src="https://raw.githubusercontent.com/wiki/jacob-keith/packready/Wireframes/Originals/AiListGenerator.jpg" width="210" alt="AI list generator"> |

#### Pack and set reminders

| Activity template | Reminders |
|---|---|
| <img src="https://raw.githubusercontent.com/wiki/jacob-keith/packready/Wireframes/Originals/ActivityTemplate.jpg" width="210" alt="Activity template"> | <img src="https://raw.githubusercontent.com/wiki/jacob-keith/packready/Wireframes/Originals/Reminders.jpg" width="210" alt="Reminders"> |

#### Review past activity

| Profile and dashboard | Packing history | Recent activity |
|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/jacob-keith/packready/Wireframes/Originals/UserProfileDashboard.jpg" width="210" alt="Profile and dashboard"> | <img src="https://raw.githubusercontent.com/wiki/jacob-keith/packready/Wireframes/Originals/PackingHistory.jpg" width="210" alt="Packing history"> | <img src="https://raw.githubusercontent.com/wiki/jacob-keith/packready/Wireframes/Originals/NewScreen2.jpg" width="210" alt="Recent activity"> |

#### Settings and plans

| Settings | Settings (redesign) | Subscription plans |
|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/jacob-keith/packready/Wireframes/Originals/Settings.jpg" width="210" alt="Settings"> | <img src="https://raw.githubusercontent.com/wiki/jacob-keith/packready/Wireframes/Originals/SettingsRedesigned.jpg" width="210" alt="Settings (redesign)"> | <img src="https://raw.githubusercontent.com/wiki/jacob-keith/packready/Wireframes/Originals/SubscriptionPlans.jpg" width="210" alt="Subscription plans"> |

### Additional Wireframes

<table>
  <tr><th>My Activities</th><th>Calendar</th><th>Connections</th></tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/wiki/jacob-keith/packready/Wireframes/Additional/MyActivities.jpg" width="210" alt="My Activities"></td>
    <td><img src="https://raw.githubusercontent.com/wiki/jacob-keith/packready/Wireframes/Additional/Calendar.jpg" width="210" alt="Calendar"></td>
    <td><img src="https://raw.githubusercontent.com/wiki/jacob-keith/packready/Wireframes/Additional/Connections.jpg" width="210" alt="Connections"></td>
  </tr>
  <tr><th>Confirm AI plan</th><th>Template Editor</th><th>Activity Editor</th></tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/wiki/jacob-keith/packready/Wireframes/Additional/ConfirmAiPlan.jpg" width="210" alt="Confirm AI plan"></td>
    <td><img src="https://raw.githubusercontent.com/wiki/jacob-keith/packready/Wireframes/Additional/TemplateEditor.jpg" width="210" alt="Template Editor"></td>
    <td><img src="https://raw.githubusercontent.com/wiki/jacob-keith/packready/Wireframes/Additional/ActivityEditor.jpg" width="210" alt="Activity Editor"></td>
  </tr>
  <tr><th>Checklist Run</th></tr>
  <tr><td><img src="https://raw.githubusercontent.com/wiki/jacob-keith/packready/Wireframes/Additional/ChecklistRun.jpg" width="210" alt="Checklist Run"></td></tr>
</table>

</details>

## Design considerations

The team prioritized ease of setup, clear navigation, optional AI, reusable templates and recognizable packed/unpacked states based on [user research](https://github.com/jacob-keith/packready/blob/main/docs/UserResearch.md). Preserve accessible labels and readable contrast in both themes. Test responsive layouts, empty states and permission errors on representative devices.

**Source:** [Route registry](https://github.com/jacob-keith/packready/blob/62ebc76577b439448b1393ba348f88991a1b953c/lib/flutter_flow/nav/nav.dart) · [User story test cases](https://github.com/jacob-keith/packready/blob/main/docs/TESTCASES.md)
