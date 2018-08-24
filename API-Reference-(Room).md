## API Reference
### ROOM
### GET `/room`
すべてのルームの情報を取得する

### GET `/room/room_id/{room_id}`
ルームIDが`{room_id}`のルームの情報を取得する

### POST `/room/create/{room_name}`
ルームの名前が{room_name}のルームを新規作成する

### PUT `/room/modify/{room_id}/{room_name}`
ルームIDが`{room_id}`のルームの名前を`{room_name}`に変更する

### DELETE `/room/delete/{room_id}`
ルームIDが`{room_id}`のルームを削除する

### ROOM MEMBER
### GET `/room_member`
すべてのルームメンバーの情報を取得する

### GET `/room_member/room_id/{room_id}`
ルームIDが`{room_id}`のルームのメンバー情報を取得する

### GET `/room_member/uid/{uid}`
ユーザIDが`{uid}`のユーザが所属するルームの情報を取得する

### POST `/room_member/create/{room_id}/{uid}`
ルームIDが`{room_id}`のルームにユーザIDが`{uid}`のメンバーを追加する

### DELETE `/room_member/delete/{room_id}`
ルームIDが`{room_id}`のルームのメンバー情報を全削除する

### DELETE `/room_member/delete/{room_id}/{uid}`
ルームIDが`{room_id}`のルームからユーザIDが`{uid}`のメンバーを削除する

```
> CREATE DATABASE IF NOT EXISTS room_info DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;

> USE room_info;
> CREATE TABLE rooms (
    room_id bigint(13) NOT NULL,
    room_name varchar(255) COLLATE utf8mb4_bin NOT NULL,
    created_at timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    updated_at timestamp NOT NULL DEFAULT '2018-01-01 00:00:00'
  ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin;

> ALTER TABLE room_info.rooms ADD PRIMARY KEY (room_id);
> ALTER TABLE room_info.rooms MODIFY room_id bigint(13) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=0;

> CREATE TABLE room_members (
    room_id bigint(13) NOT NULL,
    uid varchar(255) COLLATE utf8mb4_bin NOT NULL,
    created_at timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    updated_at timestamp NOT NULL DEFAULT '2018-01-01 00:00:00'
  ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin;

> GRANT ALL PRIVILEGES ON room_info.* TO dbuser@'localhost' IDENTIFIED BY 'lineschool'; // 重要
> COMMIT;
```