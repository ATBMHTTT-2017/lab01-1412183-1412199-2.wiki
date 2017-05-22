1. Code

**Grant quyền update và insert trên bảng Project(của user OwnerDB) cho role trưởng phòng**

```GRANT UPDATE, INSERT ON Project to depart_chief;```
```update OwnerDB.Project ```
	```set Project_budget = 1400000000```
	```where Project_id=1;```
```connect OwnerDB/OwnerDB;```
```select * from Project```
	 ```where Project_id = 1;```

2. Hình Demo