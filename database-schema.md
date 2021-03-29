## Users

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| username | string | not null |
| email | string | not null, unique |
| hashedPassword | string | not null |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* User can have many videos
* User can have many Likes
* User can have leave many Comments

## Videos
| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| title | string | not null |
| releaseDate | date | not null |
| video_path | string | not null |
| thumbnail_path | string | nullable, default |
| user_id| integer | not null, foreign key (users.id) |
| category_id | integer | not null, foriegn key (categories.id) |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* Video belongs to one User
* Video has many Likes
* Video has many Comments
* Video has one Category

## Likes
| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| user_Id | integer | not null, foreign key (users.id) |
| video_Id | integer | not null, foreign key (videos.id) |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* Likes belongs to a User
* Likes belongs to a video

## Dislikes
| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| user_Id | integer | not null, foreign key (users.id) |
| video_Id | integer | not null, foreign key (videos.id) |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* Likes belongs to a User
* Likes belongs to a video

## Follows
| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| channel_id | integer | not null, foreign key (users.id) |
| follower_id | integer | not null, foreign key (users.id) |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* Follow belongs to a User


## Categories 
| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| name | string | not null |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* Genre can have many videos

## Comments
| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| content | text | not null |
| user_id | integer | not null, foreign key (users.id) |
| video_id | integer | not null, foreign key (videos.id) |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* Comments belongs to a User
* Comments belongs to a Video