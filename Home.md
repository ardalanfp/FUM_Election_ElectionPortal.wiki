Welcome to the FUM_Election_ElectionPortal wiki!

This is the module responsible for keeping the votes of users for different elections written in java with spring boot. Since this module is part of a micro-service architecture it does not contains user models, the election models or any data related to elections and users, it only saves the votes of the users, therefore it should be used alongside those modules to work correctly.
This modules uses a MySQL database for this mean and you can find about how it works with the database [here](https://github.com/ardalanfp/FUM_Election_ElectionPortal/wiki/Connecting-to-Database).

In following section you can find the list of APIs that it contains. you can find more information about it [here](https://github.com/ardalanfp/FUM_Election_ElectionPortal/wiki/API-list).

This module have been dockerized in this  [repository](https://hub.docker.com/r/ardalanfp/fum_election_electionmanager). it uses the port 8090 itself (it is specified in the application.properties file), however when deploying you can bind any other port to the container running it.