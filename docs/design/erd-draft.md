# ERD Draft

Status: owner decisions applied, under review (2026-12-14)

## Decisions

- Scope is dramas and movies only; books are out.
- Watch-together flag, rating, and memo are not in the MVP.
- No separate search keyword: the Japanese title is the search keyword.
- Dubbed versions are not tracked separately; if needed, note it in the title.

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
        string name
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

## Open questions

- Are genre/actor worth the input effort in the MVP, or phase 2?
- Actor name in Korean, Japanese, or both?
- Title uniqueness: can the same title exist as both a drama and a movie?
