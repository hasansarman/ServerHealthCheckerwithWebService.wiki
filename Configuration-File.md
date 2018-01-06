##### Config file
 if you installed via apt-get method it is stored in /usr/bin/serverchecker/serverchecker.properties .
if you installed via alternative methods it is inside the JAR folder with the name server checker.properties
 ```perl
ADMIN_USERNAME = admin
ADMIN_PASSWORD = {}0-9-0980-9oijgiyg@#@$%
MAX_SQLITE_DATABASE_SIZE = 1000
FIXED_REFRESH_FULL_DATA_TIME = 200
FIXED_REFRESH_IMPORTANT_SUMMARY_TIME = 100
FIXED_REFRESH_SMALL_SUMMARY_TIME = 30
WEBSERVICE_PORT = 9898
WEBSERVICE_TYPE = rest
  ``` 






  ```perl
  ADMIN_USERNAME = admin 
  ``` 
  --> username for using web services.
 ```perl
 ADMIN_PASSWORD = {}0-9-0980-9oijgiyg@#@$% 
 ``` 
--> password for using web services.
 ```perl
 MAX_SQLITE_DATABASE_SIZE = 1000 
 ```
--> Resets the database when 1000mb of the size reached.
 ```perl
 FIXED_REFRESH_FULL_DATA_TIME = 200 
 ```
 --> It will not refresh the data if FIXED_REFRESH functions are called until this time limit ends.so basically it will refresh data every 200 seconds.
 ```perl 
 FIXED_REFRESH_IMPORTANT_SUMMARY_TIME = 100 
 ```
 --> It will not refresh the data if FIXED_REFRESH functions are called until this time limit ends.so basically it will refresh data every 200 seconds.
 ```perl
 FIXED_REFRESH_SMALL_SUMMARY_TIME = 30
 ```
 --> It will not refresh the data if FIXED_REFRESH functions are called until this time limit ends.so basically it will refresh data every 200 seconds.
 ```perl
 WEBSERVICE_PORT = 9898
 ``` 
 ---> Port to listen
 ```perl
 WEBSERVICE_TYPE = rest
 ```
 ---> rest or soap you ve 2 options.




 Credits
=======

* Hasan SARMAN https://radonrad.com