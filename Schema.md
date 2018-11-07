# Database Schema

## Users
| Column Name | Data Type | Details |
| ----------- | --------- | --------|
| `id`          | integer   | not null, primary key |
| `username`    | string    | not null, indexed |
| `email`       | string    | not null, indexed, unique |
| `password_digest`| string | not null |
| `session_token` | string  | not null, indexed, unique |
| `created_at` | datetime   | not null |
| `updated_at` | datetime   | not null |

## Servers
| Column Name | Data Type | Details |
| ----------- | --------- | --------|
| `id`        | integer   | not null, primary key |
| `admin_id`  | integer   | not null, indexed, foreign key |
| `server_name`| string   | not null, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## Channels
| Column Name | Data Type | Details |
| ----------- | --------- | --------|
| `id`        | integer   | not null, primary key |
| `channel_name`| string   | not null, indexed |
| `server_id`  | integer   | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

