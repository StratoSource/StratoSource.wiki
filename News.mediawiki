2/23/2012 - Fixed a problem during install where the current mysql rpm installation does not set permissions in /var/lib/mysql properly.  If you already installed and having this problem you can fix manually from a command shell with:

 sudo chown -R mysql.mysql /var/lib/mysql; mysql_install_db

Then you can continue your install with:

 cd /usr/django/resources
 ./mysqlsetup.sh
