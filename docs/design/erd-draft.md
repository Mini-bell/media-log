# ERD Draft

Status: decisions confirmed (2026-12-15), minimal refinements added (2026-12-16)

## Decisions

- Scope is dramas and movies only; books are out.
- Watch-together flag, rating, and memo are not in the MVP.
- No separate search keyword: the Japanese title is the search keyword.
- Dubbed versions are not tracked separately; if needed, note it in the title.
- Genre and actor are both in the MVP.
- Actor names are stored in both Korean and Japanese; either one alone is enough to save.
- Duplicate titles are allowed (remakes and same-name works); the app will warn on likely duplicates instead of the DB blocking them.
- WORK has created_at and updated_at for recent-first listing (2026-12-16).
- At least one of title_ko / title_ja must be present; the app enforces this (same for actor names) (2026-12-16).
- Junction-table foreign keys use ON DELETE CASCADE so deleting a work removes its links (2026-12-16).

```mermaid
erDiagram
    WORK ||--o{ WORK_GENRE : has
    GENRE ||--o{ WORK_GENRE : has
    WORK ||--o{ WORK_ACTOR : has
    ACTOR ||--o{ WORK_ACTOR : has
    WORK ||--o{ WORK_PLATFORM : has
    PLATFORM ||--o{ WORK_PLATFORM : has

    WORK {
        bigint id PK
        string work_type "DRAMA or MOVIE"
        string title_ko "at least one title required"
        string title_ja "at least one title required"
        string watch_status "WANT, WATCHING, DONE"
        datetime created_at
        datetime updated_at
    }
    GENRE {
        bigint id PK
        string name UK
    }
    ACTOR {
        bigint id PK
        string name_ko "nullable, at least one name required"
        string name_ja "nullable, at least one name required"
    }
    PLATFORM {
        bigint id PK
        string name UK
    }
    WORK_GENRE {
        bigint work_id PK, FK "ON DELETE CASCADE"
        bigint genre_id PK, FK "ON DELETE CASCADE"
    }
    WORK_ACTOR {
        bigint work_id PK, FK "ON DELETE CASCADE"
        bigint actor_id PK, FK "ON DELETE CASCADE"
    }
    WORK_PLATFORM {
        bigint work_id PK, FK "ON DELETE CASCADE"
        bigint platform_id PK, FK "ON DELETE CASCADE"
        boolean sub_ko "nullable: null means unknown"
        boolean sub_ja "nullable: null means unknown"
    }
```
