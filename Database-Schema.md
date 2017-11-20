# users


| column name | data type | details |
| :------------ |:--------------|:------|
| id | integer | not null, primary key |
| username | string | not null |
| display_name | string | |
| img_url | string | not null, default: "default_avatar.svg"|
| password_digest | string | not null |
| session_token | string | not null |
| created_at | datetime | not null |
| udpated_at | datetime | not null |

2. rooms

| column name | data type | details |
| :------------ |:--------------|:------|
| id | integer | not null, primary key|
| user_id | integer | not null |
| room_id | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

2. channels
3. subscriptions 
4. messages
5. notifications