You should point your virtualhost path to the web directory, remember that's publicly available directory.
Example of my vhost setup for Apache:
[trek.txt](https://github.com/Puzzlout/TrekToursFlyer/files/279898/trek.txt)
If you rewrite it to app.php instead of app_dev.php you'll run it in production environment.
Now it depends on your server configuration, if you are running php-fpm or maybe nginx or whatever, but they have really nice documentation with examples here http://symfony.com/doc/current/cookbook/configuration/web_server_configuration.html