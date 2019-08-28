# Download the project

In order to install this project on your computer, you need to download the following PHP files : config.php, install.php and query.php
You will also need to download OSGeo4W64 from the Internet. It is free and necessary to load external data to our database.

# Configure config.php

To begin with, please configure the parameters in config.php : you will need to name the database you want to create, and give the host, username and password needed for the connection to this database (variables $database, $dbHost, $dbUser, $dbPassword).

To be able to use the service giving agricultural information about a location from a given IP address, you will need to get a token key on https://ipinfo.io/ (global variable : 'TOKEN_IP').

Finally, once OSGeo4W64 is downloaded, please write the path to the folder containing ogr2ogr.exe in global variable 'ogr2ogrpass'.

# Create a database




