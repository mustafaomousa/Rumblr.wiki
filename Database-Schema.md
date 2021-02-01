# Database Schema

***


## User

| Column Name    | Data Type    | Details          |
|----------------|--------------|------------------|
| id             | integer      | pk, not null     |
| username       | varchar(30)  | unique, not null |
| email          | varchar(255) | unique, not null |
| header         | varchar(255) | not null         |
| bio            | varchar(1000)| not null         |
| profilePicture | varchar(255) |                  |
| hashedPassword | binary int   | not null         |

***



## Make

| Column Name    | Data Type    | Details          |
|----------------|--------------|------------------|
| id             | integer      | pk, not null     |
| name           | varchar(30)  | unique, not null |


***


## Model

| Column Name    | Data Type    | Details          |
|----------------|--------------|------------------|
| id             | integer      | pk, not null     |
| name           | varchar(30)  |  not null        |
| makeId         | integer      | fk, not null     |

***


## Like Post join

| Column Name | Data Type   | Details          |
|-------------|-------------|------------------|
| id          | integer     | pk, not null     |
| userId      | integer     | fk, not null     |
| postId      | integer     | fk, not null     |


***


## Tag

| Column Name | Data Type   | Details          |
|-------------|-------------|------------------|
| id          | integer     | pk, not null     |
| name        | varchar(20) | unique, not null |
***


## Post

| Column Name | Data Type | Details      |
|-------------|-----------|--------------|
| id          | integer   | pk, not null |
| title       |varchar(20)|  not null    |
| content     |varchar(99)|  not null    |
| body        |varchar(255)|  not null   |
| makeId      | integer   | fk           |
| modelId     | integer   | fk           |
| userId      | integer   | fk, not null |

***

## Tag Post Join

| Column Name | Data Type   | Details          |
|-------------|-------------|------------------|
| id          | integer     | pk, not null     |
| tagId       | integer     | fk, not null     |
| postId      | integer     | fk, not null     |


***

## Like

| Column Name | Data Type   | Details          |
|-------------|-------------|------------------|
| id          | integer     | pk, not null     |
| userId      | integer     | fk, not null     |
| postId      | integer     | fk, not null     |
