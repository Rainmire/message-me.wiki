# Database Schema

## users

Column Name | Data Type | Details
------------|-----------|-----------
id          | integer   | not null, primary key
displayname | string    | not null, unique, indexed
email       | string    | not null, unique, indexed
password_digest | string | not null
session_token | string  | not null, unique
created_at  | datetime  | not null
updated_at  | datetime  | not null

## conversations

Column Name | Data Type | Details
------------|-----------|-----------
id          | integer   | not null, primary key
title       | string    | not null
created_at  | datetime  | not null
updated_at  | datetime  | not null

## conversation_membership

Column Name | Data Type | Details
------------|-----------|-----------
id          | integer   | not null, primary key
conversation_id | integer | not null, foreign key, indexed
user_id     | integer   | not null, foreign key, indexed
created_at  | datetime  | not null
updated_at  | datetime  | not null

## messages

Column Name | Data Type | Details
------------|-----------|-----------
id          | integer   | not null, primary key
body        | text      | not null
author_id   | integer   | not null, foreign key, indexed
conversation_id | integer | not null, foreign key, indexed
created_at  | datetime  | not null
updated_at  | datetime  | not null