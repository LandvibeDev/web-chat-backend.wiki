# Room

```sql
create table message
(
    id           bigint auto_increment
        primary key,
    contents     text         not null,
    created_at   datetime     null,
    message_type varchar(255) not null
)
    engine = MyISAM;
```

# Message

```sql
create table room
(
    id    bigint auto_increment
        primary key,
    title varchar(20) not null
)
    engine = MyISAM;
```

# 업데이트
- 2020-08-12

