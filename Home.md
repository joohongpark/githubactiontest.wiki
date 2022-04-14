```mermaid
erDiagram
    USER ||--o{ LESSON : hasMany
    USER ||--o{ BOOKMARK : hasMany
    BOOKMARK ||--|{ LESSON : hasMany
    USER ||--o{ COMMENT : hasMany
    LESSON ||--o{ COMMENT : hasMany
    USER ||--o{ LESSON_LIKE : hasMany
    LESSON_LIKE ||--|{ LESSON : hasMany
    USER ||--o| TUTOR_INFO : hasOne
    LESSON {
        integer id FK "NOT NULL"
        integer tutor_id
        integer catrgory_id
        string title
        integer price
        string location
        number minute_per_lesson
        string content
        string youtube
        DATE createdAt
        DATE updatedAt
        DATE deletedAt
    }
    USER {
        integer id
        ENUM type
        string login_id
        string login_password
        string nickname
        string name
        string name_public
        DATE birth
        ENUM gender
        string email
        string phone_number
        bool phone_public
        string image_url
        string introduction
        DATE createdAt
        DATE updatedAt
        DATE deletedAt
    }
    BOOKMARK {
        integer id
        integer user_id
        integer lesson_id
        DATE createdAt
        DATE updatedAt
        DATE deletedAt
    }
    COMMENT {
        integer id
        integer user_id
        integer lesson_id
        string content
        integer stars
        DATE createdAt
        DATE updatedAt
        DATE deletedAt
    }
    LESSON_LIKE {
        integer id
        integer user_id
        integer lesson_id
        DATE createdAt
        DATE updatedAt
        DATE deletedAt
    }
    TUTOR_INFO {
        integer id
        integer user_id
        string spec
        string career
        string youtube
        string instagram
        string soundcloud
        DATE createdAt
        DATE updatedAt
        DATE deletedAt
    }
    ETC {
        integer id
        text content
        DATE createdAt
        DATE updatedAt
        DATE deletedAt
    }

```