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
empty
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
```
empty
```

### DELETE `/friend/delete/{userId}/{friendId}`
`{userId}`から見た`{friendId}`をフレンド登録抹消する

#### Request
| Parameter | Type | Description |
| -------- | -------- | -------- |
| userId | String | |
| friendId | String | |

#### Response
Deleted friend list

| Parameter | Type | Description |
| -------- | -------- | -------- |
| userId | String | |
| friendId | String | |
| RoomId | Long | |
| createdAt | Date | |
| updatedAt | Date | |

```
empty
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

```
empty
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
