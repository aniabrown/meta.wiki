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