# quran: notes for agents

This is the website of quran. **It also has an Android version and an iOS version. When you change something here, do not forget to make the same change there.**

| Folder | What it is | Repo |
|---|---|---|
| `../quran-android` | Android app (Kotlin, Jetpack Compose) | https://github.com/hifebriansyah/quran-android |
| `../quran-ios` | iOS app (Swift, SwiftUI) | https://github.com/hifebriansyah/quran-ios |

- Nothing is shared by code: each project has its own copy, so every change has to be made by hand in each one.
- Keep the same in all three: the texts in both languages, the Quran text files (`data/` in the website project), the prayer time rules and years, the page addresses, and the colours.
- A change that only concerns this platform (a build setting, a platform bug) stays here. Say so when you finish.
- If you cannot change or test another version now, tell the user which one is behind and what is missing.
- Each project is its own git repo: commit in each one, and keep each `README.md` current.
