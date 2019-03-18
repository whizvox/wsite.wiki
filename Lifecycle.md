# Lifecycle

A Wsite-based server has several states of operation.

1. **Create**

A new instance of Wsite is initialized immediately when the executable is ran. It reads from and applies settings from the [configuration file](https://github.com/whizvox/wsite/wiki/Configuration), reads from the [database file](https://github.com/whizvox/wsite/wiki/Database) and initializes internal repositories, copies several files from its internal classpath if they don't exist in the external file system, and finally, adds all HTTP routes that will be used by client-side users. _[SSL and SMTP settings are also meant to be applied in this step.]_

2. **Loop**

This will be the main state that a Wsite instance will be in. It does 2 things:
* Handles any posted events _[implemented but practically never used]_
* Handles any HTTP requests.

3. **Shutdown**

This state is only reached via a client-side operator _(see: [Control routes](https://github.com/whizvox/wsite/wiki/Control_routes))_ by either requesting a shutdown or a restart. This is meant to happen very rarely in normal operation.

4. **Restart**

Restarting the server basically runs both the shutdown and creation stages in that order. You will want to restart your server in 2 scenarios:
1. Applying a new configuration
2. Scheduled automatically (if configured)


(work-in-progress...)