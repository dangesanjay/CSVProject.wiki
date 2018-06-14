Using mysqlimport
mysqlimport [options] db_name textfile1 [textfile2 ...]

-D: Delete data before importing
--fields-terminated-by=,
--fields-enclosed-by=""

-h host_name
-P port_num
--lines-terminated-by="\r\n"

-p[password]
-u user_name

Running batch commands using mysql prompt
mysql -h host -u user -p -e 'SHOW TABLES FROM test'
mysql -h host -u user -p < C:\path\to\file.sql


mysql -h "hostname" -u usr_name -pPASSWD "db_name" < sql_script_file

https://stackoverflow.com/questions/8055694/how-to-execute-a-mysql-command-from-a-shell-script
