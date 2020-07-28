# Schema

## Users

| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| id     | integer  | not null, primary key |
| email | string | not null, indexed, unique |
| name | string | not null, indexed, unique |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |


    has many :events
    has many :bookmarked_events
    has many :hosted_events
    has many :registered events


## Events

| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| id     | integer  | not null, primary key |
| host_id  | integer  | not null, for key |
| title|    string     |   not null |
| description | string | not null |
| date_time | integer | not null |
| price|    integer     |   not null |
| location | string | not null, indexed |
| category | string | not null, indexed |
| maximum attendees | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

    belongs_to :host
    has many :attendees



## Registrations (joins table)

| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| id     | integer  | not null, primary key |
| user_id |    integer     |   not null, indexed, for_key |
| event_id | integer | not null, indexed, for_key |
| attended | boolean | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

    indexed user_id, event_id
    belongs_to :user
    belongs_to :event


## Bookmarks

| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| id     | integer  | not null, primary key |
| user_id |    integer     |   not null, indexed, for_key |
| event_id | string | not null, indexed, for_key |
| event_url | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

    indexed user_id, event_id, event_url
    belongs_to :user
    belongs_to :event

