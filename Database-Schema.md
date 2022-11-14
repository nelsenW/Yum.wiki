
## `users`

column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`username` | string | not null, indexed, unique
`email` | string | not null, indexed, unique
`location` | string | not null
`password_digest` | string | not null
`session_token` | string | not null, indexed, unique
`created_at` | datetime | not null
`updated_at` | datetime | not null

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many posts`

* `has_many host_reviews`
* `has_many guest_reviews`

## `events`

column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`title` | string | not null
`descriptions` | string | not null
`price`  | float | not null
`restrictions` | string | 
`location` | string | not null
`event_type` | string | not null

`created_at` | datetime | not null
`updated_at` | datetime | not null

* has_many images

## `host-reviews`

column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`body` | text | not null
`rating` | integer | not null 
`host_id` | integer | not null, foreign_key
`guest_id` | integer | not null, foreign_key
`created_at` | datetime | not null
`updated_at` | datetime | not null

* rating between min:1 max:5
* foreign key `host_id`
* foreign key `guest_id`
* `belongs_to host`
* `belongs to guest`

## `guest-reviews`

column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`name` | integer | not null
`body` | text | not null
`rating` | integer | not null 
`host_id` | integer | not null, foreign_key
`guest_id` | integer | not null, foreign_key
`created_at` | datetime | not null
`updated_at` | datetime | not null

* rating between min:1 max:5
* foreign key `host_id`
* foreign key `guest_id`
* `belongs_to host`
* `belongs to guest`