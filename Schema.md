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
* has many channels
* has many direct messages
* has many messages


#Messages

| column name| datatypes|details| 
|------------|------------|---|
|id|bigint| not null, primary key|
|body| text| not null|
|channel_id| integer| not null, foreign key|
|sender_id| integer| not null, foreign key|
|parent_message_id| integer| not null, foreign key|
|created_at | datetime| not null
|updated_at| datetime| notnull

* includes a body
* has many channels
* has one sender
* has one parent message


#Channels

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
* has many admins


#direct_messages
| column name| datatypes|details| 
|------------|------------|---|
|id|bigint| not null, primary key|
|created_at | datetime| not null
|updated_at| datetime| notnull

*belongs to a user

