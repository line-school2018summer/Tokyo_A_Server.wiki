# !!! temporary !!!
```
> CREATE DATABASE IF NOT EXISTS media_info DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;

> USE media_info;
> CREATE TABLE media_info.images (
    id bigint(13) NOT NULL,
    file_name varchar(255) COLLATE utf8mb4_bin NOT NULL,
    raw_data LONGBLOB NOT NULL
  ) ENGINE = InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin;

> ALTER TABLE media_info.images ADD PRIMARY KEY (id);
> ALTER TABLE media_info.images MODIFY id bigint(13) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=0;
```
