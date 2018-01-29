| Users | Data Type | Details
| --- | --- | --- |
| ID | t.integer | not null, primary key |
| email | t.string | not null, unique: true, indexed|
| profile image | t.string | not null |
| password_digest| t.string | not null |
| session_token| t.string | not null, unique: true, indexed |
| created_at| t.datetime | not null |
| updated_at| t.datetime | not null |

| Spots | Data Type | Details
| --- | --- | --- |
| ID | t.integer | not null, primary key |
| user_id | t.integer| not null, indexed |
| description | t.textarea | not null |
| created_at| t.datetime | not null |
| updated_at| t.datetime | not null |

| Reviews | Data Type | Details
| --- | --- | --- |
| ID | t.integer | not null, primary key |
| user_id | t.integer | not null, indexed |
| title | t.string | not null|
| body | t.textarea | not null |
| spot_id | t.integer | not null, indexed |
| rating | t.integer |
| created_at| t.datetime | not null |
| updated_at| t.datetime | not null |

| Column Name | Data Type | Details
| --- | --- | --- |
| ID | t.integer | not null, primary key |
| username | t.string | not null, unique: true, indexed |
| email | t.string | not null, unique: true, indexed|
| profile image | t.string | not null |
| password_digest| t.string | not null |
| session_token| t.string | not null, unique: true, indexed |
| created_at| t.datetime | not null |
| updated_at| t.datetime | not null |