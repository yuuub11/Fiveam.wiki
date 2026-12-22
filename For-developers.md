Fiveam is written in Flutter and has an MIT license, so feel free to take the code and change it.

## Run it

You need Flutter 3.50.1, the version pinned in CI.

```bash
git clone https://github.com/yuuub11/Fiveam.git
cd Fiveam
flutter pub get
flutter run -d windows
```

Without keys the app works locally. For sign-in, sync and Google Calendar, copy `config/secrets.example.json` to `config/secrets.json`, fill in your values and add `--dart-define-from-file=config/secrets.json` to the command. Never commit `secrets.json`.

## Code

| Folder | Contents |
|---|---|
| `lib/core/` | build config, texts, theme, logical day |
| `lib/data/services/` | storage, sync, notifications, calendars, voice |
| `lib/domain/models/` | data models |
| `lib/presentation/` | screens and widgets |
| `android/app/src/main/kotlin/` | Android widgets and the lock screen |
| `server/` | Supabase schema and the Cloudflare archive worker |
| `test/` | tests |

## Rules

- Take "today" from `LogicalDateHelper`, not from `DateTime.now()`: the day starts at 5 AM.
- Every user-visible text has a Ukrainian and an English version: `tr(uk, en)`.
- The code must build for Android, Windows and the web.

## Before a pull request

```bash
flutter analyze
flutter test
```

If the change is large, write in [Ideas](https://github.com/yuuub11/Fiveam/discussions/categories/ideas) first. How versions ship is described in [release-process.md](https://github.com/yuuub11/Fiveam/blob/main/docs/release-process.md).
