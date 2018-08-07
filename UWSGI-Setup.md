### Setup Python virtual environment
```
cd ocr/
virtualenv -p python3 venv
source venv/bin/activate
(venv) pip install -r requirements.txt
```
### Set up ini file for app
```
sudo cp ocr.ini.sample ocr.ini
## Set correct paths, user, group, etc.
sudo nano ocr.ini
sudo mv ocr.ini /etc/uwsgi-emperor/vassals/
```
### Set up as service
```
sudo systemctl stop uwsgi-emperor
sudo systemctl disable uwsgi-emperor
```
Copy emperor.uwsgi.sample to /etc/systemd/system/emperor.uwsgi.service
```
sudo systemctl daemon-reload
sudo systemctl enable nginx emperor.uwsgi
sudo systemctl reload nginx
sudo systemctl start emperor.uwsgi
```
Create Nginx site config (adjust paths and server name)
```
server {
    listen 80;
    server_name .ocr.idiginfo.org;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name .ocr.idiginfo.org;

    charset utf-8;

    location / {
        include uwsgi_params;
        uwsgi_pass unix:/data/web/ocr/ocr.sock;
    }

    location /static {
        alias /data/web/ocr/app/static;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }
	
	
    access_log off;
    error_log  /var/log/nginx/ocr.idiginfo.org-error.log error;

    sendfile off;

    client_max_body_size 100m;

    ssl_certificate /etc/letsencrypt/live/idiginfo.org/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/idiginfo.org/privkey.pem;
}
```
### Notes
- Might be necessary to change the user-group in /etc/uwsgi-emperor/emperor.ini
- Might be necessary to move sock to /home/user so permissions work
- Might be necessary to chown ocr.ini to user-group

