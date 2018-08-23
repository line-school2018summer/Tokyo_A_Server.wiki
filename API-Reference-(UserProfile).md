# データベースの構成

## データ型
### ユーザ情報
```
data class UserProfile(
        var id: String,
        var name: String,
        @get:JsonProperty("created_at") var createdAt: Timestamp,
        @get:JsonProperty("updated_at") var updatedAt: Timestamp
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

## サーバ構築
```
> CREATE DATABASE IF NOT EXISTS client_info DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;

> USE client_info;
> CREATE TABLE clients (
    id varchar(255) COLLATE utf8mb4_bin NOT NULL,
    name varchar(255) COLLATE utf8mb4_bin NOT NULL,
    created_at timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    updated_at timestamp NOT NULL DEFAULT '2018-01-01 00:00:00'
  ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin;

> GRANT ALL PRIVILEGES ON client_info.* TO dbuser@'localhost' IDENTIFIED BY 'lineschool'; // 重要
> COMMIT;
```
- data classの命名変更に伴い，データベース側の命名も変更（2018/08/19)
- dbでの変数名にはcamel caseは使わないとのこと([参照](https://qiita.com/genzouw/items/35022fa96c120e67c637))なので，snake caseに変更(元通り)（2018/08/19）

### メモ
```
> CREATE DATABASE IF NOT EXISTS client_info DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;
```
`client_info`という名前のデータベースが存在しなければ作成する．  
デフォルトの文字コードを`utf8mb4`に指定する（日本語に対応）．  
データベース照合順序を`utf8mb4_bin`に指定する．