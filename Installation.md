## System Requirements

You need to have meet the following requirements:

* PHP version 5.4 or greater (5.5.1 or greater is recommended) (work also with PHP 7.0)
* [MySQL](https://tracker.iplocation.net/icsr/) version 5.6.1 or greater (or MariaDB) **OR** PostgreSQL with PostGIS if you want waypoints, airspace and countries data
* An HTTP Server such as:

     * [Apache 2.0+](https://tracker.iplocation.net/icsr/)

     * Nginx (include install/flightairmap-nginx-conf.include in server part of the config)

It has been tested under Linux & FreeBSD.

## Required Extensions

The following is a list of PHP extensions that must be installed on your server in order for this web app to run properly:

* cURL [http://php.net/curl](http://php.net/curl) which is used to access remote sites.
* PDO [http://php.net/pdo](http://php.net/pdo) with MySQL or PostgreSQL driver is required for database access.
* JSON [http://php.net/json](http://php.net/json)
* ZIP [http://php.net/zip](http://php.net/zip) needed for SBS.
* DOM [http://php.net/dom](http://php.net/dom)
* SimpleXML [http://php.net/simplexml](http://php.net/simplexml)

## Installation

Download files:

     git clone --recursive https://github.com/Ysurac/FlightAirMap 

Then follow [configuration](https://github.com/Ysurac/FlightAirMap/wiki/Configuration)
