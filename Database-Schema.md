# `Users`
|Column Name   | Data Type  |  Information |
|---|---|---|
| `id`  | integer  |  not null, primary key|
| `password_digest`  | string   | not null   |
| `session_token`  | string  |not null, unique, indexed   |
| `first name`  | string   |not null   |
| `last name`  | string  |  not null |
| `email`  |string   |not null   |
| `birthday`  |date   | not null  |
|  `zipcode` | integer  |  not null |
|`created_at`   | datetime  | not null  |
|`updated_at`   | datetime  | not null  |

User has many reviews
<br>
Session token indexed
<br>

# `Business Pages`
|Column Name   | Data Type  | Information  |
|---|---|---|
| `id`  | integer  |  not null, primary key|
|  `name` | string   | not null, indexed  |
| `address`  |string   |not null, unique   |
| `state`  | string  | not null  |
|  `city` | string  |not null   |
| `zipcode`  | integer  |not null   |
|`opentime`   |  integer |  not null |
| `closetime`  | integer  | not null  |
| `phone_number`  |string   | not null  |
| `website`  |  string |   |
| `price`   | string  |not null   |
|  `updated_at` |  datetime |not null|
| `categories`  |string   |not null   |
| `latitude `  | float  |not null, indexed   |
| `longitude `  | float  |not null, indexed   |
| `created_at`  | datetime  |not null   |
|  `updated_at` |  datetime |not null|

name, latitude, longitude indexed
<br>
Has many reviews

# `Reviews`
|Column Name   | Data Type  | Information  |
|---|---|---|
| `id`  | integer  |  not null, primary key|
| `ratings`  | integer  |not null   |
| `message`  | text   | not null   |
| `user_id`  |  integer  | not null, foreign key, indexed  |
| `business_id`  | integer   | not null, foreign key, indexed  |
| `created at`  | datetime  | not null   |
| `updated at`  | datetime  | not null  |

User_id and Business_id indexed
<br>
Review belongs to a user
<br>
Review belongs to a business
<br>
User_id foreign key from users table
<br>
Business_id foreign key from businesses table


