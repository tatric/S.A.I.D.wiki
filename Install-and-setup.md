Assuming Ubuntu server 16.04LTS installed, with LAMP roles.
 
* Setup Apache web-server to serve SSL pages form a virtual host file.
* Install phpmyadmin.
* Setup Mysql or MariaDB Database - Create SaidDB with SaidDB user and password. Use the database.sql file to recreate the 4 tables. Setup Database backup cron job script.
* Download code - git clone https://github.com/tatric/S.A.I.D and sysmlink said folder files to webservers document root.
* Setup PHP - Copy Said/setup/Said.ini file to /etc/php/apache/conf.d/50said.ini
* Create MS AD OU groups.(see [[ADgroups]] page) 
* Register DNS name in local dns.
* Edit ./config.php file with your AD settings and Database user and password.