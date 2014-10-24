Install on Debian/Ubuntu:

```sh
sudo apt-get install nginx
```

Catch all configuration:

```perl
server {
      listen      80 default_server;
      Index       index.html;
      root        /var/www/html;
}
```

