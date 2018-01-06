### Alternative Installation Methods
Download precompiled binary 
[Download Link](https://github.com/hasansarman/ServerHealthCheckerwithWebService/raw/master/DIST/DIST.zip)

Unzip the downloaded DIST.zip file
 ```perl
 unzip DIST.zip
 cd DIST
 ```
 you can install as a linux service by modifying and copying the serverchecker file to /etc/init.d/
 or you can directly run via console..
  ```perl
 sudo nohup java -jar ServerChecker.jar 2>&1 &
 ```



Credits
=======

* Hasan SARMAN https://radonrad.com