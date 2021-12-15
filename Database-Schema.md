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

user has many reviews
<br>
session_token indexed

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

name, longitude, latitude indexed
<br>
has many categories
<br>
has many reviews
