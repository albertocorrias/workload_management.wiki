These are the general guidelines. See [#35](https://github.com/albertocorrias/workload_management/issues/35) for the tenant-specific aspects, which are now a must. 

* Install all pre-requisites and checkout the code (see README)
* Set up the database
  * `sudo su - postgres`
  * `psql`
  * `CREATE DATABASE workload_db;`
  * `CREATE USER workload_user WITH PASSWORD '******';`
  * `GRANT ALL PRIVILEGES ON DATABASE workload_db TO workload_user;`
  * Connect to the newly created Database `\c workload_db;` and then `GRANT CREATE ON SCHEMA public TO workload_user;` (see #26)

The settings for`workload_db` and `workload_user` are as follows
* There must be a file in the home directory `~/.pg_service.conf` which includes the block
```
[workload_service] 
host=localhost
user=workload_user
dbname=workload_db
port=5432
```
* There must be a `.pgpass` file in the main app directory (this is the one where `manage.py` is located) with content
```
#hostname:port:database:username:password
localhost:5432:workload_db:workload_user:******

```
where ***** is the same password set above. This `.pgpass` file must have a `chmod 0600 .pgpass` permission set up applied to it.

Before migrating, add ```export DJANGO_DEVEL_KEY="*********************"``` at the end of .venv/bin/activate

Finally `python manage.py migrate` should work.

At this point, the DB is empty. We need a superuser
```
python manage.py createsuperuser
```
and follow the instructions






