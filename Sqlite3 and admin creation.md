# Managing Database From Terminal 

Here is small guide how to check what is database from command line. 
 
## SQLITE3

1. Enter to database
`sqlite3 db.sqlite3`
2. Check what tables you have in db.

`.tables`
3. Show everything in django_migrations

`select * from django_migrations`

4. Migrate 
`python3 manage.py migrate`

5. If you want to see column names with nice formatting
```
.headers on
.mode column
select * from django_migrations
```
6. Use django manage.py script to add admin user:
`python3 manage.py createsuperuser`
  - Type email address
  - Type Password

5. If you want to see column names with nice formatting
```
.headers on
.mode column
select * from django_migrations
```

6. Check if user is actually created:

```
sqlite3 db.sqlite3
.tables
.headers on
.mode column
select * from auth_user; 
```

7. You can now enter to django admin panel on website

enter in url of your website /admin

8. Create sqlite.rc file in home directory

This will make settings persistent.

```
.headers on
.mode column
```


