![Teachables](https://user-images.githubusercontent.com/85316372/152261944-1aaf2a96-9f79-4d87-8e20-9521fdd1a53d.png)

## `users`
| column name | data type | constraints |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| username | varchar | not null |
| email | varchar | not null, unique |
| hashedPassword | varchar | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

## `projects`
| column name | data type | constraints|
|-------------|-----------|------------|
| id | integer | not null, primary key |
| userId | integer | not null |
| title | varchar | not null |
| description | text | not null |
| categoryId | integer | not null |
| views | integer | not null |
| favorites | integer | not null | 
| suppliesText | text | |
| suppliesImage | varchar | |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |
* `userId` references `users` table
* `categoryId` references `categories` table

## `steps`
| column name | data type | constraints |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| projectId | integer | not null |
| stepNumber | integer | not null |
| title | varchar | not null |
| description | text | not null |
| image | varchar | |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |
* `projectId` references `projects` table


## `comments`
| column name | data type | constraints |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| authorId | integer | not null |
| projectId | integer | not null |
| stepId | integer | |
| reply | integer | |
| type | varchar | not null |
| content | text | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |
* `authorId` references `users` table
* `projectId` references `projects` table


## `categories`
| column name | data type | constraints |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| name| varchar | not null |
| description | text | not null |
| image | varchar | |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |