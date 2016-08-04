## System Requirements

You need to have meet the following requirements:

* PHP version 5.2.3 or greater (5.3 or greater is recommended) (work also with PHP 7.0)
* MySQL version 5.6 or greater (or MariaDB) **OR** PostgreSQL with PostGIS if you want waypoints, airspace and countries data
* SQLite 3 (if you use ADS-B as datasource)
* An HTTP Server such as:

     * Apache 2.0+

     * Nginx (include install/flightairmap-nginx-conf.include in server part of the config)

It has been tested under Linux & FreeBSD.

## Required Extensions

The following is a list of PHP extensions that must be installed on your server in order for this web app to run properly:

* cURL [http://php.net/curl](http://php.net/curl) which is used to access remote sites.
* PDO [http://php.net/pdo](http://php.net/pdo) with MySQL driver is required for database access (Maybe other databases work too, not tested). SQLite driver needed for SBS.
* JSON [http://php.net/json](http://php.net/json)
* ZIP [http://php.net/zip](http://php.net/zip) needed for SBS.
* DOM [http://php.net/dom](http://php.net/dom)
* SimpleXML [http://php.net/simplexml](http://php.net/simplexml)

## Apache configuration
*mod_rewrite* MUST be enabled: `a2enmod rewrite` on Debian/Ubuntu, *rewrite* APACHE2_MODULES flag on Gentoo.

example :

    DocumentRoot "/var/www/flightairmap/htdocs"
    <Directory /var/www/flightairmap/htdocs>
        Options Indexes FollowSymLinks -MultiViews
        AllowOverride All
        Order allow,deny
        Allow from all
    </Directory>

## Nginx configuration

*rewrite* MUST be installed.

example :

    server {
          listen 127.0.0.1;
          server_name localhost;
          root /var/www/flightairmap/htdocs;
          location ~ \.php$ {
               fastcgi_pass unix:/run/php-fpm.socket;
               fastcgi_index index.php;
               include /etc/nginx/fastcgi.conf;
               fastcgi_read_timeout 300;
          }
          include /var/www/flightairmap/htdocs/install/flightairmap-nginx-conf.include;
    }