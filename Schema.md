# Database Schema

## `users`
| column names       | data type      | details         |
| ------------------ |:--------------:| ---------------:|
| `id`                 | integer        | not null, primary key        |
| `first_name`         | string        | not null        |
| `last_name`              | string        | not null        |
| `email`                 | string        | not null, indexed, unique        |
| `password_digest`         | string        | not null        |
| `session_token`                | string        | not null, indexed, unique        |
| `location`        | string        | optional, default: nil


## `kitchens`
| column names       | data type      | details         |
| ------------------ |:--------------:| ---------------:|
| `id`                 | integer        | not null, primary key        |
| `name`       | string        | not null        |
| `cuisine`              | string        | not null       |
| `cost`              | integer        | not null, indexed       |
| `average_rating`                 | integer        | indexed       |
| `number_reviews`        | integer        | default: 0        |
| `address`                 | string        | not null        |
| `city`         | string        | not null, indexed |
| `country`                 | string        | not null, indexed       |
| `phone_number`         | string        | not null |
| `description`         | text        | not null |
| `menu`         | text        | not null |

## `reservations`
| column names       | data type      | details         |
| ------------------ |:--------------:| ---------------:|
| `id`                 | integer        | not null, primary key        |
| `user_id`         | integer        | not null, indexed, foreign key        |
| `kitchen_id`              | integer        |  not null, indexed, foreign key       |
| `time_slot_id`                 | integer        | not null, indexed, foreign key        |
| `date`         | date        | not null, indexed        |
| `party_size`                 | number        | not null        |
| `state`        | string        | indexed, inclusion: { in: [ "cancelled", "fulfilled", "upcoming" ] }|
* index on [:kitchen_id, :user_id, :time_slot_id, :date ], unique: true

## `timeslots`
| column names       | data type      | details         |
| ------------------ |:--------------:| ---------------:|
| `id`                 | integer        | not null, primary key        |
| `day`         | string        | not null        |
| `time`              | time        | not null       |


## `kitchen_timeslot_capacities`
| column names       | data type      | details         |
| ------------------ |:--------------:| ---------------:|
| `id `                | integer        | not null, primary key        |
| `timeslot_id`         | integer        | not null, indexed, foreign key         |
| `kitchen_id`              | integer        |  not null, indexed, foreign key        |
| `capacity`               | integer        | not null      |


## `reviews`
| column names       | data type      | details         |
| ------------------ |:--------------:| ---------------:|
| `id`                 | integer        | not null, primary key        |
| `body`                 | text        | not null        |
| `rating`                 | number        | not null, indexed        |
| `user_id`         | integer        | not null, indexed, foreign key         |
| `kitchen_id`              | integer        |  not null, indexed, foreign key        |


## `favorites` (joint-table)
| column names       | data type      | details         |
| ------------------ |:--------------:| ---------------:|
| `id`                 | integer        | not null, primary key        |
| `user_id`         | integer        | not null, indexed, foreign key         |
| `kitchen_id`              | integer        |  not null, indexed, foreign key        |
