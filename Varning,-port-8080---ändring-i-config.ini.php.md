# 'men Matomo har konfigurerats att köra från den här adressen'

```
/var/www/html/config/config.ini.php
```

```
Hjälp Varning: Du ansluter till Matomo från http://193.10.57.92:8080/index.php, men Matomo har konfigurerats att köras från den här adressen: http://193.10.57.92/index.php.

Klicka här för att öppna en säker anslutning till Matomo och ta bort varningen. Du kan också kontakta administratören för Matomo angående det här problemet ().

How do I fix this problem and how do I login again?
The Matomo Super User can manually edit the file piwik/config/config.ini.php and add the following lines:

[General]

trusted_hosts[] = "193.10.57.92:8080"

After making the change, you will be able to login again.

You may also disable this security feature (not recommended). To do so edit config/config.ini.php and add:

[General]

enable_trusted_host_check=0
```