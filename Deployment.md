You should point your virtualhost path to the web directory, remember that's publicly available directory.
Example of my vhost setup for Apache:
[trek.txt](https://github.com/Puzzlout/TrekToursFlyer/files/279898/trek.txt)
If you rewrite it to app.php instead of app_dev.php you'll run it in production environment.
For further read about different web server configurations read the link under References

### References ###
*    <http://symfony.com/doc/current/cookbook/configuration/web_server_configuration.html> - Web configuration