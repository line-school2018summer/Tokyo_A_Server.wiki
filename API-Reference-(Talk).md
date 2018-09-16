# データベースの構成

## データ型
### トーク情報
```
data class Talk(
        @get:JsonProperty("talk_id") var talkId: Long,
        @get:JsonProperty("sender_id") var senderId: String,
        @get:JsonProperty("room_id") var roomId: String,
        var text: String,
        @get:JsonProperty("num_read") var numRead: Long,
        @get:JsonProperty("created_at") var createdAt: Timestamp,
        @get:JsonProperty("updated_at") var updatedAt: Timestamp
)
```

## APIリファレンス（2018.8.18現在）

## Talk関連
### GET `/talk`
すべてのトーク情報を取得する

#### Request
None

#### Response
All talk data

| Parameter | Type | Description |
| -------- | -------- | -------- |
| talkId | Long | |
| senderId | String | |
| roomId | String | |
| createdAt | Date | |
| updatedAt | Date | |

#### テスト例
```
$ curl -X GET http://ec2-52-197-250-179.ap-northeast-1.compute.amazonaws.com/talk
[{"talkId":1,"senderId":"hoge","roomId":10,"text":"hello kotlin!","numRead":0,"createdAt":"2018-08-17T07:44:19.000+0000","updatedAt":"2018-01-01T00:00:00.000+0000"},
 {"talkId":2,"senderId":"foo","roomId":10,"text":"hello java!","numRead":0,"createdAt":"2018-08-17T07:44:48.000+0000","updatedAt":"2018-01-01T00:00:00.000+0000"},
 {"talkId":3,"senderId":"piyo","roomId":10,"text":"hello lisp!","numRead":0,"createdAt":"2018-08-17T07:45:43.000+0000","updatedAt":"2018-01-01T00:00:00.000+0000"},
 {"talkId":4,"senderId":"foo","roomId":10,"text":"hello python!","numRead":0,"createdAt":"2018-08-17T07:47:16.000+0000","updatedAt":"2018-01-01T00:00:00.000+0000"}]
```

### GET `/talk/{roomId}/{sinceTalkId}`
`{roomId}`に送信された`{sinceTalkId}`以降のすべてのトーク情報を取得する

#### Request
| Parameter | Type | Description |
| -------- | -------- | -------- |
| roomId | String | |
| sinceTalkId | Long | |

#### Response
All talk data after `{sinceTalkId}` sent to `{roomId}`

| Parameter | Type | Description |
| -------- | -------- | -------- |
| talkId | Long | |
| senderId | String | |
| roomId | String | |
| createdAt | Date | |
| updatedAt | Date | |

#### テスト例
```
$ curl -X GET http://ec2-52-197-250-179.ap-northeast-1.compute.amazonaws.com/talk/10/0
[{"talkId":1,"senderId":"hoge","roomId":10,"text":"hello kotlin!","numRead":0,"createdAt":"2018-08-17T07:44:19.000+0000","updatedAt":"2018-01-01T00:00:00.000+0000"},
 {"talkId":2,"senderId":"foo","roomId":10,"text":"hello java!","numRead":0,"createdAt":"2018-08-17T07:44:48.000+0000","updatedAt":"2018-01-01T00:00:00.000+0000"},
 {"talkId":3,"senderId":"piyo","roomId":10,"text":"hello lisp!","numRead":0,"createdAt":"2018-08-17T07:45:43.000+0000","updatedAt":"2018-01-01T00:00:00.000+0000"},
 {"talkId":4,"senderId":"foo","roomId":10,"text":"hello python!","numRead":0,"createdAt":"2018-08-17T07:47:16.000+0000","updatedAt":"2018-01-01T00:00:00.000+0000"}]

$ curl -X GET http://ec2-52-197-250-179.ap-northeast-1.compute.amazonaws.com/talk/10/2
[{"talkId":3,"senderId":"piyo","roomId":10,"text":"hello lisp!","numRead":0,"createdAt":"2018-08-17T07:45:43.000+0000","updatedAt":"2018-01-01T00:00:00.000+0000"},
 {"talkId":4,"senderId":"foo","roomId":10,"text":"hello python!","numRead":0,"createdAt":"2018-08-17T07:47:16.000+0000","updatedAt":"2018-01-01T00:00:00.000+0000"}]
```

### DELETE `/talk/delete/before/{talkId}`
`{talkId}`以前のトーク情報を削除する

#### Request
| Parameter | Type | Description |
| -------- | -------- | -------- |
| talkId | Long | |

#### Response
Deleted Talk List

| Parameter | Type | Description |
| -------- | -------- | -------- |
| talkId | Long | |
| senderId | String | |
| roomId | String | |
| createdAt | Date | |
| updatedAt | Date | |

```
$ curl -X DELETE http://theast-1.compute.amazonaws.com/talk/delete/before/3
[{"talkId":1,"senderId":"hoge","roomId":10,"text":"hello kotlin!","numRead":0,"createdAt":"2018-08-17T07:44:19.000+0000","updatedAt":"2018-01-01T00:00:00.000+0000"},
 {"talkId":2,"senderId":"foo","roomId":10,"text":"hello java!","numRead":0,"createdAt":"2018-08-17T07:44:48.000+0000","updatedAt":"2018-01-01T00:00:00.000+0000"},
 {"talkId":3,"senderId":"piyo","roomId":10,"text":"hello lisp!","numRead":0,"createdAt":"2018-08-17T07:45:43.000+0000","updatedAt":"2018-01-01T00:00:00.000+0000"}]

$ curl -X GET http://ec2-52-197-250-179.ap-northeast-1.compute.amazonaws.com/talk
[{"talkId":4,"senderId":"foo","roomId":10,"text":"hello python!","numRead":0,"createdAt":"2018-08-17T07:47:16.000+0000","updatedAt":"2018-01-01T00:00:00.000+0000"}]
```

### POST `/talk/{senderId}/{roomId}/{text}`
`{senderId}`から`{roomId}`に対して`{text}`の内容のトーク情報を登録する

#### Request
| Parameter | Type | Description |
| -------- | -------- | -------- |
| senderId | String | |
| roomId | String |
| text | String |

#### Response
None

```
$ curl -X GET http://ec2-52-197-250-179.ap-northeast-1.compute.amazonaws.com/talk
[{"talkId":4,"senderId":"foo","roomId":10,"text":"hello python!","numRead":0,"createdAt":"2018-08-17T07:47:16.000+0000","updatedAt":"2018-01-01T00:00:00.000+0000"}]

$ curl -X POST http://ec2-52-197-250-179.ap-northeast-1.compute.amazonaws.com/talk/create/hoge/10/hello%20kotlin!

$ curl -X GET http://ec2-52-197-250-179.ap-northeast-1.compute.amazonaws.com/talk
[{"talkId":4,"senderId":"foo","roomId":10,"text":"hello python!","numRead":0,"createdAt":"2018-08-17T07:47:16.000+0000","updatedAt":"2018-01-01T00:00:00.000+0000"},
 {"talkId":5,"senderId":"hoge","roomId":10,"text":"hello kotlin!","numRead":0,"createdAt":"2018-08-18T08:41:21.000+0000","updatedAt":"2018-01-01T00:00:00.000+0000"}]
```
## サーバ構築
```
> CREATE DATABASE IF NOT EXISTS talk_info DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;

> USE talk_info;
> create table talks (
    talk_id bigint(13) NOT NULL,
    sender_id varchar(255) COLLATE utf8mb4_bin NOT NULL,
    room_id varchar(255) COLLATE utf8mb4_bin NOT NULL,
    text varchar(255) COLLATE utf8mb4_bin NOT NULL,
    num_read bigint(13) NOT NULL DEFAULT 0,
    created_at timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    updated_at timestamp NOT NULL DEFAULT '2018-01-01 00:00:00'
  ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin;

> ALTER TABLE talk_info.talks ADD PRIMARY KEY (talk_id);
> ALTER TABLE talk_info.talks MODIFY talk_id bigint(13) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=0;

> GRANT ALL PRIVILEGES ON talk_info.* TO dbuser@'localhost' IDENTIFIED BY 'lineschool'; // 重要
> COMMIT;
```
- data classの命名変更に伴い，データベース側の命名も変更（2018/08/19）
- dbでの変数名にはcamel caseは使わないとのこと([参照](https://qiita.com/genzouw/items/35022fa96c120e67c637))なので，snake caseに変更（2018/08/19）
- roomIdの型をLongからStringに変更（2018/09/16）
