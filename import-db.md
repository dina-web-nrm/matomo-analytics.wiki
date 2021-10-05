https://stackoverflow.com/questions/36617682/docker-compose-mysql-import-sql

```
remember, your SQL statement may need CREATE DATABASE [name] and USE [name] statements, 
you can confirm your SQL file will work with 
docker exec -i [container_id] sh -c 'exec mysql -uroot -p"[password]"' < /path/to/db/files/dump.sql, 
if it works here it should work in your docker-compose file – 
farinspace
Sep 14 '20 at 23:01

```

docker exec -i matomo-analytics_db_1 sh -c 'exec mysql -uroot -p ' < mysql_dump/matomo-2021-10-04.sql

# logga in på databasen
```
docker exec -it matomo-analytics_db_1 bash
mysql -uroot -p[password]
MariaDB [matomo]> select * from matomo_user;
```


## select * from matomo_user
```
MariaDB [matomo]> select * from matomo_user;
+-----------+--------------------------------------------------------------+-----------------------+------------------+------------------+---------------------+----------------------+
| login     | password                                                     | email                 | twofactor_secret | superuser_access | date_registered     | ts_password_modified |
+-----------+--------------------------------------------------------------+-----------------------+------------------+------------------+---------------------+----------------------+
| anonymous |                                                              | anonymous@example.org |                  |                0 | 2021-10-04 15:00:46 | 2021-10-04 15:00:46  |
| root      | $2y$10$Jr8uxVkCdCMGK/l7VNyhXeur7XLUaEqz.utkNhdKg/OH62rf/bHUS | inkimar@gmail.com     |                  |                1 | 2021-10-04 15:01:29 | 2021-10-04 15:01:29  |
+-----------+--------------------------------------------------------------+-----------------------+------------------+------------------+---------------------+----------------------+
2 rows in set (0.000 sec)
```


## import
cat mysql-dump/matomo-2021-10-04.sql | docker exec -i matomo-analytics_db_1 /usr/bin/mysql -u root -p<password> matomo 