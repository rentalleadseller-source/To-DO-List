# আমার আত্মশুদ্ধি — Prayer Times update

- Manual district/city selection (enter city/district name in English, e.g. Dhaka, Khulna, Daulatpur).
- Prayer timetable fetched from AlAdhan API using Karachi method (method 1) and Hanafi Asr (school 1) by default.
- Home screen shows five prayer times, sunrise, next prayer and countdown.
- Prayer reminders: selected minutes before each prayer and at prayer start.
- Notifications are checked while the app is open. Reliable reminders while fully closed require native Android scheduling or a push-notification backend; this PWA does not guarantee closed-app alarms.
- Requires internet to refresh daily timings and HTTPS hosting (GitHub Pages works).
- If the location is not found, try the nearest major city. Verify times against your local mosque timetable.
- Existing local data remains in the browser; back up before clearing browser storage.
