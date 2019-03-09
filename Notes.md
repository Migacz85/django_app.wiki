When developing django on heroku I discovered that version 1.11.15 was in
conflict with version 3.7.2. The
 [official documentation](http://https://docs.djangoproject.com/en/2.1/faq/install/) 
stated that they released stable release 1.11.17 and 1.11.19 that is supporting this version of
python.  However I discovered vulnerabilities like that:

```log
CVE-2019-6975 More information moderate severity Vulnerable versions: < 1.11.19
Patched version: 1.11.19 Django 1.11.x before 1.11.19, 2.0.x before 2.0.11, and
2.1.x before 2.1.6 allows Uncontrolled Memory Consumption via a malicious
attacker-supplied value to the django.utils.numberformat.format() function.
```

This is the reason why I decided to try the latest available Django. 

