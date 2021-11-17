## Git push from Visual Studio Code: 'No anonymous write access. Authentication failed'

try soluce here: [https://stackoverflow.com/questions/60757334/git-push-from-visual-studio-code-no-anonymous-write-access-authentication-fai](https://stackoverflow.com/questions/60757334/git-push-from-visual-studio-code-no-anonymous-write-access-authentication-fai)

don't forget:

```bash
git remote set-url origin git@github.com:USERNAME/REPO.git
```

## database 'Foreign key constraint is incorrectly form'

to solve this error, connec to databse:

```bash
mysql -uroot -proot

$ MariaDB [(none)]> SHOW ENGINE innodb status
```

Look for `LATEST FOREIGN KEY ERROR`. It explain error details


