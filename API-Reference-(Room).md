```
> CREATE DATABASE IF NOT EXISTS room_info DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;

> USE room_info;
> CREATE TABLE rooms (
    room_id varchar(255) COLLATE utf8mb4_bin NOT NULL,
    uid varchar(255) COLLATE utf8mb4_bin NOT NULL,
    created_at timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    updated_at timestamp NOT NULL DEFAULT '2018-01-01 00:00:00'
  ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin;

> GRANT ALL PRIVILEGES ON room_info.* TO dbuser@'localhost' IDENTIFIED BY 'lineschool'; // 重要
> COMMIT;
```