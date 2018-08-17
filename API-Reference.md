# データベースの構成

## データ型
### ユーザ情報
```
data class UserProfile(
        var id: String,
        var name: String,
        @get:JsonProperty("createdAt") var createdAt: Timestamp,
        @get:JsonProperty("updatedAt") var updatedAt: Timestamp
)
```
- `updated_at`を`updatedAt`に変更（2018/08/18）

## APIリファレンス（2018.8.14現在）

### GET `/user`
テーブル内のすべてのユーザを取得する

#### Request
None

#### Response
All UserProfiles in the table

| Parameter | Type | Description |
| -------- | -------- | -------- |
| id | String | |
| name | String | |
| created_at | Date | |
| updated_at | Date | |

#### テスト例
```
$ curl -X GET http://ec2-52-197-250-179.ap-northeast-1.compute.amazonaws.com/user
[{"id":"fjalkcmipizx","name":"hogehoge","created_at":"2018-08-14T05:55:11.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
 {"id":"9xmdsm9fqoij","name":"fugafuga","created_at":"2018-08-14T05:55:26.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
 {"id":"mfalckj09iqw","name":"piyopiyo","created_at":"2018-08-14T05:55:41.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
 {"id":"3cimjdsflmca","name":"gehogeho","created_at":"2018-08-14T05:56:03.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"}]
```

### GET `/user/id/{id}`
idが`{id}`と一致するユーザを取得する

#### Request
| Parameter | Type | Description |
| -------- | -------- | -------- |
| id | String | |

#### Response
Unique UserProfile whose id is `{id}`

| Parameter | Type | Description |
| -------- | -------- | -------- |
| id | String | |
| name | String | |
| created_at | Date | |
| updated_at | Date | |

#### テスト例
```
$ curl -X GET http://ec2-52-197-250-179.ap-northeast-1.compute.amazonaws.com/user/id/mfalckj09iqw
{"id":"mfalckj09iqw","name":"piyopiyo","created_at":"2018-08-14T05:55:41.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"}
```

### GET `/user/name/{name}`
ユーザ名が`{user}`と一致するユーザを取得する

#### Request
| Parameter | Type | Description |
| -------- | -------- | -------- |
| name | String | |

#### Response
List of UserProfiles whose names are `{name}`

| Parameter | Type | Description |
| -------- | -------- | -------- |
| id | String | |
| name | String | |
| created_at | Date | |
| updated_at | Date | |

#### テスト例
```
$ curl -X GET http://ec2-52-197-250-179.ap-northeast-1.compute.amazonaws.com/user/name/hogehoge
[{"id":"fjalkcmipizx","name":"hogehoge","created_at":"2018-08-14T05:55:11.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"}]
```

### GET `/user/likelyname/{name}`
似た名前のユーザ（ユーザ名に`{name}`が含まれるユーザ）を取得する

#### Request
| Parameter | Type | Description |
| -------- | -------- | -------- |
| name | String | |

#### Response
List of UserProfiles whose names include `{name}`

| Parameter | Type | Description |
| -------- | -------- | -------- |
| id | String | |
| name | String | |
| created_at | Date | |
| updated_at | Date | |

#### テスト例
```
$ curl -X GET http://ec2-52-197-250-179.ap-northeast-1.compute.amazonaws.com/user/likelyname/hoge
[{"id":"fjalkcmipizx","name":"hogehoge","created_at":"2018-08-14T05:55:11.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
 {"id":"3cimjdsflmca","name":"gehogeho","created_at":"2018-08-14T05:56:03.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"}]
```

### POST `/user/create/{id}/{name}`
`{id}`と`{name}`で定義されるユーザを追加する

#### Request
| Parameter | Type | Description |
| -------- | -------- | -------- |
| id | String | |
| name | String | |

#### Response
None (Temporary)

#### テスト例
```
$ curl -X GET http://ec2-52-197-250-179.ap-northeast-1.compute.amazonaws.com/user
[{"id":"fjalkcmipizx","name":"hogehoge","created_at":"2018-08-14T05:55:11.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
 {"id":"9xmdsm9fqoij","name":"fugafuga","created_at":"2018-08-14T05:55:26.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
 {"id":"mfalckj09iqw","name":"piyopiyo","created_at":"2018-08-14T05:55:41.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
 {"id":"3cimjdsflmca","name":"gehogeho","created_at":"2018-08-14T05:56:03.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"}]

$ curl -X POST http://ec2-52-197-250-179.ap-northeast-1.compute.amazonaws.com/user/create/109oicmls8cf/foofoo

$ curl -X GET http://ec2-52-197-250-179.ap-northeast-1.compute.amazonaws.com/user
[{"id":"fjalkcmipizx","name":"hogehoge","created_at":"2018-08-14T05:55:11.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
 {"id":"9xmdsm9fqoij","name":"fugafuga","created_at":"2018-08-14T05:55:26.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
 {"id":"mfalckj09iqw","name":"piyopiyo","created_at":"2018-08-14T05:55:41.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
 {"id":"3cimjdsflmca","name":"gehogeho","created_at":"2018-08-14T05:56:03.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
 {"id":"109oicmls8cf","name":"foofoo","created_at":"2018-08-14T06:01:10.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"}]
```

### PUT `/user/modify/{id}/{name}`
idが`{id}`のユーザのユーザ名を`{name}`に変更する

#### Request
| Parameter | Type | Description |
| -------- | -------- | -------- |
| id | String | |
| name | String | |

#### Response
None (Temporary)

#### テスト例
```
$ curl -X GET http://ec2-52-197-250-179.ap-northeast-1.compute.amazonaws.com/user
[{"id":"fjalkcmipizx","name":"hogehoge","created_at":"2018-08-14T05:55:11.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
 {"id":"9xmdsm9fqoij","name":"fugafuga","created_at":"2018-08-14T05:55:26.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
 {"id":"mfalckj09iqw","name":"piyopiyo","created_at":"2018-08-14T05:55:41.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
 {"id":"3cimjdsflmca","name":"gehogeho","created_at":"2018-08-14T05:56:03.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
 {"id":"109oicmls8cf","name":"foofoo","created_at":"2018-08-14T06:01:10.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"}]

$ curl -X PUT http://ec2-52-197-250-179.ap-northeast-1.compute.amazonaws.com/user/modify/fjalkcmipizx/barbar

$ curl -X GET http://ec2-52-197-250-179.ap-northeast-1.compute.amazonaws.com/user
[{"id":"fjalkcmipizx","name":"barbar","created_at":"2018-08-14T06:03:16.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
 {"id":"9xmdsm9fqoij","name":"fugafuga","created_at":"2018-08-14T05:55:26.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
 {"id":"mfalckj09iqw","name":"piyopiyo","created_at":"2018-08-14T05:55:41.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
 {"id":"3cimjdsflmca","name":"gehogeho","created_at":"2018-08-14T05:56:03.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
 {"id":"109oicmls8cf","name":"foofoo","created_at":"2018-08-14T06:01:10.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"}]
```

### DELETE `/user/delete/{id}`
idが`{id}`と一致するユーザを削除する

#### Request
| Parameter | Type | Description |
| -------- | -------- | -------- |
| id | String | |

#### Response
Deleted UserProfile

| Parameter | Type | Description |
| -------- | -------- | -------- |
| id | String | |
| name | String | |
| created_at | Date | |
| updated_at | Date | |

#### テスト例
```
$ curl -X GET http://ec2-52-197-250-179.ap-northeast-1.compute.amazonaws.com/user
[{"id":"fjalkcmipizx","name":"barbar","created_at":"2018-08-14T06:03:16.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
 {"id":"9xmdsm9fqoij","name":"fugafuga","created_at":"2018-08-14T05:55:26.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
 {"id":"mfalckj09iqw","name":"piyopiyo","created_at":"2018-08-14T05:55:41.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
 {"id":"3cimjdsflmca","name":"gehogeho","created_at":"2018-08-14T05:56:03.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
 {"id":"109oicmls8cf","name":"foofoo","created_at":"2018-08-14T06:01:10.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"}]

$ curl -X DELETE http://ec2-52-197-250-179.ap-northeast-1.compute.amazonaws.com/user/delete/3cimjdsflmca
{"id":"3cimjdsflmca","name":"gehogeho","created_at":"2018-08-14T05:56:03.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"}

$ curl -X GET http://ec2-52-197-250-179.ap-northeast-1.compute.amazonaws.com/user
[{"id":"fjalkcmipizx","name":"barbar","created_at":"2018-08-14T06:03:16.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
 {"id":"9xmdsm9fqoij","name":"fugafuga","created_at":"2018-08-14T05:55:26.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
 {"id":"mfalckj09iqw","name":"piyopiyo","created_at":"2018-08-14T05:55:41.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"},
 {"id":"109oicmls8cf","name":"foofoo","created_at":"2018-08-14T06:01:10.000+0000","updated_at":"2018-01-01T00:00:00.000+0000"}]
```

