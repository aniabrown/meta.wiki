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