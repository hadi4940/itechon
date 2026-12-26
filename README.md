# ITECHON

Event management web app for ITECHON, a co-curricular event at Quaid-i-Azam University, built with Flutter web and Firebase.

**Visitors** browse events, announcements and the gallery, register for competitions and book tickets.
**Admins** update events and winners, post announcements, manage the gallery and review registrations, payments and tickets.

Built with Flutter, Dart, Firebase Authentication, Cloud Firestore and Firebase Storage.

## Run it

```bash
flutter pub get
flutter run -d chrome
```

To use your own backend, create a Firebase project and run `flutterfire configure`.

## Code

- `lib/pages/`: public pages
- `lib/admin/`: admin panel
- `lib/components/`: navigation bar, drawer and footer
