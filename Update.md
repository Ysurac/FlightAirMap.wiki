## From git
Inside the directory where your clone FlightAirMap :

    git pull

Then modify **$globalInstalled** to **FALSE** in *require/settings.php*

Run *install/index.php* again, the script will update tables and configuration if needed.

## From release
Keep the file *require/settings.php* and replace all files.

Then modify **$globalInstalled** to **FALSE** in *require/settings.php*

Run *install/index.php* again, the script will update tables and configuration if needed.