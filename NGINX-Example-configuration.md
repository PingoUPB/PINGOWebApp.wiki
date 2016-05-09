# Example NGINX config, sent to us by a user.
This config serves myPINGO via SSL (and forces https), has SPDY enabled and uses one Ruby-App-Server instance (e. g. Thin).

    server {
        listen 80;
        listen [::]:80;
        server_name mypingo.yourdomain.de;
 
        location / {
                return 301 https://$server_name$request_uri;
        }
    }
     
    server {
        listen 443 ssl spdy;
        listen [::]:443 ssl spdy;
        server_name mypingo.yourdomain.de;
 
        #root html;
        #index index.html index.htm;
        root /opt/PINGOWebApp/public;
 
        ssl_certificate /etc/ssl/pingo_test/mypingo_cert.crt;
        ssl_certificate_key /etc/ssl/pingo_test/mypingo_key.key;
 
        ssl_session_timeout 5m;
 
        ssl_protocols SSLv3 TLSv1 TLSv1.1 TLSv1.2;
        ssl_ciphers "HIGH:!aNULL:!MD5 or HIGH:!aNULL:!MD5:!3DES";
        ssl_prefer_server_ciphers on;
 
        access_log /var/log/pingo/mypingo-access.log;
        error_log /var/log/pingo/mypingo-error.log error;
 
        location / {
                try_files $uri @backend;
        }
 
        location @backend {
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-Host $host;
                proxy_set_header X-Forwarded-Server $host;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                #proxy_pass http://127.0.0.1:5000;  # use this if served on a http port
                proxy_pass http://unix:/tmp/pingo.sock:;   # use this if served on a unix socket
        }
    }

We might also upload an excerpt from our own config file in the future.