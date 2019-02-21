**### Commands**

**### =====================**

sudo /etc/init.d/mysql stop

sudo -s

mysql_safe --skip-grant-tables &
	
	Note- if you get issue like this :
	/var/run/mysqld' for UNIX socket file don't exists.
	Type type below command

	mkdir -p /var/run/mysqld
	chown mysql:mysql /var/run/mysqld

mysql_safe --skip-grant-tables &

mysql -u root

use mysql;

describe user;

select PASSWORD('password');

update user set authentication_string=PASSWORD('password') where user='root';

update user set plugin = "mysql_native_password" where user = 'root';

flush privileges;

quit;

/etc/init.d/mysql stop

/etc/init.d/mysql start

mysql -u root -p password




Another method
========================

http://linuxoidchannel.blogspot.com/2017/01/mysql-how-to-reset-root-password-in.html
