1. Vulnerable versions:

When developing django on heroku I discovered that suggested version 1.11.15 was in
conflict with the latest Python version 3.7.2. 
The [official documentation](http://https://docs.djangoproject.com/en/2.1/faq/install/) 
stated that they released stable release 1.11.17 and 1.11.19 that is supporting this version of
python.  However I discovered vulnerabilities like this:

```log
CVE-2019-6975 More information moderate severity Vulnerable versions: < 1.11.19
Patched version: 1.11.19 Django 1.11.x before 1.11.19, 2.0.x before 2.0.11, and
2.1.x before 2.1.6 allows Uncontrolled Memory Consumption via a malicious
attacker-supplied value to the django.utils.numberformat.format() function.
```

This is the reason why I decided to try the latest Django


2. Lack of supporting Travis 
When I was trying to integrate Travis with the latest Django: 

```log 
find a version that satisfies the requirement Django==2.1.7 (from -r
requirements.txt (line 4)) (from versions: 1.1.3, 1.1.4, 1.2, 1.2.1, 1.2.2,
1.2.3, 1.2.4, 1.2.5, 1.2.6, 1.2.7, 1.3, 1.3.1, 1.3.2, 1.3.3, 1.3.4, 1.3.5,
1.3.6, 1.3.7, 1.4, 1.4.1, 1.4.2, 1.4.3, 1.4.4, 1.4.5, 1.4.6, 1.4.7, 1.4.8,
1.4.9, 1.4.10, 1.4.11, 1.4.12, 1.4.13, 1.4.14, 1.4.15, 1.4.16, 1.4.17, 1.4.18,
1.4.19, 1.4.20, 1.4.21, 1.4.22, 1.5, 1.5.1, 1.5.2, 1.5.3, 1.5.4, 1.5.5, 1.5.6,
1.5.7, 1.5.8, 1.5.9, 1.5.10, 1.5.11, 1.5.12, 1.6, 1.6.1, 1.6.2, 1.6.3, 1.6.4,
1.6.5, 1.6.6, 1.6.7, 1.6.8, 1.6.9, 1.6.10, 1.6.11, 1.7, 1.7.1, 1.7.2, 1.7.3,
1.7.4, 1.7.5, 1.7.6, 1.7.7, 1.7.8, 1.7.9, 1.7.10, 1.7.11, 1.8a1, 1.8b1, 1.8b2,
1.8rc1, 1.8, 1.8.1, 1.8.2, 1.8.3, 1.8.4, 1.8.5, 1.8.6, 1.8.7, 1.8.8, 1.8.9,
1.8.10, 1.8.11, 1.8.12, 1.8.13, 1.8.14, 1.8.15, 1.8.16, 1.8.17, 1.8.18, 1.8.19,
1.9a1, 1.9b1, 1.9rc1, 1.9rc2, 1.9, 1.9.1, 1.9.2, 1.9.3, 1.9.4, 1.9.5, 1.9.6,
1.9.7, 1.9.8, 1.9.9, 1.9.10, 1.9.11, 1.9.12, 1.9.13, 1.10a1, 1.10b1, 1.10rc1,
1.10, 1.10.1, 1.10.2, 1.10.3, 1.10.4, 1.10.5, 1.10.6, 1.10.7, 1.10.8, 1.11a1,
1.11b1, 1.11rc1, 1.11, 1.11.1, 1.11.2, 1.11.3, 1.11.4, 1.11.5, 1.11.6, 1.11.7,
1.11.8, 1.11.9, 1.11.10, 1.11.11, 1.11.12, 1.11.13, 1.11.14, 1.11.15, 1.11.16,
1.11.17, 1.11.18, 1.11.20) No matching distribution found for Django==2.1.7
(from -r requirements.txt (line 4)) 
```

Initially I was thinking that travis is not supported in Django 2+ but at the end I implemented
continues integration. Please check the `.travis.yml` file if you want integrate it as well. 

3. The new path() syntax in Django 2.0 does not use regular expressions. 

When trying to setup path

```log
(2_0.W001) Your URL pattern '^$' has a route that contains '(?P<', begins with a '^', or ends with a '$'. This was likely an oversight when migrating to django.urls.path().
```

The new path() syntax in Django 2.0 does not use regular expressions. You want something like:

`path('<int:album_id>/', views.detail, name='detail'),`

If you want to use a regular expression, you can use re_path().

`re_path(r'^(?P<album_id>[0-9])/$', views.detail, name='detail'),`

The old url() still works and is now an alias to re_path, but it is likely to be deprecated in future.

`url(r'^(?P<album_id>[0-9])/$', views.detail, name='detail'),`

4. 

During development I had this kind of error 

```
CVE-2019-11324 More information
high severity
Vulnerable versions: < 1.24.2
Patched version: 1.24.2
The urllib3 library before 1.24.2 for Python mishandles certain cases where the desired set of CA certificates is different from the OS store of CA certificates, which results in SSL connections succeeding in situations where a verification failure is the correct outcome. This is related to use of the ssl_context, ca_certs, or ca_certs_dir argument.
```

That was easy fixable by running: 

`pip install urllib3==1.24.2`

`pip3 freeze --local > requirements.txt` 
