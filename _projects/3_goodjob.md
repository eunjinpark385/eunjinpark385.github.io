---
layout: page
title: GoodJob
description: Android diary application with SQLite authentication and emotion statistics
importance: 3
category: undergraduate
related_publications: false
---

**Period:** Dec. 2023 - Feb. 2024 | **Role:** Team Member | **GitHub:** [eunjinpark385/GoodJob](https://github.com/eunjinpark385/GoodJob)

### Overview

Developed an Android diary application during a university-led mobile development bootcamp, focusing on local SQLite persistence, user authentication, and monthly emotion statistics.

### Key Contributions

- **Authentication & Local Storage (`UserDBHelper`, `SharedPreferences`):** Designed the `Users` table with `SQLiteOpenHelper` for sign-up, duplicate ID validation, and login; stored lightweight user session metadata (`userName`, `userID`) in `SharedPreferences`.
- **Monthly Emotion Statistics (`EmotionStatistics`, `EmojiDBHelper`):** Implemented `EmojiDBHelper` and an `Emoji` data class to aggregate monthly emoji counts, sort by usage frequency (`sortByDescending`), and render rankings in a `RecyclerView`.
- **UI & Navigation:** Styled custom `EditText` components with XML `<shape>` drawables and integrated Navigation Drawer screens.
- **Outcome:** Received the Encouragement Prize for project quality and completeness.

### Troubleshooting

- Fixed `Users.db` initialization failure caused by inline query string formatting by separating `selection` and `selectionArgs` in `SQLiteDatabase.query()`, and resolved login cursor read errors by calling `moveToFirst()`.
- Resolved Navigation Drawer runtime crashes after team merges by registering missing activities (`EmotionStatistics`, `SignUpActivity`) in `AndroidManifest.xml`.
