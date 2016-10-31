### Web install/Update ###
(This is the recommanded way to install)

Use **install/index.php**

To keep external data updated, you need to add **scripts/update_db.php** in a cronjob (every hours for example).

To run at boot, there is some init scripts in **install/init**.

### Console install ###

(You should really not use this way)

* Create a mysql database.
* Populate the database with db/*.sql
* supply **require/settings.php** with your database credentials.
* run **install/populate_all.php** (You should go to http://www.virtualradarserver.co.uk/ and http://pp-sqb.mantma.co.uk/ to read the licences. If you find databases with better licences contact me) or run **install/populate_ivao.php** if you use IVAO.
