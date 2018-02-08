| Users | Data Type | Details
| --- | --- | --- |
| ID | t.integer | not null, primary key |
| username | t.string | not null, unique: true, indexed|
| image_url | t.string | not null |
| password_digest| t.string | not null |
| session_token| t.string | not null, unique: true, indexed |
| created_at| t.datetime | not null |
| updated_at| t.datetime | not null |

| Spots | Data Type | Details
| --- | --- | --- |
| ID | t.integer | not null, primary key |
| owner_id | t.integer| not null, indexed |
| image_url | t.string| not null |
| lat | t.float| not null, indexed, unique: true |
| long | t.float| not null, indexed, unique: true |
| description | t.text | not null |
| guests | t.integer | not null |
| bedrooms | t.integer | not null |
| bathrooms | t.integer | not null |
| price | t.integer | not null |
| created_at| t.datetime | not null |
| updated_at| t.datetime | not null |

| Reviews | Data Type | Details
| --- | --- | --- |
| ID | t.integer | not null, primary key |
| author_id | t.integer | not null, indexed |
| body | t.text | not null |
| spot_id | t.integer | not null, indexed |
| rating | t.integer |
| created_at| t.datetime | not null |
| updated_at| t.datetime | not null |

| Booking | Data Type | Details
| --- | --- | --- |
| ID | t.integer | not null, primary key |
| user_id | t.integer | not null, indexed |
| spot_id | t.integer | not null, indexed|
| guests | t.integer | not null |
| start_date | t.date | not null |
| end_date | t.date | not null |
| created_at| t.datetime | not null |
| updated_at| t.datetime | not null |