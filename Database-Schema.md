# `Users`
|Column Name   | Data Type  |  Information |
|---|---|---|
| `id`  | integer  |  not null, primary key|
| `password_digest`  | string   | not null   |
| `session_token`  | string  |not null, unique   |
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

# `Business Pages`
|Column Name   | Data Type  | Information  |
|---|---|---|
| `id`  | integer  |  not null, primary key|
|  `name` | string   | not null  |
| `address`  |string   |not null, unique   |
| `state`  | string  | not null  |
|  `city` | string  |not null   |
| `zipcode`  | integer  |not null   |
|`opentime`   |  integer |  not null |
| `closetime`  | integer  | not null  |
| `phone_number`  |string   | not null  |
| `website`  |  string |   |
| `price`   | string  |not null   |
| `longitude`  |float   |not null   |
| `latitude `  | float  |not null   |
| `created_at`  | datetime  |not null   |
|  `updated_at` |  datetime |not null|

Name, longitude, latitude indexed
<br>
Has many categories
<br>
Has many reviews

# `Reviews`
|Column Name   | Data Type  | Information  |
|---|---|---|
| `id`  | integer  |  not null, primary key|
| `ratings`  | integer  |not null   |
| `message`  | text   | not null   |
| `user_id`  |  integer  | not null, foreign key  |
| `business_id`  | integer   | not null, foreign key  |
| `created at`  | datetime  | not null   |
| `updated at`  | datetime  | not null  |

Review belongs to a user
<br>
Review belongs to a business
<br>
User ID and Business ID Indexed

# `Categories`
|Column Name   | Data Type  | Information  |
|---|---|---|
| `id`  | integer  |  not null, primary key|
| `name`  | string  |not null   |
| `created at`  | datetime  | not null   |
| `updated at`  | datetime  | not null  |

Category has many business pages

# `Business-Categories`
|Column Name   | Data Type  | Information  |
|---|---|---|
| `id`  | integer  |  not null, primary key|
| `category_id`  | integer  |  not null, primary key|
| `business_id`  | integer  |not null   |
| `created at`  | datetime  | not null   |
| `updated at`  | datetime  | not null  |

Joins table for Business/Category
<br> 
Business ID and Category ID indexed