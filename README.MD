## SQL W3School

# link W3 https://www.w3schools.com/sql/sql_create_table.asp

## Tạo bảng:

```sql
CREATE TABLE lophoc
(
  lophoc_id SERIAL primary key,
  lophoc_name VARCHAR(25)
);

CREATE TABLE hocsinh
(
  hocsinh_id SERIAL primary key,
  hocsinh_name VARCHAR(25),
  lophoc_id SERIAL
);
```

## Create table

```sql
CREATE TABLE bang1 (
    bang1_id int,
    name varchar(255)
);

INSERT INTO bang1
VALUES(1, 'Ban ghi 1');
INSERT INTO bang1
VALUES(2, 'Ban ghi 2');

Select * from bang1;
```

## Delete from: xóa bảng

```sql
Đinh Xuân Toàn, [8/29/2025 2:48 PM]
DELETE FROM bang5
WHERE bang5_id = 2;

Đinh Xuân Toàn, [8/29/2025 2:49 PM]
DROP TABLE bang5;
```

### Buổi 1 SQL
