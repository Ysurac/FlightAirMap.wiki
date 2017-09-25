# Lighttpd configuration

* You need to enable *mod_rewrite* and *mod_access*.
* Set *server.document-root* to **FlightAirMap** path.
* Enable PHP, **include "mod_fastcgi.conf**
* Include the **FlightAirMap** conf: *include "/var/www/flightairmap/install/flightairmap-lighttpd-conf.include"*
