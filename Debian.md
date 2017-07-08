# Install using Apache and MariaDB

    apt-get install git mysql-server apache2 php php7.0-xml php7.0-zip php7.0-curl php7.0-mysql

edit apache conf /etc/apache2/site-available/000-default.conf
cd etc/apache2/mods-enabled
ln -s ../mods-available/rewrite.load

increase timeout php max_execution_time
    /etc/init.d/apache2 restart

    chmod 666 require/settings.php

    chmod 666 install/tmp data

    mysql_secure_installation

    CREATE DATABASE `flightairmap`; GRANT ALL ON `flightairmap`.* TO 'youruser'@'localhost' IDENTIFIED BY 'yourpass';FLUSH PRIVILEGES;