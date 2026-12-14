# ERD Draft

Status: owner draft, under review (2026-12-14)

```mermaid
erDiagram
    WORK ||--o{ WORK_GENRE : has
    GENRE ||--o{ WORK_GENRE : has
    WORK ||--o{ WORK_ACTOR : has
    ACTOR ||--o{ WORK_ACTOR : has
    WORK ||--o{ WORK_PLATFORM : has
    PLATFORM ||--o{ WORK_PLATFORM : has

    WORK {
        int id PK
        string title_ko
        string title_ja
        string watch_status
    }
    GENRE {
        int id PK
        string name
    }
    ACTOR {
        int id PK
        string name
    }
    PLATFORM {
        int id PK
        string name
    }
    WORK_PLATFORM {
        int work_id FK
        int platform_id FK
        boolean sub_ko
        boolean sub_ja
    }
```

## Open questions

- Book/video type, watch-together flag, rating, memo, and dates
- Platform-specific search keyword and availability check date
- Subtitle/dub meaning and unknown vs. unavailable
- Composite primary keys and unique names
- WORK_GENRE and WORK_ACTOR column definitions
- Whether genre/actor input is worth it for the MVP
