# Users

| column name| datatypes|details| 
|------------|------------|---|
|id   | bigint| not null, primary key  |  
|email  |  string | not null, indexed, unique  |
|username| string | not null, indexed, unique  | 
|password_digest|  string|  not null | 
|session token| string  | not null, indexed, unique |       
|created_at | datetime| not null
|updated_at| datetime| notnull

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true 

## Associations
* has many channels
* has many direct messages
* has many workspace
* has many workspace_subscriptions
* has many messages


# Channels

| column name| datatypes|details| 
|------------|------------|---|
|id|bigint| not null, primary key|
|type|string|not null|
|name|string||
|description|text||
|private| boolean||
|admin_id| integer| not null, foreign key|
|created_at | datetime| not null
|updated_at| datetime| notnull


* includes type: not null
* optional name and description
* private or public

## Associations
* belongs to workplace
* belongs to admin
* has many users
* has many messages


# Messages
| column name| datatypes|details| 
|------------|------------|---|
|id|bigint| not null, primary key|
|body| text| not null|
|sender_id| references| not null
|message|
|message_type_id| references| not null
|message_type| string| not null
|created_at | datetime| not null
|updated_at| datetime| notnull

## Associations
* belongs to a sender
* belongs to type, polymorphic
* type: channel, direct message, group message

# Workplace
| column name| datatypes|details| 
|------------|------------|---|
|id|bigint| not null, primary key|
|name| string| not null
|url| string|not null
|admin_id| references|not null
|workplace_id|references| not null
|created_at | datetime| not null
|updated_at| datetime| notnull


## Associations

* belongs to an admin
* belongs to workplace
* has many channel
* has many messages
* has many users
* has many workplace subscription

# Subscription
| column name| datatypes|details| 
|------------|------------|---|
|id|bigint| not null, primary key|
|type_id|references| not 
|type|string| not null
|channel_id|references| not null
|created_at | datetime| not null
|updated_at| datetime| not null

## Association
* belongs to workplace
* belongs to type: channel, workplace, direct message, group message

# Direct Message
| column name| datatypes|details| 
|------------|------------|---|
|id|bigint| not null, primary key|
|workplace_id|references| not null
|created_at | datetime| not null
|updated_at| datetime| not null

# Associations
* belongs to workplace
* has many users
* has many subscribers
* has many messages
* amount of users: 2 


# Group Message
| column name| datatypes|details| 
|------------|------------|---|
|id|bigint| not null, primary key|
|workplace_id|references| not null
|created_at | datetime| not null
|updated_at| datetime| not null

# Associations
* belongs to workplace
* has many users
* has many subscribers
* has many messages




