To get started, log into the MySQL root (administrative) account by issuing this command:
```bash
mysql -u root -p
```
You will be prompted for the password you set for the MySQL root account when you installed the software.

```mysql
CREATE DATABASE e-commerce DEFAULT CHARACTER SET utf8 COLLATE utf8_unicode_ci;
```
First, we can create a separate database that e-commerce-api can control.
```mysql
GRANT ALL ON e-commerce.* TO 'e-commerce'@'localhost' IDENTIFIED BY 'secret';
```
You now have a database and user account, each made specifically for e-commerce-api. We need to flush the privileges so that the current instance of MySQL knows about the recent changes we've made:
```mysql
FLUSH PRIVILEGES;
```
Exit out of MySQL by typing:
```mysql
EXIT;
```