You can use PostgreSQL inside an SMC project to manage data (or just learn about SQL and databases).   You must run your own copy of a PostgreSQL server, then connect to it.  In a terminal type something like
```
pg_createcluster -d data
postgres -p 45412 -D data    
```
You may need to change 45412 to something random between 2000 and 60000 until it works.

Then in another terminal type
```
$ createdb -p 45412 test
$ psql -p 45412 test 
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