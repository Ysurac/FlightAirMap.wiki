### Web install/Update ###

Configure your webserver using these pages:
* [Apache](https://github.com/Ysurac/FlightAirMap/wiki/Apache-configuration)
* [Lighttpd](https://github.com/Ysurac/FlightAirMap/wiki/Lighttpd)
* [Nginx](https://github.com/Ysurac/FlightAirMap/wiki/Nginx)

Then go to **install/index.php**

To keep external data updated, you need to add **scripts/update_db.php** in a [cronjob](https://github.com/Ysurac/FlightAirMap/wiki/Run-as-Cron-job#update-db) (every hours for example).

To run at boot, there is some [init scripts](https://github.com/Ysurac/FlightAirMap/wiki/Init) in **install/init**.
