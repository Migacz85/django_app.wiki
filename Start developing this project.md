<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Install and run project locally using provided script](#install-and-run-project-locally-using-provided-script)
- [Manually start project using this commands](#manually-start-project-using-this-commands)
    - [Tip: Quick entering to virtual environment and starting the server](#tip-quick-entering-to-virtual-environment-and-starting-the-server)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Install and run project locally using provided script 
*Unix/Linux/Mac*

This is recommended way of running the project locally.

1. Clone project `git clone https://github.com/Migacz85/django_app.git`

 If you will inspect `deploy.sh` by editing this file. You will discover that
environmental variables can be set there for your needs.  Search for following
lines of code  to set up your environment: 

```bash
  port = 5003
	export DEVELOPMENT=1
	export HOSTNAME='localhost'
	export SECRET_KEY=$(<secret.key)
```
Also setup your secret keys by 
[editing secrets.sh](#https://github.com/Migacz85/django_app/wiki/Setup-your-secrets)

2. Install python dependencies  

	`pip install -r /path/to/requirements.txt`

3. Give permission to run provided script by chmod +x deploy.sh 
4. Inside cloned project run script `source deploy.sh`
5. You will have options to choose:
	- Start new project 
	- Create remote repository on heroku
	- Run server and develop locally  
        - Setup environment variables 

This should run the server locally in your browser.
After running the server following aliases will be avaliable:

- r - run the server again
- m - make migrations
- s - create super user

If you are on windows 10 you should still be able to run provided bash script.
Navigate to features-> Enable linux subsystem -> Go to store and install ubuntu.
Check [this movie](https://www.youtube.com/watch?v=xzgwDbe7foQ) if you are interested.


Note !*  You can check your environmental variables on your system by typing `env`
in console. This command will print them all. Be careful to not overwrite them. 

*Note 2 !* Once you will set environmental variables deleting them from the script is not enough. To
delete them you need to explicitly use `unset MYENV`.


## Manually start project using this commands

In case you have troubles to run the project using provided script you can 
start developing the project locally by making following steps:

1. Clone project 
`git clone this_project_link`
2. Initialize new environment
`python -m venv venv`   
3. Enter to the new environment.
`source venv/bin/activate` 
4. Install project dependencies
`pip install -r /path/to/requirements.txt`  
5. Run the server on your localhost
`python3 manage.py runserver localhost:5000` 
6. [Optional] When you will be done, you can quite virtual environment
`deactivate` 

Set env variables:

```bash
export DEVELOPMENT=1
export HOSTNAME='localhost'
export SECRET_KEY=$(<secret.key)
```

#### Tip: Quick entering to virtual environment and starting the server
If you are often use python this can be a good trick for quick creating and entering to the virtual environment and running the server: (just add this to your .bash_profile or .bashrc) 

```bash
alias env-init="python -m venv venv"
alias env-enter="source venv/bin/activate"
alias env-show="pip3 freeze --local"
alias env-install="sudo pip3 install -r" 
alias run="python3 manage.py runserver localhost:5000" 
```

Remember to update your shell with new settings (select .zshrc, .bashrc, or
whatever file you are currently using to control your shell):

`source ~/.bashrc` 

Afeter that just simply run this command:

`run`

And your project will start on your localhost.
