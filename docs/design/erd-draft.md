# ERD Draft

Status: decisions confirmed (2026-12-15)

## Decisions

- Scope is dramas and movies only; books are out.
- Watch-together flag, rating, and memo are not in the MVP.
- No separate search keyword: the Japanese title is the search keyword.
- Dubbed versions are not tracked separately; if needed, note it in the title.
- Genre and actor are both in the MVP.
- Actor names are stored in both Korean and Japanese; either one alone is enough to save.
- Duplicate titles are allowed (remakes and same-name works); the app will warn on likely duplicates instead of the DB blocking them.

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
        string title_ko
        string title_ja
        string watch_status "WANT, WATCHING, DONE"
    }
    GENRE {
        bigint id PK
        string name UK
    }
    ACTOR {
        bigint id PK
        string name_ko "nullable"
        string name_ja "nullable"
    }
    PLATFORM {
        bigint id PK
        string name UK
    }
    WORK_GENRE {
        bigint work_id PK, FK
        bigint genre_id PK, FK
    }
    WORK_ACTOR {
        bigint work_id PK, FK
        bigint actor_id PK, FK
    }
    WORK_PLATFORM {
        bigint work_id PK, FK
        bigint platform_id PK, FK
        boolean sub_ko "nullable: null means unknown"
        boolean sub_ja "nullable: null means unknown"
    }
```
