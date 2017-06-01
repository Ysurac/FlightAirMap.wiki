# Cron job

**$globalDaemon** must be set to **FALSE** in *require/settings.php*.

For cron you can use something like:

    0 * * * * root /usr/bin/php /var/www/FlightAirMap/scripts/spotter-daemon.php >/dev/null 2>&1

This will run the script every hours.

Every 2 hours can also be enough:

    0 */2 * * * root /usr/bin/php /var/www/FlightAirMap/scripts/spotter-daemon.php >/dev/null 2>&1