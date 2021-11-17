## Foreign key constraint is incorrectly form

to solve this error, connec to databse:

```bash
mysql -uroot -proot

$ MariaDB [(none)]> SHOW ENGINE innodb status
```

Look for `LATEST FOREIGN KEY ERROR`. It explain error details


