Welcome to the ocr wiki!

# OCR Install
## Instructions are base on Ubuntu 18.04 using Nginx

Requirements
- Python 3.6
- Tesseract 4
- ImageMagick 7
- virtualenv 
- uwsgi 
- Uwsgi-emperor 
- Uwsgi-plugin-python3 
- python3-dev
- python3-setuptools
- python3-pip


[[Server Setup|Server Setup]]

```
https://chriswarrick.com/blog/2016/02/10/deploying-python-web-apps-with-nginx-and-uwsgi-emperor/
```
Important files:
 - /etc/uwsgi-emperor/vassals/ocr.ini
 - chown www-data.www-data ocr.ini
 - /etc/uwsgi-emperor/emperor.ini
 ```
 [uwsgi]
 module = nginxwsgi
 socket = /home/idiginfo/ocr.sock
 chmod-socket = 666
 master = true
 chdir = /data/web/ocr
 binary-path = /data/web/ocr/venv/bin/uwsgi
 virtualenv = /data/web/ocr/venv
 uid = www-data
 gid = www-data
 processes = 5
 threads = 1
 plugins = python3,logfile
 logger = file:/data/web/ocr/logs/uwsgi.log
 ```
 - /etc/systemd/system/emperor.uwsgi.service
 ```
 [Unit]
 Description=uWSGI Emperor
 After=syslog.target
 
 [Service]
 #ExecStart=/root/uwsgi/uwsgi --ini /etc/uwsgi/emperor.ini
 ExecStart=/usr/bin/uwsgi --ini /etc/uwsgi-emperor/emperor.ini
 # Requires systemd version 211 or newer
 RuntimeDirectory=uwsgi
 Restart=always
 KillSignal=SIGQUIT
 Type=notify
 StandardError=syslog
 NotifyAccess=all
 
 [Install]
 WantedBy=multi-user.target
 ```
 - change user in /etc/uwsgi-emperor/emperor.ini
 - nginx server file
```
server {
    listen 80;
    listen 443 ssl http2;
    server_name .ocrpython.test;

    charset utf-8;

    location / {
        include uwsgi_params;
        uwsgi_pass unix:/home/vagrant/uwsgi.sock;
    }

    location /static {
        alias /home/vagrant/sites/ocr-python/master/app/static;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    access_log off;
    error_log  /var/log/nginx/ocrpython.test-error.log error;

    client_max_body_size 100m;

    ssl_certificate     /etc/nginx/ssl/ocrpython.test.crt;
    ssl_certificate_key /etc/nginx/ssl/ocrpython.test.key;
}
```
