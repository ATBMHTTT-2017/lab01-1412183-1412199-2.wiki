## Dùng vòng lặp duyệt qua hết các trưởng phòng để tạo user tương ứng

`    ``CREATE ROLE depart_chief;```
``    `--GRANT SELECT, UPDATE, INSERT ON OwnerDB.Project to depart_chief;```
``    `--cấp role depart_chief cho các user trưởng phòng```
``   ` BEGIN```
``    `FOR chief in (select depart_chief from Department)```
``    `LOOP```
	``   ` execute IMMEDIATE 'GRANT depart_chief to ' || chief.depart_chief;```
``    `END LOOP;```
``    `END;```
## Làm tương tự cho trưởng chi nhánh, trưởng dự án và nhân viên thường
## Giám đốc thì tạo như sau
```CREATE USER GD001 IDENTIFIED BY "DIRECTOR";```
```CREATE USER GD002 IDENTIFIED BY "DIRECTOR";```
```CREATE USER GD003 IDENTIFIED BY "DIRECTOR";```
```CREATE USER GD004 IDENTIFIED BY "DIRECTOR";```
```CREATE USER GD005 IDENTIFIED BY "DIRECTOR";```
## Grant ROLE thực hiện tương tự
```CREATE ROLE Project_Leader;```
```--GRANT ... to Project_Leader;```
```BEGIN```
```FOR ldr  in (select Project_leader from Project)```
```LOOP```
	```execute IMMEDIATE 'GRANT Project_Leader to ' || ldr.Project_leader;```
```END LOOP;```
```END;```
