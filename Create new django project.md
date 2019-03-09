<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

    
## Credits
## Content
- The text for section Y was copied from the [Wikipedia article  Z](https://en.wikipedia.org/wiki/Z)
## Media
- The photos used in this site were obtained from ...
## Acknowledgements
- I received inspiration for this project from X
  /home/migacz/gifs/markdown-vim-error.gif

- [Install preconfigured  Django using deploy.sh script](#install-preconfigured--django-using-deploysh-script)
- [Install Django from scratch](#install-django-from-scratch)
  - [Small tip to get started](#small-tip-to-get-started)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

You can achieve that starting from scratch and use manual method.  or use
deploy script that will do everything for you. I recommend to use deploy.sh
script because is speed up the process.

## Install preconfigured  Django using deploy.sh script

In order this to work its crucial that you have installed following
dependencies:

- heroku [Installation steps](
  https://devcenter.heroku.com/articles/heroku-cli)
- sed 
- git 
- python venv (virtual environment)

Without this dependencies installed script will **FAIL**

*If I missed some dependencies issues are welcome.*

1. Download script using command:

`wget  https://raw.githubusercontent.com/Migacz85/django_app/master/deploy.sh`

2. Run the script `bash deploy.sh`
3. You will have 3 options to choose:
	- Start new project 
	- Create remote repository on heroku
	- Run server and develop locally  
4. Type 1 and press enter

This will:
- Install Django locally
- Make admin
- Create new secret key that will be stored in secret.key file and env
  SECRET_KEY 
- Create env variables:
	- DEVELOPMENT and set to true
	- SECRET_KEY and set it to the value of generated secret.key file
	- HOSTNAME and set it to 'localhost'
- Setup default settings.py file and set:
	- whitenoise,
	- static files,
	- when developing locally 
		- sqlite3.db will be used
	- when developing remotely
		- If env  DATABASE_URL will be set Django will automatically switch to
		  using that database
		- If HOSTNAME will be set it will be added to ALLOWED_HOST  
- Initialize git, (Can be skipped)
- Make first commit (Can be skipped)
- Create new repository on github and push it there.(Can be skipped)

Whole process should take minutes and on the end you should have installed
and configured Django that will be ready to run on your local host and be
easy to deploy on heroku after all.

In order to start your server **source** script: 

- `source deploy.sh`
- open your browser on localhost:5003

For custom behaviour different ports, or value of env variables simply edit 
`deploy.sh` scipt.

*Note*! This script will ask you about project name. Watch carefully output
because if you will provide for example incorrect name of project it would fail. 

## Install Django from scratch

If you have a complete different idea of web app you can start your own new
project by executing this steps: 

1. First enter to virtual environment (You can find this information above)
2. Install Django: `sudo pip3 install django`
3. Start new project in (the command will generate project in root directory)
`django-admin startproject your_project_name .` 
4. You can now run the server and check if its running ` python3 manage.py
runserver localhost:5000`
5. Create your own app: (Close piece of functionality in django)

`django-admnin startapp your_app_name`

### Travis integration 

You can add travis by going to:

- [travis link](travis-ci.org)
- Finding your git repository there and checking
- After that click on small icon 
- Select markdown and paste it to your Readme.md
- Add and confiugre .travis.yml file:

	```python
		language:
		python:
			- "version"
		install: "pip install -r requirements.txt"
		script:
		- SECRET-KEY="secret" ./manage.py test
	```

### Small tip to get started

views.py - file that handles request and response to the browser code is
organised in classes

urls.py  - You should include your classes from views.py in order to assign
them to different urls in urlpatterns list.


6. In settings.py, find this list variable and add name of your app folder:

`INSTALLED_APPS = ['your_app_name' ]`  

7. Don't forget to add your site  to 'ALLOWED_HOSTS' variable.

8. In `your_app_name` create your logic using functions in `views.py` and
connect them with `urls.py` to execute.


