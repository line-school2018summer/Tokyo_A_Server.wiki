# !!! temporary !!!
```
> CREATE DATABASE IF NOT EXISTS media_info DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;

> USE media_info;
> CREATE TABLE media_info.images (
    id bigint(13) NOT NULL,
    uid varchar(255) COLLATE utf8mb4_bin NOT NULL,
    path_to_file varchar(255) COLLATE utf8mb4_bin NOT NULL
  ) ENGINE = InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin;

> ALTER TABLE media_info.images ADD PRIMARY KEY (id);
> ALTER TABLE media_info.images MODIFY id bigint(13) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=0;

> GRANT ALL PRIVILEGES ON media_info.* TO dbuser@'localhost' IDENTIFIED BY 'lineschool'; // 重要
> COMMIT;
```
- `raw_data`を`path_to_file`に変更し，画像をテーブルに置くのではなく，画像としてサーバに保存することにする（2018/08/21）
- `fileName`の代わりに`uid`を追加．ユーザidで画像と紐付けることにする（2018/08/21）
