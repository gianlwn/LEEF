# LEEF (Local Educational Event Finder)

*More learning opportunities for a brighter Philippines.*

LEEF is an Android app (Java + XML) built for ITISMOB, Section S03, Group 7.

## Description

LEEF is a mobile application that helps students, teachers, event organizers, school administrators, parents, and freelancers in the Philippines discover and participate in local educational events. The app addresses the lack of a centralized platform for event discovery by giving users a single feed of seminars, competitions, and school-related activities that they can search and filter by interest, location, and date. Users can register for an event directly in the app, which adds it to their personal event dashboard and sends a reminder before it starts. Event organizers can post and promote their own events to reach a wider audience, and users can message each other to build connections within the academic community. After attending an event, users are prompted to leave feedback, helping organizers improve future events.

## Features

**For attendees**

- Create an account with email and password (verified by a link) or continue with Google. Pick a role: student, teacher, organizer, parent, or freelancer.
- Browse a feed of upcoming events with Featured (boosted) events on top, and filter by category chips.
- Search by keyword and filter by date range, location, category, audience, and price (free or paid).
- See full event details: date, venue (opens in the phone's maps app), organizer, tags, early-bird and regular pricing, attached files, and the average rating.
- Save events with the heart, share an event through Android's share sheet, and message the organizer.
- Register for an event with an Early Bird, Regular, or Group (5 to 50 people) ticket and pay with GCash, Maya, or card (simulated, see Limitations).
- Get a check-in QR ticket, plus a phone reminder one hour before the event for registered and saved events.
- Follow everything on the My Events dashboard (Upcoming and Past) and in the notifications bell.
- Chat in event group chats and private chats, with unread badges.
- After an event ends, rate it (stars, quick tags, comment, photo link) and share the experience.
- Edit the profile (name, school or organization, role), change the password, and sign out.

**For organizers**

- Post an event with category, dates, venue, audience, up to 5 tags, pricing (free, paid, early bird, group rate), a banner image link, and up to 3 file links.
- Manage posted events: edit, cancel, see the attendee list, and read attendee feedback with the average rating.
- Check attendees in by scanning their ticket QR or typing their confirmation code.
- Boost an event for 1 day (P599), 3 days (P899), or 1 week (P1,299), extend a running boost, and review the Boost history.

## Scope of Work

| Function              | Description                                                                                                                                                                                                    | Status |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ |
| Register              | The user must create an account before accessing the app's features.<br>Users provide their full name, school/organization, email, role<br>(student, teacher, organizer, parent, or freelancer), and password. | Built |
| Log-in                | The user must log in with a registered email and password before<br>joining or posting an event.                                                                                                               | Built |
| View Event List       | The user can browse a centralized feed of educational events<br>(seminars, competitions, school activities) with basic details shown for<br>each listing.                                                      | Built |
| View Event Details    | Selecting an event shows its complete details, including date, venue,<br>organizer, tags, and pricing.                                                                                                         | Built |
| Filter/Search Events  | The user can search by keyword and filter events by date, location,<br>category, age group, and price (free or paid).                                                                                          | Built |
| Create/Post Event     | Event organizers (schools, clubs, or admins) can create and publish a<br>new event listing, attach files, and set tags and pricing.                                                                            | Built (files are https links, max 3) |
| Register/Join Event   | The user can register for an event directly through the app; the event is<br>added to the user's personal event dashboard.                                                                                     | Built |
| Event Reminders       | The app sends a notification to remind the user of an upcoming event<br>they registered for.                                                                                                                   | Built (local phone notifications) |
| Boost/Promote Event   | Organizers may pay a small fee to feature their event with better<br>visibility and reach.                                                                                                                     | Built |
| Pay for Event/Boost   | The user completes payment for a paid event registration or an<br>organizer's event boost through an integrated payment gateway (e.g.,<br>GCash, Maya, or card).                                               | Built (simulated gateway, no real money) |
| Messaging             | Users can message other users, event organizers, or attendees to build<br>connections within the academic community.                                                                                           | Built |
| Notifications (Email) | The app sends registration confirmations, reminders, and updates to<br>the user's registered email address.                                                                                                    | Replaced by an in-app notifications bell; Firebase sends only the verification and password-reset emails |
| Share to Social Media | Users can share an event listing or their event experience to Facebook,<br>Instagram, or X to help organizers reach a wider audience.                                                                          | Built through Android's share sheet (no social media SDKs) |
| Feedback              | After an event, the app prompts the user to rate the event and share<br>feedback, helping organizers improve future events.                                                                                    | Built |

## Services

LEEF runs entirely on Firebase's free Spark plan, so nothing in the project needs billing.

| Planned in MCO1 | What the app does |
| --- | --- |
| Backend server (Firebase) | Firebase Authentication (email and password, Google) and Cloud Firestore (asia-southeast1). Access is controlled by `firestore.rules`. |
| Google Maps API | "View Map" opens the venue in the phone's maps app. There is no embedded map, because the Maps SDK needs a billing account. |
| Push notification service | Reminders are scheduled on the phone with `AlarmManager` and shown as local notifications. They may arrive a few minutes late, and no server sends them. |
| Email API | Not used. The notifications bell is built on the phone from the person's data when they open it. |
| Social Media Share API | Android's share sheet sends text to any installed app. |
| Payment gateway (PayMongo/Xendit) | `SimulatedPaymentGateway` approves or declines test payments. A real gateway needs a server-side secret key, which the free plan can't host. |
| Photo uploads | Firebase Storage needs a paid plan, so event photos and file attachments are https links. |

## Getting started

### Requirements

- Android Studio recent enough for Android Gradle Plugin 9.2.1.
- Android 7.0 or newer (minSdk 24, targetSdk 36).
- An emulator with a Google Play system image (or a phone with USB debugging) to try Google sign-in.

### Run it

1. Clone the repo and open it in Android Studio.
2. Set the Gradle JDK: Settings > Build, Execution, Deployment > Build Tools > Gradle > Gradle JDK > **Version 21, Vendor: JetBrains** (Android Studio's own runtime). With "Any vendor" Gradle can pick a JRE without `jlink` and the build fails.
3. Click **Sync Now**, then Run the `app` configuration.

`app/google-services.json` is committed and points to the team's Firebase project (`leef-e53c2`), so nothing else is needed to sign in with email and password.

**Don't accept Android Studio's AGP upgrade prompt.** The project is pinned to AGP 9.2.1 (`gradle/libs.versions.toml`). A newer version stops the project opening in Android Studio versions that don't support it yet.

### Firebase setup (team members with console access)

- **Rules:** after changing `firestore.rules`, paste the file into Firebase console > Firestore Database > Rules > Publish. The rules live in the Firebase project, so one person publishes once for everyone.
- **Google sign-in:** each computer needs its debug SHA-1 added in Project settings > Your apps. Then re-download `google-services.json` and commit it. Release builds need the release key's SHA-1 too.
- **Plan:** stay on Spark. Don't add billing or switch to Blaze.

## Trying the app

- **Accounts:** sign up with the **Organizer** role to post, edit, boost, and check people in. Use a second account (any other role) to register and rate events. Email verification uses a real link, so use real addresses (a Gmail plus address like `name+test@gmail.com` works).
- **Test payments:** a mobile number ending in `0000` or the card `4000 0000 0000 0002` is declined. Any other valid number or card (for example `4242 4242 4242 4242`, any future expiry, any 3 digits) is approved. No card or wallet details are stored.
- **Reminders:** allow notifications when asked. Register for an event starting in about 70 minutes to see the one-hour reminder.
- **Feedback:** it opens only after an event has ended and only for people who registered.
- **Offline:** every screen is covered by a "No internet connection" page until the connection returns.

## Project structure

Source is in `app/src/main/java/com/itismob/s03/group7/leef`, with one package per feature.

| Package | What it holds |
| --- | --- |
| `onboarding`, `auth`, `legal` | Welcome pages, create account, log in, verify email, Google sign-in, Terms and Privacy |
| `home`, `search`, `details` | Event feed, search and filters, event details |
| `registration`, `payment` | Ticket choice and the simulated payment |
| `myevents`, `checkin`, `reminder` | Dashboard, check-in QR ticket, reminder alarms and notifications |
| `messages`, `notifications`, `profile` | Chats, the notifications bell, the profile tab |
| `postevent`, `organizer`, `boost` | Posting and editing events, organizer tools, boosting |
| `feedback` | Rating form, attendee feedback list, share text |
| `data`, `model` | Repository interfaces with Firebase implementations, plain model classes |
| `ui` | Shared dialogs, edge-to-edge helper, offline page, widgets |

Each screen follows the same pattern: Activity or Fragment with ViewBinding, a ViewModel with a State class exposed through LiveData, and a repository interface so Firebase stays in `data`.

Images are placeholders by name: any file saved in `app/src/main/res/drawable-nodpi/` with the expected file name replaces the matching image automatically (see `ui/ArtAssets`).

## Data (Cloud Firestore)

| Collection | Holds |
| --- | --- |
| `users/{uid}` | Profile: name, school or organization, email, role. Sub-collections: `savedEvents`, `notificationState`, `chatReads`. |
| `events/{eventId}` | Event listings. Sub-collection `feedback/{uid}` holds one rating per attendee. |
| `registrations/{uid}_{eventId}` | One registration per person per event: ticket, amount, method, confirmation code, check-in time. |
| `boosts/{boostId}` | Boost receipts (plan, price, method, featured-until time). |
| `eventChats/{eventId}`, `directChats/{id}` | Chat summaries, each with a `messages` sub-collection. |

Card numbers, expiry dates, security codes, and wallet numbers are never stored. Names are not stored with feedback.

## Known limitations

- Payments are simulated. No real money moves, and nothing is refunded when an event is cancelled.
- No email notifications and no server push. Reminders and the notifications bell work from the phone.
- Photos and files are https links, not uploads.
- No embedded map and no social media login other than Google.
- Google sign-in has not been confirmed on the Android emulator (Credential Manager reports no credentials). Try a real phone, or update Google Play services on the emulator.
- Event price changes are locked in the app, not the database rules, once someone has registered.
- Check-ins can't be undone, and there is no attendee search or export.
- Terms and Privacy still need a real contact email.
