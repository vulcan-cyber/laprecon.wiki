## Overview

laprecon is a python (>=3.10) based application that uses a PostgreSQL server to store the data it fetches from the various platforms.

### For maximum compatability, and easy installation and usage of laprecon, it is strongly recommended to use dockerized environment with Docker Compose.

### Tested with Docker Compose version v2.19.1


**Clone**
</br>
```shell
$ git clone https://github.com/vulcan-cyber/laprecon.git
$ cd laprecon
```

**Mandatory configurations**

 _.env_ file
```dockerfile
# Must be set
DB_DIR_PATH=/path/example/dir # Host volume directory path dedicated for postgreSQL data
REPORT_DIR_PATH=/path/example/dir # Host volume directory path for XLSX reports
```

**Build and run**
```shell
$ docker-compose --build
```

### Quick start

**Create and run containers**
```shell
$ docker-compose up -d
[+] Running 2/2
 ✔ Container laprecon_db  Started                                                                                                                                                                           0.2s 
 ✔ Container laprecon     Started       
```
**Attach to laprecon container**
```shell
$ docker attach laprecon
/ # laprecon
 ___                                                           
/\_ \                                                          
\//\ \      __     _____   _ __    __    ___    ___     ___    
  \ \ \   /'__`\  /\ '__`\/\`'__\/'__`\ /'___\ / __`\ /' _ `\  
   \_\ \_/\ \L\.\_\ \ \L\ \ \ \//\  __//\ \__//\ \L\ \/\ \/\ \ 
   /\____\ \__/.\_\\ \ ,__/\ \_\\ \____\ \____\ \____/\ \_\ \_\
   \/____/\/__/\/_/ \ \ \/  \/_/ \/____/\/____/\/___/  \/_/\/_/
                     \ \_\                                     
                      \/_/                                     

[?] Select module: DB
 > DB
   Registry
   Repository
   Analysis
   Quit
```
**Initializae the database and you're ready to go!**
```shell
[?] Select module: DB
 > DB
   Registry
   Repository
   Analysis
   Quit

[?] Select command: Init database
 > Init database

Migrating ... 
Done. 
```
**After exit from the app, container can be started and attached again easily**
```shell
$ docker start laprecon
$ docker attach laprecon
/ # ...
```


### Quick troubleshooting

If build process is failed because of decoding error - ensure mandatory configurations are set properly ([Configurations Wiki](https://github.com/vulcan-cyber/laprecon/wiki/Configurations))
```
$ docker-compose build
...
...
1 error(s) decoding:

* error decoding 'volumes[3]': invalid spec: :/tmp/reports: empty section between colons
```

Validate containers are up (STATUS column)
```shell
$ docker-compose ps
NAME                IMAGE               COMMAND                  SERVICE             CREATED              STATUS              PORTS
laprecon            laprecon:1.0        "/bin/sh"                laprecon_app        About a minute ago   Up About a minute   
laprecon_db         postgres:14.7       "docker-entrypoint.s…"   postgresql          About a minute ago   Up About a minute   5432/tcp
```

If a container is down - try to start it again
```shell
$ docker start laprecon_db # if laprecon_db is down
$ docker start laprecon # if laprecon is down
```


