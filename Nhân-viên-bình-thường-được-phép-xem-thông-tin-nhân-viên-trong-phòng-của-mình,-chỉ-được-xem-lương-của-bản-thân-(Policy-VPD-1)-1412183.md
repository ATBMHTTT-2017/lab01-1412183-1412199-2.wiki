Thực hiện

1. 1 hàm trả về mã phòng của nhân viên đó để cho phép xem cùng phòng
2. 2 một hàm lấy mã nhân viên để chỉ cho phép họ thấy lương của mình

**--xem cùng phòng func**
`CREATE FUNCTION vpd_sameDepart`
`(`
  `p_schema VARCHAR2 DEFAULT NULL,`
  `p_object VARCHAR2 DEFAULT NULL`
`)`
`RETURN VARCHAR2`
`AS`
 `TEMP VARCHAR2(100);`
  `dp_ip Staff.Staff_depart%TYPE;`
  `--dp_ip VARCHAR2(10)`
`BEGIN`
    `SELECT Staff_depart INTO dp_ip FROM Staff WHERE staff_id=SYS_CONTEXT('USERENV','SESSION_USER');`
    `-- RETURN 'Staff_depart= '||TO_CHAR(dp_ip);`
    `TEMP := 'Staff_depart = ''' || TO_CHAR(dp_ip)||'''';  `
    `RETURN TEMP;`
`END;`

**--xem cùng phòng policy**
`BEGIN DBMS_RLS.add_policy `
`(object_schema => 'OwnerDB',`
`object_name => 'Staff',`
`policy_name => 'ViewStaffInfor',`
`policy_function => 'vpd_sameDepart');`
`END;`

**--xem lương chỉ của mình func**
`CREATE OR REPLACE FUNCTION user_itself `
`( `
`p_schema  IN  VARCHAR2 DEFAULT NULL, `
`p_object  IN  VARCHAR2 DEFAULT NULL`
`) `
`RETURN VARCHAR2 `
`AS `
`TEMP VARCHAR2(100);`
`BEGIN`
  `TEMP := 'staff_id = ''' || SYS_CONTEXT('USERENV','SESSION_USER')||'''';        `
  `RETURN TEMP;`
`END; ``


**--xem lương chỉ của mình policy**
`BEGIN DBMS_RLS.add_policy `
`(object_schema => 'OwnerDB',`
`object_name => 'Staff',`
`policy_name => 'View_Staff_salary',`
`policy_function => 'user_itself',`
`function_schema =>'OwnerDB',`
`sec_relevant_cols=>'Staff_Salary',`
`sec_relevant_cols_opt => DBMS_RLS.all_rows`
`);`
`END;


Hình minh họa