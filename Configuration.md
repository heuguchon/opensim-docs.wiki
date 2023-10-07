OpenSimulator를 실행하기전에 적절한 설정을 해야한다.  
이 위키에서는 Grid 모드로 실행하는 것을 가정.

# 기본 설정
## OpenSim.ini
Grid 모드로 실행하기 위해서 OpenSim.ini.example을 OpenSim.ini로 복사하여 아래와 같이 수정

```dosini
[Architecture]
    ;# {Include-Architecture} {} {Choose one of the following architectures} {config-include/Standalone.ini config-include/StandaloneHypergrid.ini config-include/Grid.ini config-include/GridHypergrid.ini} config-include/Standalone.ini
    ;; Uncomment one of the following includes as required.  For instance, to create a standalone OpenSim,
    ;; uncomment Include-Architecture = "config-include/Standalone.ini"
    ;;
    ;; Then you will need to copy and edit the corresponding *Common.example file in config-include/
    ;; that the referenced .ini file goes on to include.
    ;;
    ;; For instance, if you chose "config-include/Standalone.ini" then you will need to copy
    ;; "config-include/StandaloneCommon.ini.example" to "config-include/StandaloneCommon.ini" before
    ;; editing it to set the database and backend services that OpenSim will use.
    ;;
    ; Include-Architecture = "config-include/Standalone.ini"
    ; Include-Architecture = "config-include/StandaloneHypergrid.ini"
    Include-Architecture = "config-include/Grid.ini"
    ; Include-Architecture = "config-include/GridHypergrid.ini"
```

## GridCommon.ini
데이터베이스 관련 설정을 한다. GridCommon.ini.example => GridCommon.ini

```dosini
[DatabaseService]
    ;
    ; ### Choose the DB
    ;

    ; SQLite
    ; Include-Storage = "config-include/storage/SQLiteStandalone.ini";

    ; MySQL
    ; Uncomment these lines if you want to use MySQL storage
    ; Change the connection string to your db details
    ; Remove SslMode=None if you need secure connection to the local MySQL
    ; In most cases ssl is just a pure waste of resources, specially when MySQL is on same machine, and closed to outside
    StorageProvider = "OpenSim.Data.MySQL.dll"
    ; If using MySQL 8.0.4 or later, check that default-authentication-plugin=mysql_native_password
    ;  rather than caching_sha2_password is set in /etc/mysql/mysql.conf.d/mysqld.cnf (not applicable to MariaDB).
    ConnectionString = "Data Source=localhost;Database=opensim;User ID=opensim;Password=여기에비밀번호설정;Old Guids=true;SslMode=None;"
```

## FlotsamCache.ini
FlotsamCache 설정을 한다. FlotsamCache.ini.example => FlotsamCache.ini