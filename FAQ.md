* ### Some flights are blocked ?

No. The list of blocked flights is not public, so I can't even try to block them...

* ### Statistics page and map are too slow !

Enable **Archive all flights data** (*$globalArchive*) in configuration and put at least 1 month to **Generate statistics, delete or put in archive flights older than xx months** (*$globalArchiveMonths*). Statistics will be calculated by **scripts/update_db.php**, don't forget to put it in cronjob (every hours for example).