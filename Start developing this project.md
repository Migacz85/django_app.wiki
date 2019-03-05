:!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Install project using provided script](#install-project-using-provided-script)
- [Manually start the project using this commands](#manually-start-the-project-using-this-commands)
    - [Tip: Quick entering to virtual environment and starting the server](#tip-quick-entering-to-virtual-environment-and-starting-the-server)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


There are two methods to start developing this project one is manual and second
is using automated script that is provided on this repository.


## Install project using provided script 
*Unix/Linux/Mac only*

1. Clone project `git clone https://github.com/Migacz85/django_app.git`
2. Inside cloned project run script `source deploy.sh`
3. You will have 3 options to choose:
	- Start new project 
	- Create remote repository on heroku
	- Run server and develop locally  

This should run the server locally in your browser. If you will inspect `deploy.sh` by 
editing this file. You will discover that environmental variables can be set there for your needs.
Search for following lines of code  to set up your environment: 

```bash
  port = 5003
	export DEVELOPMENT=1
	export HOSTNAME='localhost'
  export SECRET_KEY=$(<secret.key)
```

Note !*  You can check your environmental variables on your system by typing `env`
in console. This command will print them all. Be careful to not overwrite them. 

*Note 2 !* Once you will set environmental variables deleting them from the script is not enough. To
delete them you need to explicitly use `unset MYENV`.


## Manually start the project using this commands
To start developing the  project locally you need to make following steps:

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


#### Tip: Quick entering to virtual environment and starting the server
If you are often use python this can be a good trick for quick creating and entering to the virtual environment and running the server: (just add this to your .bash_profile or .bashrc) 

```
alias env-init="python -m venv venv"
alias env-enter="source venv/bin/activate"
alias env-show="pip3 freeze --local"
alias env-install="sudo pip3 install -r" 
alias run="python3 manage.py runserver localhost:5000" 
```

Remember to update your shell with new settings (select .zshrc, .bashrc, or
whatever file you are currently using to control your shell):

`source ~/.bashrc` 


