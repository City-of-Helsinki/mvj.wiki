The legacy data comes from an oracle database. It is imported into the system with a management command, `python manage.py legacy_import`. The script assumes that you have a `.env` file in the root directory that contains at least the following: 
```
LEGACY_USER='database username here'
LEGACY_PASSWORD='database password here'
LEGACY_HOST='hostname or IP here'
LEGACY_PORT='1521'
LEGACY_SERVICES='XE'
```
You need to change the values so that they point to a server with the database.

You can run the database in a virtual machine, for example using this: https://github.com/hilverd/vagrant-ubuntu-oracle-xe