# !!! temporary !!!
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
