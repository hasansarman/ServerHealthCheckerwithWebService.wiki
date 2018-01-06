### Rest Functions
By default system using REST. there is plenty of functions for this rest server..
```perl
 WEBSERVICE_TYPE = rest 
```

in order for you to test a rest function please visit the link below
```perl
http://[serverip]:[port]/StatusWebServiceRest/[function_name]/[user name]/[password]
```

```perl
[serverip] => your host name like radonrad.com or your server outer ip 188.123.33.xx
[port]=> your web service port Default is 9898
[function_name]=> like JsonStatusFull, check below for extra info..
[user name]=> your username which is inside configuration file Default is: admin
[password]=> your password which is located inside configuration file Default is :{}0-9-0980-9oijgiyg@#@$%

```


#### Functions
You can check complete list of functions via http://[serverip]:[port]/application.wadl
[Check Default WADL response](https://github.com/hasansarman/ServerHealthCheckerwithWebService/wiki/Rest-WADL-file)
##### JsonBASE_INFO
JsonBASE_INFO/{username}/{password}
Returns server Base information as json

***

##### Json_NETWORK_PARAMS
Json_NETWORK_PARAMS/{username}/{password}
Returns server network parameters as json

***

##### Json_FILESYSTEM
Json_FILESYSTEM/{username}/{password}
Returns server filesystem information as json

***

##### JsonStatusFULL
JsonStatusFULL/{username}/{password}
Returns complete report for server as json

***

##### Json_DISPLAYS
Json_DISPLAYS/{username}/{password}
returns server display information as json

***

##### Json_SENSORS
Json_SENSORS/{username}/{password}
returns server sensor information as json

***

##### Json_POWERSOURCE
Json_POWERSOURCE/{username}/{password}
returns server power information as json

***

##### Json_PROCESSES
Json_PROCESSES/{username}/{password}/{input}
returns server process list as json
{input} parameter is limits the process count to return. 5 means  return top 5 process

***

##### Json_DISKS
Json_DISKS/{username}/{password}
returns server disk information as json
 Json_USBS/{username}/{password}
***

##### FIXED_REFRESHED_FULL_DATA
FIXED_REFRESHED_FULL_DATA/{username}/{password}
returns server complete  information as json
Fixed refresh means this data will be refreshed with time setting you configure on settings file
```perl
FIXED_REFRESH_FULL_DATA_TIME = 200
```
default:200 seconds
 
***
##### FIXED_REFRESHED_IMPORTANT_SUMMARY
FIXED_REFRESHED_IMPORTANT_SUMMARY/{username}/{password}
returns server important summary  information as json
Fixed refresh means this data will be refreshed with time setting you configure on settings file
```perl
FIXED_REFRESH_IMPORTANT_SUMMARY_TIME = 100
```
default:100 seconds
 
***

##### FIXED_REFRESHED_SMALL_SUMMARY
 FIXED_REFRESHED_SMALL_SUMMARY/{username}/{password}
returns server important smallest summary  information as json
this function allows MOBILE users to check important data with minimal network usage.
Fixed refresh means this data will be refreshed with time setting you configure on settings file
```perl
FIXED_REFRESH_SMALL_SUMMARY_TIME = 30
```
default:30 seconds
***

##### Json_IMPORTANT_SUMMARY
Json_IMPORTANT_SUMMARY/{username}/{password}
returns server important summary  information as json
this function is the same as FIXED_REFRESH_IMPORTANT_SUMMARY but this one is not limited by refresh time..
 
 
***
 
##### Json_SMALL_SUMMARY
Json_SMALL_SUMMARY/{username}/{password}
returns server important smallest summary  information as json
this function allows MOBILE users to check important data with minimal network usage.
 this function is the same as FIXED_REFRESHED_SMALL_SUMMARY but this one is not limited by refresh time..
 
***

 
##### Json_CPU_LOADS
Json_CPU_LOADS/{username}/{password}/{input}
returns server cpu loads summary  information as json
 
***

 
##### Json_NETWORK
Json_NETWORK/{username}/{password}
returns server network information and loads summary  information as json
 
***




***

***

***

SAMPLE DATA THAT RETURNS AS JSON !!

```json
{"MANUFACTURER":"unknown","MODEL":"unknown","SERIAL":"        ","FIRMWARE_MANUFACTURER":"Intel Corp.","FIRMWARE_NAME":"unknown","FIRMWARE_DESCRIPTION":"dmi:bvnIntelCorp.:bvrBLH6710H.86A.0160.2012.1204.1156:bd12/04/2012:svn:pn:pvr:rvnIntelCorporation:rnDH67BL:rvrAAG10189-207:cvn:ct3:cvr:","FIRMWARE_VERSION":"BLH6710H.86A.0160.2012.1204.1156","FIRMWARE_RELEASE_DATE":{"year":2012,"month":12,"day":4},"BASEBOARD_MANUFACTURER":"Intel Corporation","BASEBOARD_MODEL":"DH67BL","BASEBOARD_VERSION":"AAG10189-207","BASEBOARD_SERIALNUMBER":"BTBL12900U4F","PROCESSOR":"Intel(R) Xeon(R) CPU E3-1245 V2 @ 3.40GHz","PROCESSOR_PHYSICAL":4,"PROCESSOR_LOGICAL":8,"PROCESSOR_IDENTIFIER":"Intel64 Family 6 Model 58 Stepping 9","PROCESSOR_ID":"AFC1FBFF003006A9","MEMORY_AVALIABLE":"26.2 GiB","MEMORY_TOTAL":"31.3 GiB","SWAP_AVALIABLE":"0 bytes","SWAP_TOTAL":"0 bytes","UPTIME":"38 days, 19:28:38","PROCESSOR_USER":0,"PROCESSOR_NICE":0,"PROCESSOR_SYS":0,"PROCESSOR_IDLE":799,"PROCESSOR_IOWAIT":0,"PROCESSOR_IRQ":0,"PROCESSOR_SOFTIRQ":0,"PROCESSOR_STEAL":0,"PROCESSOR_TOTALCPU":799,"PROCESSOR_LOADBETWEENTICKS":0.0,"PROCESSOR_SYSTEMCPULOAD":0.0,"LOAD_PER_CORE":["0.0","0.0","0.0","0.0","0.0","0.0","0.0","0.0"],"PROCESS_COUNT":241,"PROCESS_THREADCOUNT":892,"TOP5PROCESS":["5141..0.30332450687463003..4.653179137951928..6.9 GiB..1.5 GiB..java","5626..0.2514963473251351..5.213405035687774..6.6 GiB..1.6 GiB..java","5115..0.15367253412493703..1.4419797352144341..6.5 GiB..462.5 MiB..java","2022..0.10872909296962298..0.1498149691960401..925.0 MiB..48.1 MiB..dockerd","2105..0.07563174229013697..0.05127396311806591..851.6 MiB..16.4 MiB..docker-containe"],"CPU_TEMP":39.0,"CPU_VOLTAGE":0.0,"FAN_SPEEDS":"[]","POWERSOURCES":[],"DISKS":[{"NAME":"/dev/sda","MODEL":"INTEL_SSDSA2CW120G3","SERIAL":"CVPR125101U8120LGN","SIZE":"120.0 GB","READS":"1883070","WRITES":"8440010","TRANSFERTIME":"1026836","parts":[{"NAME":"sda1","TYPE":"linux_raid_member","MAJOR":"8","MINOR":"1","SIZE":"535.8 MB","MOUNTPOINT":""},{"NAME":"sda2","TYPE":"linux_raid_member","MAJOR":"8","MINOR":"2","SIZE":"21.0 GB","MOUNTPOINT":""},{"NAME":"sda3","TYPE":"linux_raid_member","MAJOR":"8","MINOR":"3","SIZE":"98.0 GB","MOUNTPOINT":""},{"NAME":"sda4","TYPE":"swap","MAJOR":"8","MINOR":"4","SIZE":"535.8 MB","MOUNTPOINT":""}]},{"NAME":"/dev/sdb","MODEL":"INTEL_SSDSA2CW120G3","SERIAL":"CVPR344400JL120LGN","SIZE":"120.0 GB","READS":"1822479","WRITES":"8439981","TRANSFERTIME":"1008308","parts":[{"NAME":"sdb1","TYPE":"linux_raid_member","MAJOR":"8","MINOR":"17","SIZE":"535.8 MB","MOUNTPOINT":""},{"NAME":"sdb2","TYPE":"linux_raid_member","MAJOR":"8","MINOR":"18","SIZE":"21.0 GB","MOUNTPOINT":""},{"NAME":"sdb3","TYPE":"linux_raid_member","MAJOR":"8","MINOR":"19","SIZE":"98.0 GB","MOUNTPOINT":""},{"NAME":"sdb4","TYPE":"swap","MAJOR":"8","MINOR":"20","SIZE":"535.8 MB","MOUNTPOINT":""}]},{"NAME":"/dev/sdc","MODEL":"INTEL_SSDSA2CW120G3","SERIAL":"BTPR210400W8120LGN","SIZE":"120.0 GB","READS":"1806614","WRITES":"8439987","TRANSFERTIME":"1015304","parts":[{"NAME":"sdc1","TYPE":"linux_raid_member","MAJOR":"8","MINOR":"33","SIZE":"535.8 MB","MOUNTPOINT":""},{"NAME":"sdc2","TYPE":"linux_raid_member","MAJOR":"8","MINOR":"34","SIZE":"21.0 GB","MOUNTPOINT":""},{"NAME":"sdc3","TYPE":"linux_raid_member","MAJOR":"8","MINOR":"35","SIZE":"98.0 GB","MOUNTPOINT":""},{"NAME":"sdc4","TYPE":"swap","MAJOR":"8","MINOR":"36","SIZE":"535.8 MB","MOUNTPOINT":""}]},{"NAME":"/dev/nbd0","MODEL":"Unknown","SERIAL":"Unknown","SIZE":"?","READS":"?   ?","WRITES":"?    ?","TRANSFERTIME":"?","parts":[]},{"NAME":"/dev/nbd1","MODEL":"Unknown","SERIAL":"Unknown","SIZE":"?","READS":"?   ?","WRITES":"?    ?","TRANSFERTIME":"?","parts":[]},{"NAME":"/dev/nbd10","MODEL":"Unknown","SERIAL":"Unknown","SIZE":"?","READS":"?   ?","WRITES":"?    ?","TRANSFERTIME":"?","parts":[]},{"NAME":"/dev/nbd11","MODEL":"Unknown","SERIAL":"Unknown","SIZE":"?","READS":"?   ?","WRITES":"?    ?","TRANSFERTIME":"?","parts":[]},{"NAME":"/dev/nbd12","MODEL":"Unknown","SERIAL":"Unknown","SIZE":"?","READS":"?   ?","WRITES":"?    ?","TRANSFERTIME":"?","parts":[]},{"NAME":"/dev/nbd13","MODEL":"Unknown","SERIAL":"Unknown","SIZE":"?","READS":"?   ?","WRITES":"?    ?","TRANSFERTIME":"?","parts":[]},{"NAME":"/dev/nbd14","MODEL":"Unknown","SERIAL":"Unknown","SIZE":"?","READS":"?   ?","WRITES":"?    ?","TRANSFERTIME":"?","parts":[]},{"NAME":"/dev/nbd15","MODEL":"Unknown","SERIAL":"Unknown","SIZE":"?","READS":"?   ?","WRITES":"?    ?","TRANSFERTIME":"?","parts":[]},{"NAME":"/dev/nbd2","MODEL":"Unknown","SERIAL":"Unknown","SIZE":"?","READS":"?   ?","WRITES":"?    ?","TRANSFERTIME":"?","parts":[]},{"NAME":"/dev/nbd3","MODEL":"Unknown","SERIAL":"Unknown","SIZE":"?","READS":"?   ?","WRITES":"?    ?","TRANSFERTIME":"?","parts":[]},{"NAME":"/dev/nbd4","MODEL":"Unknown","SERIAL":"Unknown","SIZE":"?","READS":"?   ?","WRITES":"?    ?","TRANSFERTIME":"?","parts":[]},{"NAME":"/dev/nbd5","MODEL":"Unknown","SERIAL":"Unknown","SIZE":"?","READS":"?   ?","WRITES":"?    ?","TRANSFERTIME":"?","parts":[]},{"NAME":"/dev/nbd6","MODEL":"Unknown","SERIAL":"Unknown","SIZE":"?","READS":"?   ?","WRITES":"?    ?","TRANSFERTIME":"?","parts":[]},{"NAME":"/dev/nbd7","MODEL":"Unknown","SERIAL":"Unknown","SIZE":"?","READS":"?   ?","WRITES":"?    ?","TRANSFERTIME":"?","parts":[]},{"NAME":"/dev/nbd8","MODEL":"Unknown","SERIAL":"Unknown","SIZE":"?","READS":"?   ?","WRITES":"?    ?","TRANSFERTIME":"?","parts":[]},{"NAME":"/dev/nbd9","MODEL":"Unknown","SERIAL":"Unknown","SIZE":"?","READS":"?   ?","WRITES":"?    ?","TRANSFERTIME":"?","parts":[]},{"NAME":"/dev/md0","MODEL":"Unknown","SERIAL":"Unknown","SIZE":"?","READS":"?   ?","WRITES":"?    ?","TRANSFERTIME":"?","parts":[]},{"NAME":"/dev/md1","MODEL":"Unknown","SERIAL":"Unknown","SIZE":"535.8 MB","READS":"188","WRITES":"114","TRANSFERTIME":"0","parts":[]},{"NAME":"/dev/md2","MODEL":"Unknown","SERIAL":"Unknown","SIZE":"21.0 GB","READS":"86453","WRITES":"10902106","TRANSFERTIME":"0","parts":[]},{"NAME":"/dev/md3","MODEL":"Unknown","SERIAL":"Unknown","SIZE":"98.0 GB","READS":"198","WRITES":"736","TRANSFERTIME":"0","parts":[]}],"USB_DEVICES":[" EHCI Host Controller (Linux 4.9.58-xxxx-std-ipv6-64 ehci_hcd) [s/n: 0000:00:1a.0]\n |-- 8087:0024"," xHCI Host Controller (Linux 4.9.58-xxxx-std-ipv6-64 xhci-hcd) [s/n: 0000:03:00.0]"," xHCI Host Controller (Linux 4.9.58-xxxx-std-ipv6-64 xhci-hcd) [s/n: 0000:03:00.0]"," EHCI Host Controller (Linux 4.9.58-xxxx-std-ipv6-64 ehci_hcd) [s/n: 0000:00:1d.0]\n |-- 8087:0024"],"DISPLAYS":[],"NETWORK":[{"NAME":"docker0","DISPLAYNAME":"docker0","MAC”:”xxxxxxxxxxx”,”MTU":"1500","IPV4":"[172.17.0.1]","IPV6":"[]","PACKET_RCV":"?","BYTES_RCV":"?","PACKET_SENT":"?","BYTES_SENT":"?","RCV_ERRORS":"","SENT_ERRORS":"","SPEED":"0 bps"},{"NAME":"eth0","DISPLAYNAME":"eth0","MAC”:”xxxxxxxxx”,”MTU":"1500","IPV4”:”[xxxxxxxxx]”,”IPV6”:”[xxxxxxx, 2001:41d0:2:c1bb:0:0:0:0]","PACKET_RCV":"2697412","BYTES_RCV":"1.4 GiB","PACKET_SENT":"2743565","BYTES_SENT":"704.3 MiB","RCV_ERRORS":" (0 err)","SENT_ERRORS":" (0 err)","SPEED":"1 Kbps"}],"FILESYS":[{"USABLESPACE":1885847552,"TOTALSPACE":20506800128,"NAME":"/","LOGICALVOLUME":"","TYPE":"ext4","DESCRIPTION":"Local Disk","VOLUME":"/dev/root","MOUNT":"/"},{"USABLESPACE":457069568,"TOTALSPACE":510431232,"NAME":"/dev/md1","LOGICALVOLUME":"","TYPE":"ext4","DESCRIPTION":"Local Disk","VOLUME":"/dev/md1","MOUNT":"/boot"},{"USABLESPACE":91331928064,"TOTALSPACE":96310464512,"NAME":"/dev/md3","LOGICALVOLUME":"","TYPE":"ext4","DESCRIPTION":"Local Disk","VOLUME":"/dev/md3","MOUNT":"/home"},{"USABLESPACE":1885847552,"TOTALSPACE":20506800128,"NAME":"/dev/root","LOGICALVOLUME":"","TYPE":"ext4","DESCRIPTION":"Local Disk","VOLUME":"/dev/root","MOUNT":"/var/lib/docker/plugins"},{"USABLESPACE":1885847552,"TOTALSPACE":20506800128,"NAME":"/dev/root","LOGICALVOLUME":"","TYPE":"ext4","DESCRIPTION":"Local Disk","VOLUME":"/dev/root","MOUNT":"/var/lib/docker/overlay2"}],"HOST_NAME”:”xxxxx”,”DOMAIN_NAME”:”xxxxx”,”DNS_SERVERS":"[127.0.0.1]","IPV4_GATEWAY”:”xxxxx”,”IPV6_GATEWAY”:”xxxx”,”FILEDESCRIPTOR":2912,"MAX_FILE_DESCRIPTOR":3276387}`````


Credits
=======

* Hasan SARMAN https://radonrad.com