# データベースの構成

## データ型
### フレンド情報
```
data class Friend(
        var userId: String,
        var friendId: String,
        var roomId: Long,
        @get:JsonProperty("created_at") var createdAt: Timestamp,
        @get:JsonProperty("updated_at") var updatedAt: Timestamp
)
```

## APIリファレンス（2018.8.21現在）

## Friend関連
### GET `/friend`
すべてのフレンド情報を取得する

#### Request
None

#### Response
All friend data

| Parameter | Type | Description |
| -------- | -------- | -------- |
| userId | String | |
| senderId | String | |
| roomId | Long | |
| createdAt | Date | |
| updatedAt | Date | |

#### テスト例
```
$ curl -X GET http://ec2-52-197-250-179.ap-northeast-1.compute.amazonaws.com/friend
[{"userId":"testA","friendId":"testB","roomId":100,"created_at":"2018-08-21T12:38:24.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
{"userId":"testA","friendId":"testC","roomId":200,"created_at":"2018-08-21T12:39:11.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
{"userId":"testB","friendId":"testC","roomId":300,"created_at":"2018-08-21T12:39:19.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
{"userId":"testD","friendId":"testA","roomId":400,"created_at":"2018-08-21T12:55:01.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"}]
```

### GET `/friend/{userId}`
`{userId}`から見たすべてのフレンド情報を取得する

#### Request
None

#### Response
All friend data for `{userId}`

| Parameter | Type | Description |
| -------- | -------- | -------- |
| userId | String | |
| friendId | String | |
| RoomId | Long | |
| createdAt | Date | |
| updatedAt | Date | |

#### テスト例
GET `/friend`のテスト例から
```
$ curl -X GET http://ec2-52-197-250-179.ap-northeast-1.compute.amazonaws.com/friend/testA
[{"userId":"testA","friendId":"testB","roomId":100,"created_at":"2018-08-21T12:38:24.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
{"userId":"testA","friendId":"testC","roomId":200,"created_at":"2018-08-21T12:39:11.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"}]
```

### DELETE `/friend/delete/{userId}/{friendId}`
`{userId}`から見た`{friendId}`をフレンド登録抹消する

#### Request
| Parameter | Type | Description |
| -------- | -------- | -------- |
| userId | String | |
| friendId | String | |

#### Response
None

#### テスト例
GET `/friend`のテスト例から
```
$ curl -X DELETE http://ec2-52-197-250-179.ap-northeast-1.compute.amazonaws.com/friend/delete/testD/testA
$ curl -X GET http://ec2-52-197-250-179.ap-northeast-1.compute.amazonaws.com/friend
[{"userId":"testA","friendId":"testB","roomId":100,"created_at":"2018-08-21T12:38:24.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
{"userId":"testA","friendId":"testC","roomId":200,"created_at":"2018-08-21T12:39:11.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
{"userId":"testB","friendId":"testC","roomId":300,"created_at":"2018-08-21T12:39:19.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"}]
```

### POST `/friend/{userId}/{friendId}/{roomId}`
`{userId}`に対して`{friendId}`をフレンド登録する

#### Request
| Parameter | Type | Description |
| -------- | -------- | -------- |
| userId | String | |
| friendId | String |
| roomId | Long |

#### Response
None

#### テスト例
DELETE `/friend/delete/{userId}/{friendId}`のテスト例から
```
$ curl -X POST http://ec2-52-197-250-179.ap-northeast-1.compute.amazonaws.com/friend/add/testE/testB/500
$ curl -X GET http://ec2-52-197-250-179.ap-northeast-1.compute.amazonaws.com/friend
[{"userId":"testA","friendId":"testB","roomId":100,"created_at":"2018-08-21T12:38:24.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
{"userId":"testA","friendId":"testC","roomId":200,"created_at":"2018-08-21T12:39:11.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
{"userId":"testB","friendId":"testC","roomId":300,"created_at":"2018-08-21T12:39:19.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
{"userId":"testE","friendId":"testB","roomId":500,"created_at":"2018-08-21T13:13:33.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"}]
```
## サーバ構築
```
> CREATE DATABASE IF NOT EXISTS friend_info DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;

> USE friend_info;
> create table friends (
    user_id varchar(255) COLLATE utf8mb4_bin NOT NULL,
    friend_id varchar(255) COLLATE utf8mb4_bin NOT NULL,
    room_id bigint(13) NOT NULL,
    created_at timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    updated_at timestamp NOT NULL DEFAULT '2018-01-01 00:00:00'
  ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin;

> GRANT ALL PRIVILEGES ON friend_info.* TO dbuser@'localhost' IDENTIFIED BY 'lineschool'; // 重要
> COMMIT;
```
