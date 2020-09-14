# Users 

|   column name   | data type |          details          |
|:---------------:|:---------:|:-------------------------:|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| fname           | string    | not null                  |
| lname           | string    | not null                  |
| phone_number    | integer   | not null, indexed, unique |
| date_of_birth   | string    | not null |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on _email_, unique: true
* index on _phone_number_, unique: true
* index on _session_token_, unique: true

# Spots 

| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
| id          | integer   | not null, primary key          |
| name        | string    | not null                       |
| description | string    | not null                       |
| price       | float     | not null                       |
| address     | string    | not null                       |
| booked      | boolean   | not null                       |
| host_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on _host_id_, references users

# Reservations

|  column name  | data type |             details            |
|:-------------:|:---------:|:------------------------------:|
| id            | integer   | not null, primary key          |
| start_date    | datetime  | not null                       |
| end_date      | datetime  | not null                       |
| number_guests | integer   | not null                       |
| max_guests    | integer   | not null                       |
| spot_id       | integer   | not null, indexed, foreign key |
| guest_id      | integer   | not null, indexed, foreign key |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* index on _spot_id_, references spots
* index on _guest_id_, references users

# Reviews

| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
| id          | integer   | not null, primary key          |
| body        | text      | not null                       |
| rating      | integer   | not null                       |
| user_id     | integer   | not null, indexed, foreign key |
| spot_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on _user_id_, references users
* index on _spot_id_, references spots

# Photos

| column name | data type |          details          |
|:-----------:|:---------:|:-------------------------:|
| id          | integer   | not null, primary key     |
| spot_id     | integer   | not null, indexed         |
| photo_url   | string    | not null, indexed, unique |

* index on _spot_id_, references spots
* index on _photo_url_, stored in AWS. 

