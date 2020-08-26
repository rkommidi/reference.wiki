### Why Nginx
* Efficient
* Consistent performance under heavy load
* Easier to configure
* Popularity is growing

### Directory Structure

```sh
/etc/nginx
/etc/nginx/nginx.conf
/etc/nginx/conf.d/*.conf
/etc/nginx/site-available/*
/etc/nginx/site-enabled/*

/var/log/nginx/access*log
/var/log/nginx/error*log

/var/www/html
```

### CLI
```sh
systemctl status nginx
systemctl start nginx
systemctl stop nginx
systemctl is-active nginx
systemctl reload nginx
nginx -t
```

### nginx.conf
```c
User www-data;
...
http {
   #Basic settings...
}
...

access_log /var/log/nginx/access.log;
error_log /var/log/nginx/error.log;
...
include /etc/nginx/conf.d/*.conf;
include /etc/nginx/sites-enabled/*;
```

#### Virtual Host conf
```c
vim /etc/nginx/conf.d/mysite.local.conf

server {
   listen 80;
   root /var/www/mysite.local;
}
```
### Configuration Check
```sh
nginx -t
nginx -T
```

### Password Authentication
```sh
apt install apache2-utils -y
htpasswd -c /etc/nginx/passwords admin
htpasswd /etc/nginx/passwords user1
htpasswd /etc/nginx/passwords user2
htpasswd -D /etc/nginx/passwords user2    # To delete
chown www-data /etc/nginx/passwords
chmod 600 /etc/nginx/passwords
```
#### mysite.local.conf

```c
location /url/ {
   auth_basic "Authentication is required...";
   auth_basic_user_file /etc/nginx/passwords;

   # only allow IPs from the same network the server is on
   allow 192.168.0.0/24;
   allow 10.0.0.0/8;
   deny all;

   location ~ \.php$ {
       include snippets/fastcgi-php.conf;
       fastcgi_pass unix:/var/run/php/php7.2-fpm.sock;
       fastcgi_intercept_errors on;
   }
}
```


### SSL Certificate
```sh
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/nginx.key -out /etc/ssl/certs/nginx.crt
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/nginx.key -out /etc/ssl/certs/nginx.crt -batch
```

#### mysite.local.conf
```c
server {
   listen 80 default_server;
   return 301 https://$server_addr$request_uri;
}

server {
   listen 443 ssl default_server;
   ssl_certificate /etc/ssl/certs/nginx.crt
   ssl_certificate_key /etc/ssl/private/nginx.key

   root /var/www/mysite.local
   ...
}
```


### Reverse Proxy 
* Caching Content(reduces load on main server)
* SSL Termination and Logging
* Compress Data (save network bandwidth)
* Only 1 backend server

##### conf.d/myreverseproxy.conf
```c
upstream app_server_7001 {
  server upstream_server_name:7001;
}

server {
  listen 80;
  location /proxy {
    #trailing slash is key
    proxy_pass http://app_server_7001/;
  }
}
```

### Load Balancer
* Offers same capabilities as Reverse Proxy but instead of only connecting to one server on backend, Load Balancer connects to multiple servers
* Enable session persistance ( when client need the same server to accept and respond to all of their requests)

#### Directives
| Method | Directive | Application |
|--------|:----------:|-------------|
| Round Robin(default) | - | Upsteam servers connected 1 at a time |
| Least Connection | least_conn | Upsteam server with least connections |
| IP Hash |  ip_has | session persistance. Connection is made based on the client IP address |
| (All) | weight | upsteam server with higher weight is favoured |

##### conf.d/myloadbalance.conf
```c
upstream roundrobin {
  server upstream_server_name1:7001;
  server upstream_server_name2:7001;
  server upstream_server_name3:7001;
}

upstream leastconn {
  least_conn;
  server upstream_server_name1:7001;
  server upstream_server_name2:7001;
  server upstream_server_name3:7001;
}
upstream iphash {
  ip_hash;
  server upstream_server_name1:7001;
  server upstream_server_name2:7001;
  server upstream_server_name3:7001;
}
upstream weighted {
  server upstream_server_name1:7001 weight=2;
  server upstream_server_name2:7001;
  server upstream_server_name3:7001;
}

server {
  listen 80;
  location /roundrobin {
    proxy_pass http://roundrobin/;
  }
  location /leastconn {
    proxy_pass http://leastconn/;
  }
  location /iphash {
    proxy_pass http://iphash/;
  }
  location /weighted {
    proxy_pass http://weighted/;
  }
}
```

### Compare to Apache
| Apache   |      Nginx      | 
|----------|:-------------:|
| Configuration: XML Syntax|  Configuration: C-like syntax | 
| Distributed .htaccess files |    Centralized location blocks  | 
| Dynamic content is natively processed with modules| Dynamic content requires external processing|
| Static content is less efficient | Static content is more efficient |
| Caching and load balancing capabilities with modules | Native caching and load balancing capabilities | 
