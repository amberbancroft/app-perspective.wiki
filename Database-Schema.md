![](https://i.ibb.co/3RGTLWD/Screen-Shot-2021-05-20-at-2-12-49-PM.png)

Users

| column name | data type | details |
|-------------|-----------|---------|
| id | integer|not null, primary key|
|email|varchar|not null, unique|
|firstName|varchar|not null|
|lasttName|varchar|not null|
|userName| varchar|not null, unique|
|imgUrl| varchar||
|bio| text||
|hashedPassword|varchar|not null, binary string|
|created_at|timestamp|not null|
|updated_at|timestamp|not null|

Photos

| column name | data type | details |
|-------------|-----------|---------|
| id | integer|not null, primary key|
|userId|integer|not null, unique|
|title| varchar|not null, unique|
|imgUrl| varchar|not null|
|created_at|timestamp|not null|
|updated_at|timestamp|not null|

* userId references users table

Albums

| column name | data type | details |
|-------------|-----------|---------|
| id | integer|not null, primary key|
|userId|integer|not null, unique|
|title| varchar|not null, unique|
|description| text||
|created_at|timestamp|not null|
|updated_at|timestamp|not null|

* userId references users table

Comments

| column name | data type | details |
|-------------|-----------|---------|
| id | integer|not null, primary key|
|userId|integer|not null, unique|
|photoId|integer|not null, unique|
|comment| text||
|created_at|timestamp|not null|
|updated_at|timestamp|not null|

* userId references users table
* photoId references photos table

Joins

| column name | data type | details |
|-------------|-----------|---------|
| id | integer|not null, primary key|
|photoId|integer|not null, unique|
|albumId|integer|not null, unique|

* photoId references photos table
* albumId references albums table