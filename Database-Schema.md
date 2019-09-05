# Database Schema
## ```users ```
|column name|data type| details|
|-|-|-|
|id|integer|not null, primary key|
|username|string|not null, indexed, unique|
|email|string|not null, indexed, unique|
|password_digest|string|not null|
|balance|float|not null|
|first_name|string|not null|
|last_name|string|not null|
|session_token|string|not null, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|
- index on username, unique: true
- index on email, unique: true
- index on session_token, unique: true


## ```stocks ```
|column name|data type| details|
|-|-|-|
|id|integer|not null, primary key|
|stock_name|string|not null, indexed, unique|
|description|text|not null|
|price|float|not null|
|number_of_shares|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
- index on stock_name, unique: true

## ```watches ```
|column name|data type| details|
|-|-|-|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed|
|stock_id|integer|not null, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|
- index on user_id
- index on stock_id

## ```deposits ```
|column name|data type| details|
|-|-|-|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed|
|deposit_money|float|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
- index on user_id

## ```Orders ```
|column name|data type| details|
|-|-|-|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed|
|stock_id|integer|not null,indexed|
|date_bought|date|not null|
|price_bought|float|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
- index on user_id
- index on stock_id

