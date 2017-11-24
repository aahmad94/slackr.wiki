## users

| column name | data type | details |
| :------------ |:--------------|:------|
| id | integer | not null, indexed, primary key |
| email | string | not null, indexed, unique |
| display_name | string | not null, indexed, unique |
| img_url | string | not null |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| udpated_at | datetime | not null |

* ```has many :messages```
* ```has_many :channels through: :channel_subscriptions```
* ```has_many :directmessages through: :directmessages_subscription```


## channels

| column name | data type | details |
|:------------ |:--------------|:------|
| id | integer | not null, primary key|
| name | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* ```has_many :subscribers through: :channel_subscriptions```
* ```has_many :messages, as: :interface```

## channel_subscriptions 

| column name | data type | details
|:------------ |:--------------|:------|
| id | integer | not null, primary key|
| user_id | integer | not null, indexed, foreign_key |
| channel_id | integer | not null, indexed, foreign_key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* ```add_index :channel_subscriptions, [:user_id, channel_id], unique: true```

## directmessages

| column name | data type | details |
| :------------ |:--------------|:------|
| id | integer | not null, indexed, primary key|
| name | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* ```has_many :subscribers through: :directmessages_subscriptions```
* ```has_many :messages, as: :interface```

## directmessages_subscriptions 

| column name | data type | details |
|:------------ |:--------------|:------|
| id | integer | not null, primary key|
| user_id | integer | not null, indexed, foreign_key |
| directmessage_id | integer | not null, indexed, foreign_key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* ```add_index :directmessages_subscriptions, [:user_id, directmessages_id], unique: true```

## messages

| column name | data type | details |
|:------------ |:--------------|:------|
| id | integer | not null, primary key|
| user_id | integer | not null |
| body | string | not null |
| interface | reference | polymorphic, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* ```belongs_to :user```
* ```belongs_to :interface, polymorphic: true```