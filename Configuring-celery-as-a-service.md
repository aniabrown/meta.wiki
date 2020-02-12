sudo useradd -M --system -s /bin/bash celery

if jtd_prod/venv does not have group root, get error:

```
Python version: 3.6.9 (default, Sep 11 2019, 16:40:19)  [GCC 4.8.5 20150623 (Red Hat 4.8.5-16)]
Set PythonHome to /var/www/jtd_prod/venv
Fatal Python error: Py_Initialize: Unable to get the locale encoding
ModuleNotFoundError: No module named 'encodings'
```

(does not work if venv is set to a group that root is part of)

If python files aren't set to have root group, get error:

no module jtd (or similar)

currently all other than celery working:
```
total 188
drwxrwxr--.  9 nginx nginx    113 Jan 27 16:30 data
-rwxrwxr--.  1 nginx nginx 172032 Jan 28 16:32 db.sqlite3
drwxrwxr--.  2 root  root      23 Jan 27 16:30 deployment
drwxrwxr--.  2 root  root     124 Jan 27 16:30 docs
drwxrwxr--.  5 root  root     157 Jan 28 16:59 jtd
drwxrwxr--.  2 nginx nginx    134 Jan 28 16:12 logs
drwxrwxr--. 14 root  root    4096 Jan 27 16:30 main
-rwxrwxr--.  1 root  root     535 Jan 27 16:30 manage.py
drwxrwxr--. 12 root  root     236 Jan 27 16:30 network
drwxrwxr--.  2 root  root      33 Jan 27 16:30 nginx
drwxrwxr--. 10 root  root     175 Jan 27 16:30 persistence
drwxrwxr--.  2 root  root     258 Jan 27 16:30 plot_image
drwxrwxr--. 10 root  root     175 Jan 27 16:30 pointcloud
-rwxrwxr--.  1 root  root    3582 Jan 27 16:30 README.md
-rwxrwxr--.  1 root  root    1244 Jan 27 16:30 requirements.txt
drwxrwxr--. 10 root  root     175 Jan 27 16:30 scomplex
drwxrwxr--.  7 nginx nginx     73 Jan 27 16:30 staticfiles
-rwxrwxr--.  1 root  root     176 Jan 27 16:30 uwsgi.ini
drwxrwxr--.  6 root  root      93 Jan 27 16:30 venv
```


celery seems to launch but can't access database:
```
drwxrwxr--.  9 nginx  nginx    113 Jan 27 16:30 data
-rwxrwxr--.  1 nginx  nginx 172032 Jan 28 18:08 db.sqlite3
drwxrwxr--.  2 celery root      23 Jan 27 16:30 deployment
drwxrwxr--.  2 celery root     124 Jan 27 16:30 docs
drwxrwxr--.  5 celery root     157 Jan 28 16:59 jtd
drwxrwxr--.  2 nginx  nginx    134 Jan 28 16:12 logs
drwxrwxr--. 14 celery root    4096 Jan 27 16:30 main
-rwxrwxr--.  1 celery root     535 Jan 27 16:30 manage.py
drwxrwxr--. 12 celery root     236 Jan 27 16:30 network
drwxrwxr--.  2 celery root      33 Jan 27 16:30 nginx
drwxrwxr--. 10 celery root     175 Jan 27 16:30 persistence
drwxrwxr--.  2 celery root     258 Jan 27 16:30 plot_image
drwxrwxr--. 10 celery root     175 Jan 27 16:30 pointcloud
-rwxrwxr--.  1 celery root    3582 Jan 27 16:30 README.md
-rwxrwxr--.  1 celery root    1244 Jan 27 16:30 requirements.txt
drwxrwxr--. 10 celery root     175 Jan 27 16:30 scomplex
drwxrwxr--.  7 celery nginx     73 Jan 27 16:30 staticfiles
-rwxrwxr--.  1 celery root     176 Jan 27 16:30 uwsgi.ini
drwxrwxr--.  6 celery root      93 Jan 27 16:30 venv
```

Works (with celery running as root)
```
drwxrwxr--.  9 root  root         113 Jan 27 16:30 data                                       
-rwxrwxr--.  1 nginx nginx     181248 Jan 29 12:32 db.sqlite3                                 
drwxrwxr--.  2 root  root          23 Jan 27 16:30 deployment                                 
drwxrwxr--.  2 root  root         124 Jan 27 16:30 docs                                       
drwxrwxr--.  5 root  root         181 Jan 29 12:31 jtd                                        
drwxrwxr--.  2 nginx nginx        134 Jan 29 10:40 logs                                       
drwxrwxr--. 14 root  root        4096 Jan 27 16:30 main                                       
-rwxrwxr--.  1 root  root         535 Jan 27 16:30 manage.py                6,40          All
drwxrwxr--. 12 root  root         236 Jan 27 16:30 network
drwxrwxr--.  2 root  root          33 Jan 27 16:30 nginx
drwxrwxr--. 10 root  root         175 Jan 27 16:30 persistence
drwxrwxr--.  2 root  root         258 Jan 27 16:30 plot_image
drwxrwxr--. 10 root  root         175 Jan 27 16:30 pointcloud
-rwxrwxr--.  1 root  root        3582 Jan 27 16:30 README.md
-rwxrwxr--.  1 root  root        1244 Jan 27 16:30 requirements.txt
drwxrwxr--. 10 root  root         175 Jan 27 16:30 scomplex
drwxrwxr--.  7 nginx webserver     73 Jan 27 16:30 staticfiles
-rwxrwxr--.  1 root  root         176 Jan 27 16:30 uwsgi.ini
drwxrwxr--.  6 root  root          93 Jan 27 16:30 venv
```

To get two celery services to run with the same rabbitmq service, need to create vhosts and set as broker in both the service script:
```
[Unit]
Description=Celery Service
After=network.target

[Service]
Type=forking
EnvironmentFile=/etc/celery/conf.d/celery_prod
WorkingDirectory=/var/www/jtd_prod
ExecStartPre=/bin/bash -c 'mkdir -p /run/celery; chown celery:celery /run/celery'
ExecStart=/bin/sh -c '${CELERY_BIN} multi start ${CELERYD_NODES} \
  --broker=amqp://user:pwd@localhost/jtd_prod \
  -A ${CELERY_APP} --pidfile=${CELERYD_PID_FILE} \
  --logfile=${CELERYD_LOG_FILE} --loglevel=${CELERYD_LOG_LEVEL} ${CELERYD_OPTS}'
ExecStop=/bin/sh -c '${CELERY_BIN} multi stopwait ${CELERYD_NODES} \
  --pidfile=${CELERYD_PID_FILE}'
ExecReload=/bin/sh -c '${CELERY_BIN} multi restart ${CELERYD_NODES} \
  --broker=amqp://user:pwd@localhost/jtd_prod \
  -A ${CELERY_APP} --pidfile=${CELERYD_PID_FILE} \
  --logfile=${CELERYD_LOG_FILE} --loglevel=${CELERYD_LOG_LEVEL} ${CELERYD_OPTS}'

[Install]
WantedBy=multi-user.target
```

and in project/settings.py:
```
CELERY_BROKER_URL='amqp://user:pwd@localhost:5672/jtd_prod'
```

Set up vhost using:
```
$ sudo rabbitmqctl add_user myuser mypassword

$ sudo rabbitmqctl add_vhost myvhost

$ sudo rabbitmqctl set_user_tags myuser mytag

$ sudo rabbitmqctl set_permissions -p myvhost myuser ".*" ".*" ".*"

```

## setting up jtd_dev
create `/etc/systemd/system/celery_dev.service`

```
[Unit]
Description=Celery Service
After=network.target

[Service]
Type=forking
EnvironmentFile=/etc/celery/conf.d/celery_dev
WorkingDirectory=/var/www/jtd_dev
ExecStartPre=/bin/bash -c 'mkdir -p /run/celery; chown celery:celery /run/celery'
ExecStart=/bin/sh -c '${CELERY_BIN} multi start ${CELERYD_NODES} \
  --broker=amqp://rabbitmq_dev:pwd@localhost/jtd_dev \
  -A ${CELERY_APP} --pidfile=${CELERYD_PID_FILE} \
  --logfile=${CELERYD_LOG_FILE} --loglevel=${CELERYD_LOG_LEVEL} ${CELERYD_OPTS}'
ExecStop=/bin/sh -c '${CELERY_BIN} multi stopwait ${CELERYD_NODES} \
  --pidfile=${CELERYD_PID_FILE}'
ExecReload=/bin/sh -c '${CELERY_BIN} multi restart ${CELERYD_NODES} \
  --broker=amqp://rabbitmq_dev:pwd@localhost/jtd_dev \
  -A ${CELERY_APP} --pidfile=${CELERYD_PID_FILE} \
  --logfile=${CELERYD_LOG_FILE} --loglevel=${CELERYD_LOG_LEVEL} ${CELERYD_OPTS}'

[Install]
WantedBy=multi-user.target
```

Create new rabbitmq vhost:
```
sudo rabbitmqctl add_user rabbitmq_dev pwd
sudo rabbitmqctl add_vhost jtd_dev
sudo rabbitmqctl set_permissions -p jtd_dev rabbitmq_dev ".*" ".*" ".*"
```

create `/etc/celery/conf.d/celery_dev`
```
# Name of nodes to start
# here we have a single node
CELERYD_NODES="worker_dev"
# or we could have three nodes:
#CELERYD_NODES="w1 w2 w3"

# Absolute or relative path to the 'celery' command:
CELERY_BIN="/var/www/jtd_dev/venv/bin/celery"
#CELERY_BIN="/virtualenvs/def/bin/celery"

# App instance to use
# comment out this line if you don't use an app
CELERY_APP="jtd"
# or fully qualified:
#CELERY_APP="proj.tasks:app"

# Where to chdir at start.
#CELERY_CHDIR="/var/www/jtd_dev"

# How to call manage.py
CELERYD_MULTI="multi"

# Extra command-line arguments to the worker
CELERYD_OPTS="--concurrency=2"

# - %n will be replaced with the first part of the nodename.
# - %I will be replaced with the current child process index
#   and is important when using the prefork pool to avoid race conditions.
CELERYD_PID_FILE="/var/run/celery/%n.pid"
CELERYD_LOG_FILE="/var/log/celery/%n%I.log"
CELERYD_LOG_LEVEL="DEBUG"
```

In `/var/www/jtd_dev`
```
chown -R nginx:nginx db.sqlite3
chown -R nginx:nginx logs
chown -R nginx:webserver staticfiles
```

Create `/etc/nginx/conf.d/jtd_dev.conf`
```
server{
    listen 8000;
    server_name _;

    access_log /var/log/nginx/jtd_dev.access.log;
    error_log /var/log/nginx/jtd_dev.error.log;

    client_max_body_size 100M;

    location /static/ {
        alias /var/www/jtd_dev/staticfiles/;
    }

    location / {
        include     uwsgi_params;
        uwsgi_pass  unix:/run/uwsgi/jtd_dev.sock;
    }
}
```

enable service: `sudo systemctl enable celery_prod`

start service: `sudo systemctl start celery_prod`

## common

## restart

Dev:

```
sudo uwsgi --reload /run/uwsgi/jtd_dev.pid
sudo systemctl restart celery_dev
```

## Permissions on created files
From `jtd_dev`

```
sudo chmod g+s logs
```

May also need
```
sudo chmod g+s data
``` 
