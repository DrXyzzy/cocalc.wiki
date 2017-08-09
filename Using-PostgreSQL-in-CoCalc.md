You can use PostgreSQL inside an CoCalc project to manage data (or just learn about SQL and databases).   You must run your own copy of a PostgreSQL server, then connect to it.

## Step 1: Setup

(only needed once)

In a terminal type something like

```
cd
pg_ctl initdb -D data
echo "unix_socket_directories = '$HOME/data'" >> data/postgresql.conf
echo "unix_socket_permissions = 0700" >> data/postgresql.conf
```

The `data` is the subdirectory where the data files and the communication socket will be stored.

The `unix_socket_*` settings make sure, that the local communication with the database runs through the files
in your own project. The `*_permissions` setting disables reading and writing for anyone else.

## Step 2: Start

```
pg_ctl -D data -l logfile -o "-p 45412" start
```

You may need to change 45412 to something random between 2000 and 60000 until it works.

To check the status, either run `cat logfile` to see the logfile's content or run 

```
pg_ctl -D data status
```

**Tipp**: you can add the last line for starting PostgreSQL at the bottom of your `~.bashrc` file.

## Step 3: Connect to the database

```
export PGHOST=localhost
createdb -p 45412 test
psql -p 45412 test 
```

Output:
```
psql (9.6.1)
Type "help" for help.
 
test=#  
```

and now you're off to the races!

```
test=# create table people (name varchar, age int);
CREATE TABLE
test=# insert into people values ('joe', 10), ('fred', 20);
INSERT 0 2
test=# select * from people;
 name | age
------+-----
 joe  |  10
 fred |  20
(2 rows)
```

You can also use PostgreSQL from Python (e.g., a sage worksheet, Jupyter notebook, script, etc.) like so:
```
import psycopg2
conn = psycopg2.connect("dbname='test' port=45412 host=localhost")
cur = conn.cursor()
cur.execute("SELECT * FROM people")
rows = cur.fetchall()
print "\nShow me the databases:\n"
for row in rows:
    print "   ", row[0]
```
See https://wiki.postgresql.org/wiki/Psycopg2_Tutorial


**WARNING:** If you are going to store sensitive data, consider learning about passwords and users of your PostgreSQL server!

## Step 4: shutting down

After you have finished working with PostgreSQL, this prevents data loss and makes you a good citizen on CoCalc:

```
pg_ctl -D data stop
```