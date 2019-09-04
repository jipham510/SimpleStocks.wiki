# Database Schema
## ```users ```
|column name|data type| details|
|-|-|-|
|id|integer|not null, primary key|
|username|string|not null, indexed, unique|
|email|string|not null, indexed, unique|
|password_digest|string|not null|
|balance|float|not null|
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
|created_at|datetime|not null|
|updated_at|datetime|not null|
- index on stock_name, unique: true

## ```watches ```
|column name|data type| details|
|-|-|-|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed, unique|
|stock_name|integer|not null, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|
- index on user_id, unique: true
- index on stock_name, unique: true

## ```deposit ```
|column name|data type| details|
|-|-|-|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed, unique|
|deposit_money|float|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
- index on user_id, unique: true

## ```deposits ```
|column name|data type| details|
|-|-|-|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed, unique|
|deposit_money|float|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
- index on user_id, unique: true

## ```UserBuysStocks ```
|column name|data type| details|
|-|-|-|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed, unique|
|stock|string|not null|
|time_bought|dateTime|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
- index on user_id, unique: true

## ```UserSellsStocks ```
|column name|data type| details|
|-|-|-|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed, unique|
|stock|string|not null|
|time_sells|dateTime|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
- index on user_id, unique: true