__Note:__ The following table holds the abbreviations used when defining the tables.

| MySQL Keyword  | Abbreviation |
| :------------- | :----------- |
| AUTO_INCREMENT | A_I          |
| FOREIGN KEY    | FK           |
| NOT NULL       | NN           |
| PRIMARY KEY    | PK           |
| UNIQUE KEY     | UK           |
| UNSIGNED       | US           |
Foreign key naming convention: `FK_[referencing table]_[referenced table]_[referencing field]`

## table: user
> `user` table holds basic information of users (students and teachers)

1. __id__ `INT(8) US, PK` (user id number, e.g. _14211065_)
1. __name__ `NVARCHAR(32), UK, NN` (user name, e.g. _于济凡_)
1. __age__ `TINYINT US, NN` (user age, e.g. _20_)
1. __sex__ `ENUM('Male', 'Female'), NN` (user sex, e.g. _Male_)
1. __dept_id__ `INT, FK_user_department_id, NN` (user department id)
1. __role__ `ENUM('Student', 'Teacher'), NN` (user role, e.g. _Student_)

## table: login
> `login` table holds login information of users

1. __user_id__ `INT(8) US, PK, FK_login_user_id` (user id number, e.g. _14211065_)
1. __password__ `char(32) NN` (user password)
1. __salt__ `char(4) NN (salt for password)`
1. __fails__ `TINYINT(1) US, DEFAULT 0` (number of certification failures, e.g. _1_)
1. __last_fail__ `TIMESTAMP, ON UPDATE CURRENT_TIMESTAMP` (last time certification fails, e.g. _2016-10-07 23:18:27_)

## table: contact
> `contact` table holds contacts of users

1. __id__ `INT, PK, A_I` (contact id)
1. __user_id__ `INT(8) US, UK, FK_contact_user_id, NN` (user id number, e.g. _14211065_)
1. __email__ `VARCHAR(48)` (email address, e.g. _739624670@qq.com_)
1. __telephone__ `VARCHAR(14)` (landline telephone number, e.g. _042112345678_)
1. __mobile__ `VARCHAR(14)` (mobile phone number, e.g. _+8613204210266_)

## table: admin
> `admin` table holds information of admins (school admins and system admins)

1. __user_id__ `INT(8) US, PK, FK_admin_user_id` (user id number of admin, e.g. _14211065_)
1. __role__ `ENUM('School', 'System'), NN` (admin role, e.g. _School_)

## table: course
> `course` table holds information of courses

1. __id__ `INT, PK, A_I` (course id)
1. __name__ `NVARCHAR(32), UK, NN` (course name, e.g. _Database Admin_)
1. __credit__ `TINYINT(1), NN` (course credit, e.g. _1_)

## table: department
> `department` table holds information of departments

1. __id__ `INT, PK, A_I` (department id)
1. __name__ `NVARCHAR(32), UK, NN` (department name, e.g. _软件工程_)