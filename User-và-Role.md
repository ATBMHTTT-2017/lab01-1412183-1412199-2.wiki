## Dùng vòng lặp duyệt qua hết các trưởng phòng để tạo user tương ứng

`    CREATE ROLE depart_chief;`
`    --GRANT SELECT, UPDATE, INSERT ON OwnerDB.Project to depart_chief;`
`    --cấp role depart_chief cho các user trưởng phòng`
`    BEGIN`
`    FOR chief in (select depart_chief from Department)`
`    LOOP`
	`    execute IMMEDIATE 'GRANT depart_chief to ' || chief.depart_chief;`
`    END LOOP;`
`    END;`
## Làm tương tự cho trưởng chi nhánh, trưởng dự án và nhân viên thường