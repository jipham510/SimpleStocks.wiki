# Database Schema
## ```users ```
|column name|data type| details|
|-|-|-|
|id|integer|not null, primary key|
|username|string|not null, indexed, unique|
|email|string|not null, indexed, unique|
|password_digest|string|not null|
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
|stock_name|string|not null|
|ticker|string|not null, indexed, unique
|description|text|not null|
|number_of_shares|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
- index on ticker, unique: true

## ```watches ```
|column name|data type| details|
|-|-|-|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed|
|stock_id|integer|not null, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|
- ```user_id``` references ```users```
- ```stock_id``` references ```stocks```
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
- ```user_id``` references ```users```
- index on user_id

## ```orders ```
|column name|data type| details|
|-|-|-|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed|
|stock_id|integer|not null,indexed|
|order_type|string|not null|
|price_bought|float|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
- ```user_id``` references ```users```
- ```stock_id``` references ```stocks```
- index on user_id
- index on stock_id

## ```portfolio_snapshot ```
|column name|data type| details|
|-|-|-|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed|
|balance|float|not null, indexed|
|snapshot_date|date|not null|
|price_bought|float|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
- ```user_id``` references ```users```
- index on user_id
