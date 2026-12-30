# Kaar-e-Kamal

**A Flutter app that helps a welfare society run its donations, volunteers, blood requests and city chapters from one place.**

Kaar-e-Kamal is my final-year project at the University of Engineering and Technology (UET) Lahore, built for the Kaar-e-Kamal Welfare Society. Donors, volunteers, team leaders, city presidents and the super admin each get their own dashboard. AI is used for donation forecasts and a chat assistant.

## Screenshots

| User home | Live cases | Top donors | Blood request |
|:---:|:---:|:---:|:---:|
| <img src="docs/screenshots/user_home.png" width="200" alt="User home screen"> | <img src="docs/screenshots/live_cases.png" width="200" alt="List of live donation cases"> | <img src="docs/screenshots/top_donors.png" width="200" alt="Donor leaderboard"> | <img src="docs/screenshots/blood_request.png" width="200" alt="Blood request form"> |

| President dashboard | Super admin dashboard | Donation report | Team leader dashboard |
|:---:|:---:|:---:|:---:|
| <img src="docs/screenshots/president_dashboard.png" width="200" alt="City president dashboard"> | <img src="docs/screenshots/super_admin_dashboard.png" width="200" alt="Super admin dashboard"> | <img src="docs/screenshots/donation_report.png" width="200" alt="Donation report"> | <img src="docs/screenshots/team_leader.png" width="200" alt="Content team leader dashboard"> |

*Taken from the `main` branch with sample data. The names and amounts are not real.*

## Branches

| Branch | What it contains |
|---|---|
| [`main`](../../tree/main) | The app's screens and navigation for every role, mostly with sample data |
| [`firebase`](../../tree/firebase) | **The most complete version:** Firebase login and database, Stripe test payments, AI chatbot, donation forecasts and notifications |

## Who uses it

| Role | What they can do |
|---|---|
| **User / donor** | Donate, follow live cases, see donation history and rewards, request or offer blood, submit a family in need, talk to the chatbot, apply to volunteer |
| **Team volunteer** | See assigned tasks, message the team, send work to the leader, view the team leaderboard |
| **Team leader** (content, graphics) | Assign and track tasks, manage members, check availability and performance, send work to the president for approval |
| **City president** | Manage teams and tasks, see reports and donation forecasts, run events, post updates |
| **Super admin** | Manage city chapters, access control, announcements, campaigns, finances and emergency protocols |

## AI features (`firebase` branch)

- **Donation forecasts:** the president's dashboard asks a forecasting service for each member's expected donations. The first forecast is saved as that member's monthly target.
- **Chat assistant:** answers users' questions and sends the earlier messages along, so it can follow the conversation.

Both call separate Python services that are **not included in this repository**.

## Tech stack

- **App:** Flutter, Dart
- **Backend:** Firebase Authentication, Cloud Firestore
- **Payments:** Stripe (test mode)
- **AI:** external services called over HTTP
- **Theme:** light and dark

## Project structure

```
lib/
├── api/          HTTP client (and Stripe service on the firebase branch)
├── core/         theme and shared preferences
├── routes/       route names and route table
├── screens/
│   ├── user/         donations, live cases, blood, chatbot, rewards
│   ├── president/    reports, tasks, teams, events
│   ├── superAdmin/   chapters, access control, finances
│   ├── leaders/      content and graphics team leaders
│   └── common/       login, sign-up, profile
└── widgets/      reusable UI parts
```

## Run it

You need Flutter 3.24 or later.

```bash
git clone https://github.com/msaqib10/kaar_e_kamal.git
cd kaar_e_kamal
flutter pub get
flutter run
```

`main` opens a menu where you can jump straight to each role's screens, so you can explore it without a backend.

**On newer Flutter versions:** if the build fails with `The class 'IconData' can't be extended`, create a file named `pubspec_overrides.yaml` next to `pubspec.yaml` and run `flutter pub get` again. This was needed on Flutter 3.44.

```yaml
dependency_overrides:
  font_awesome_flutter: ^11.0.0
```

**To run the `firebase` branch,** connect your own Firebase project and use your own Stripe test keys. The chatbot and forecast addresses in the code point to a local network, so change them to your own servers.

## Status

This is a completed university project, not a published app. Known limits:

- The AI services must be hosted separately.
- Payments run in Stripe test mode and are started from the app. A production version should create them on a server.

## Author

**Muhammad Saqib**, [github.com/msaqib10](https://github.com/msaqib10)
