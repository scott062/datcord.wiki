# Database Schema

## Users
| Column Name      | Data Type | Details |
| -----------      | --------- | --------|
| `id`             | integer   | not null, primary key |
| `username`       | string    | not null, indexed |
| `email`          | string    | not null, indexed, unique |
| `password_digest`| string    | not null |
| `session_token`  | string    | not null, indexed, unique |
| `created_at`     | datetime  | not null |
| `updated_at`     | datetime  | not null |

## Servers
| Column Name  | Data Type | Details |
| -----------  | --------- | --------|
| `id`         | integer   | not null, primary key |
| `admin_id`   | integer   | not null, indexed, foreign key |
| `server_name`| string    | not null, indexed |
| `created_at` | datetime  | not null |
| `updated_at` | datetime  | not null |
* `admin_id` references the users table

## Members of Servers
| Column Name | Data Type | Details  |
| ----------- | --------- | -------- |
| `user_id`   | integer   | not null, indexed, foreign key |
| `server_id` | integer   | not null, indexed, foreign key |
| `created_at`| datetime  | not null |
| `updated_at`| datetime  | not null |
* This table functions as a join table of all the users' servers
* `user_id` references the users table 
* `server_id` references the servers table

## Channels
| Column Name   | Data Type | Details |
| -----------   | --------- | --------|
| `id`          | integer   | not null, primary key |
| `channel_name`| string    | not null, indexed |
| `server_id`   | integer   | not null, indexed, foreign key |
| `channel_type`| `string`  | not null |
| `created_at`  | datetime  | not null |
| `updated_at`  | datetime  | not null |
* `server_id` references the servers table
* `channel_type` refers to either voice or text

## Comments / Posts
| Column Name | Data Type | Details |
| ----------- | --------- | --------|
| `id`        | integer   | not null, primary key |
| `body`      | string    | not null, indexed |
| `link`      | string    | optional |
| `author_id` | integer   | not null, indexed, foreign key |
| `channel_id`| integer   | not null, indexed, foreign key |
| `created_at`| datetime  | not null |
| `updated_at`| datetime  | not null |
* `author_id` references the users table
* `channel_id` references the channels table

## Private Chat
| Column Name | Data Type | Details |
| ----------- | --------- | --------|
| `id`        | integer   | not null, primary key |
| `user_id`   | integer   | not null, indexed, foreign key |
| `created_at`| datetime  | not null |
| `updated_at`| datetime  | not null |
* `user_id` references users table as the 1+ users in a private chat

## Messages
| Column Name      | Data Type | Details |
| -----------      | --------- | --------|
| `id`             | integer   | not null, primary key |
| `body`           | string    | not null, indexed |
| `link`           | string    | optional |
| `author_id`      | integer   | not null, indexed, foreign key |
| `private_chat_id`| integer   | not null, indexed, foreign key |
| `created_at`     | datetime  | not null |
| `updated_at`     | datetime  | not null |
* `author_id` references the users table
* `private_chat_id` references the private chat table
