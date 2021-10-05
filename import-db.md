https://stackoverflow.com/questions/36617682/docker-compose-mysql-import-sql

```
remember, your SQL statement may need CREATE DATABASE [name] and USE [name] statements, 
you can confirm your SQL file will work with 
docker exec -i [container_id] sh -c 'exec mysql -uroot -p"[password]"' < /path/to/db/files/dump.sql, 
if it works here it should work in your docker-compose file – 
farinspace
Sep 14 '20 at 23:01

```

docker exec -i matomo-analytics_db_1 sh -c 'exec mysql -uroot

# logga in på databasen
```
docker exec -it matomo-analytics_db_1 bash
mysql -uroot -p[password]
MariaDB [matomo]> select * from matomo_user;
```