# データベースの構成
## データ型
```
data class ImageUrl(
        var uid: String,
        @get:JsonProperty("path_to_file") var pathToFile: String,
        @get:JsonProperty("created_at") var createdAt: Timestamp,
        @get:JsonProperty("updated_at") var updatedAt: Timestamp
) 
```
- サーバの`/home/ec2-user/images/{path_to_file}`にJPEG画像を置く	
- ファイル名は作成日時に由来した名前（もしかしたらかぶる可能性がある？？）

## APIリファレンス（2018.8.23現在）

### GET `/image`
すべての画像URLを取得する

#### Request
None

#### Response
All image URLs

| Parameter | Type | Description |
| -------- | -------- | -------- |
| uId | String | |
| pathToFile | String | |
| createdAt | Date | |
| updatedAt | Date | |

#### テスト例
```
$ curl -X GET http://ec2-52-197-250-179.ap-northeast-1.compute.amazonaws.com/images
```

### GET `/image/id/{id}`
ユーザIDが`{id}`のユーザの画像URLを取得する

#### Request
| Parameter | Type | Description |
| -------- | -------- | -------- |
| id | String | |

#### Response
Image URL whose userId is `{id}`

| Parameter | Type | Description |
| -------- | -------- | -------- |
| uId | String | |
| pathToFile | String | |
| createdAt | Date | |
| updatedAt | Date | |

#### テスト例
```
```

### GET `/image/url/{url}`
URLが`{url}`の画像を取得する

#### Request
| Parameter | Type | Description |
| -------- | -------- | -------- |
| url | String | |

#### Response
Image whose URL is `{url}`

| Parameter | Type | Description |
| -------- | -------- | -------- |
| rawData | ByteArray | |

#### テスト例
```
```

### DELETE `/image/delete/{id}`
ユーザIDが`{id}`のユーザの画像URLを削除する（合わせて画像本体も削除する）

#### Request
| Parameter | Type | Description |
| -------- | -------- | -------- |
| id | String | |

#### Response
None

```
```

### POST `/talk/create/{id}`
ユーザIDが`{id}`のユーザの画像URLを登録する（URLはその作成日時に由来して自動的に割り振られる）

#### Request
| Parameter | Type | Description |
| -------- | -------- | -------- |
| id | String | |
| @RequestParam("file") file | MultipartFile |

#### Response
None

```
```

### PUT `/talk/modify/{id}`
ユーザIDが`{id}`のユーザの画像URLを変更する（URLはその作成日時に由来して更新される）

#### Request
| Parameter | Type | Description |
| -------- | -------- | -------- |
| id | String | |
| @RequestParam("file") file | MultipartFile |

#### Response
None

```
```

# サーバ構築
```
> CREATE DATABASE IF NOT EXISTS media_info DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;

> USE media_info;
> CREATE TABLE media_info.images (
    uid varchar(255) COLLATE utf8mb4_bin NOT NULL,
    path_to_file varchar(255) COLLATE utf8mb4_bin NOT NULL,
    created_at timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    updated_at timestamp NOT NULL DEFAULT '2018-01-01 00:00:00'
  ) ENGINE = InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin;

> GRANT ALL PRIVILEGES ON media_info.* TO dbuser@'localhost' IDENTIFIED BY 'lineschool'; // 重要
> COMMIT;
```
- `raw_data`を`path_to_file`に変更し，画像をテーブルに置くのではなく，画像としてサーバに保存することにする（2018/08/21）
- `fileName`の代わりに`uid`を追加．ユーザidで画像と紐付けることにする（2018/08/21）
- `id`を削除し，`created_at`と`updated_at`を追加（2018/08/23）
