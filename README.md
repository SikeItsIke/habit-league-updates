# habit-league-updates

Update files for the Habit League Android app. The app reads `version.json`:

- `web` - the app page (`app/index.html`). Phones download it quietly and use it the next time the app opens.
  `ver` must match `const WEB_VER` and `var B` inside that file.
- `apk` - the newest installable app (`apk/`). Phones with an older `versionCode` see "Download update" in Settings
  and get a daily reminder until they install it.

Change `version.json` last, after the files it points to are in place.
