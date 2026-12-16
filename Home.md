# Stow — Developer Documentation

**CSC305: Software Engineering · University of Rhode Island · Fall 2026**

Stow is an AI-assisted packing and organization application for travel, gym visits, camping and other recurring activities. It combines personalized packing lists, reusable templates, weather information, calendar planning, reminders, packing history and connections in a single Flutter application.

[Project repository](https://github.com/jacob-keith/packready) · [Product website](https://app.stowapp.app/) · [Launch Stow](https://stowapp.app/)

## Documentation index

| Page | Contents |
|---|---|
| [Overview / Home](Home) | Purpose, scope, personas and project workflow |
| [Architecture](Architecture) | Frontend, application state, services and environments |
| [UX Flow](UX-Flow) | Navigation, screen map and main user journeys |
| [Database Schema](Database-Schema) | Firestore paths, fields, relationships and JSON representation |
| [Metrics](Metrics) | HEART, analytics instrumentation and A/B experiments |
| [API Documentation](API-Documentation) | Callable contracts and external service interfaces |
| [Backend Services](Backend-Services) | Firebase functions, security, deployment and verification |

## Problem and target audience

The team surveyed prospective users to identify packing problems. Of 31 respondents, 24 reported packing from memory and 19 identified excessive setup effort as a concern. In a separate question, 13 of 31 identified remembering all necessary items as their most difficult packing task. The design therefore emphasizes a short path to creating a checklist, reusable templates, and optional assistance rather than requiring AI.

The team's documented personas are college students, parents, hikers/campers, business travelers and older adults. They represent different planning needs and levels of technical familiarity. See the [research findings](https://github.com/jacob-keith/packready/blob/main/docs/UserResearch.md) and [personas](https://github.com/jacob-keith/packready/blob/main/docs/PERSONAS.md).

## Functional scope

| Capability | Source implementation / purpose |
|---|---|
| Authentication and onboarding | Account sign-in, sign-up, profile creation and preferences |
| Packing lists | Activity creation, item edits, packed status and saved trips |
| Activity templates | Reusable checklists, starter items and template editor |
| Stow AI | Drafts and edits plans using natural-language requests; optional voice transcription |
| Weather | Geocode locations and retrieve hourly/daily forecast information |
| Calendar | Display scheduled activities, read Google Calendar events and import supported Apple calendar feeds |
| Reminders | Configure packing alerts and view suggested reminders |
| History | Review saved activities and packing progress |
| Connections | Connection tags, requests and supported sharing, including demo interactions |
| Help Center | Getting started, packing lists, history, smart features and FAQs |
| Demo plans | Free and Premium entitlements for demonstration; not verified commercial payment processing |

## Application preview

| Home dashboard | Packing history | Help Center |
|---|---|---|
| <img src="https://raw.githubusercontent.com/jacob-keith/packready/62ebc76577b439448b1393ba348f88991a1b953c/docs/res/images/home.jpg" width="210" alt="Home dashboard"> | <img src="https://raw.githubusercontent.com/jacob-keith/packready/62ebc76577b439448b1393ba348f88991a1b953c/docs/res/images/history.jpg" width="210" alt="Packing history"> | <img src="https://raw.githubusercontent.com/jacob-keith/packready/62ebc76577b439448b1393ba348f88991a1b953c/docs/res/images/help-center.jpg" width="210" alt="Help Center"> |

## Development and release workflow

The project uses Agile Scrum with user stories, acceptance criteria, GitHub Projects and pull requests. FlutterFlow generates Flutter/Dart source on the `flutterflow` branch, which is integrated into `main` after review. The project uses Development and Production environment configurations; the inspected export identifies itself as Production. Internal PackReady naming is retained in generated classes, service names and package identifiers for compatibility.

See [test cases](https://github.com/jacob-keith/packready/blob/main/docs/TESTCASES.md), [business plan](https://github.com/jacob-keith/packready/blob/main/docs/BUSINESSPLAN.md) and [team agreement](https://github.com/jacob-keith/packready/blob/main/docs/code_of_conduct.md).

## Team

| Member | Role |
|---|---|
| Jacob Keith | Scrum Master and software developer |
| Andrew Dawson | Development team member |
| Mason Corbett | Development team member |
| Proseth Sokha | Development team member |

[Repository contributors](https://github.com/jacob-keith/packready/graphs/contributors)

## Documentation baseline and status

This Wiki describes the source at [`62ebc76`](https://github.com/jacob-keith/packready/tree/62ebc76577b439448b1393ba348f88991a1b953c) (December 16, 2026). Source presence is not proof of a successful production deployment or runtime test. In particular, verify the deployed Firestore rules, callable functions, external integrations and demo entitlements before publishing a new build. The [Backend Services](Backend-Services) page records the known configuration discrepancy. User-facing instructions belong in the separate user documentation rather than this developer Wiki.
