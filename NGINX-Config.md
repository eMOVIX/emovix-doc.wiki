/etc/nginx/nginx.conf

```
http {
    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    access_log  /var/log/nginx/access.log  main;

    sendfile            on;
    tcp_nopush          on;
    tcp_nodelay         on;
    keepalive_timeout   65;
    types_hash_max_size 2048;

    include             /etc/nginx/mime.types;
    default_type        application/octet-stream;

    # Set proxy cache path
    proxy_cache_path /var/nginx/cache keys_zone=one:10m;


    # Main website Tomcat instance
    upstream main {
        server localhost:8080;
    }

    upstream mongo {
        server localhost:8081;
    }

    # Load modular configuration files from the /etc/nginx/conf.d directory.
    # See http://nginx.org/en/docs/ngx_core_module.html#include
    # for more information.
    include /etc/nginx/conf.d/*.conf;

    server {
        listen       80;
        #listen       [::]:80 default_server;
        server_name  emovix.udl.cat;
        #root         /usr/share/nginx/html;
        #root         /opt/emovix/emovix-web;
        root            /opt/apache-tomcat-8.0.28/webapps/emovix-web-0.1;

        # Load configuration files for the default server block.
        include /etc/nginx/default.d/*.conf;

        #proxy_cache one;

        location / {
                # Rewrite the URL for logged-in users
                if ($http_cookie ~* "JSESSIONID=([A-Z0-9]*)") {
                        rewrite ^(.*)$ /loggedIn$1 last;
                }

                # Proxy all the requests to Tomcat
                proxy_pass      http://main;
                proxy_set_header  Host $http_host;

                proxy_cache one;
                proxy_cache_min_uses 1;
                proxy_cache_valid  200 302 1m;
                proxy_cache_valid  404 1m;
                proxy_cache_use_stale error timeout invalid_header http_500 http_502 http_503 http_504;
        }

        location /mongo/ {
                proxy_pass http://mongo;
                proxy_set_header Host $http_host;
                expires off;
        }

        # Content for logged-in users should not be cached
    location /loggedIn {
        # Rewrite URL back before forwarding request to backend
        rewrite ^/loggedIn(.*)$ $1 break;

        proxy_pass      http://main;
        proxy_set_header  Host $http_host;

        if ($http_cookie !~* "JSESSIONID") {
            return 404;
        }

    }

    # Admin panel should not be cached
    location /admin {
        proxy_pass      http://main/admin;
        proxy_set_header  Host $http_host;
    }

        error_page 404 /404.html;
            location = /40x.html {
        }

        error_page 500 502 503 504 /50x.html;
            location = /50x.html {
        }
    }
}
```
