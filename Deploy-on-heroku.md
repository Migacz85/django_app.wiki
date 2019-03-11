<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Automatic deployment on heroku](#automatic-deployment-on-heroku)
    - [Save git password locally [optional]](#save-git-password-locally-optional)
    - [Deploy Django using provided script:](#deploy-django-using-provided-script)
    - [Explanation what deploy.sh script will do when executed  with option 2](#explanation-what-deploysh-script-will-do-when-executed--with-option-2)
- [Manually Install vim on heroku:](#manually-install-vim-on-heroku)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Automatic deployment on heroku

#### Save git password locally [optional]

Ensure that you have installed Django app. If you don't have just check Django installation 
section. To speed up process a little bit with deployment. Run this commands to not type again and again 
your password and login when pushing the code to github:

This line will turn on this feature on:

	`git config credential.helper store`

This line will turn off this 

	`git config --unset credential.helper`

#### Deploy Django using provided script:

1. Run the script `bash deploy.sh`
2. You will have 3 options to choose:
	- Start new project 
	- Create remote repository on heroku
	- Run server and develop locally  
3. Type 2 and press enter

#### Explanation what deploy.sh script will do when executed  with option 2

This script will (make actions only on remote server heroku):

- Create new app.  
- Create new postgresql database on heroku.
- Create new super user. 
- Set up new secret key (saved in secret2.key)
- Automatically setup env variables on heroku. 
	- HOSTNAME will be setup up to heroku app link
  - DEVELOPMENT will be turn on. 
		- Is set up like that so you will see that website is running. 
		*- Turn it to 0 in heroku configuration after.*
  - SECRET-KEY will be setup to new secret key that can be accessed in secret2.key file
- Vim plugin for accessing will be turn on
- At the end your deployed link will be automatically open in your browser.
- Synchronize your github repository with the heroku app

 **After running this script (if everything went ok) you don't need to run it again.** 

Just run

- `git add . ` 
- `git commit -m "commit msg"`
- `git push` 

And both heroku and github will be updated.

You will be asked for name of new app on heroku. If you will use illegal
characters your installation will **fail**. 
You can then skip the process by pressing ctrl+c and start again. 
During installation You will be asked few times for your Login to your github
account along with password. Each time you need to provide it. 

If everything will go smoothly you at the end of the script you should have
your app deployed on heroku server. And your website with deployed link
will turn on automatically.

This section should describe the process you went through to deploy the project
to a hosting platform (e.g. GitHub Pages or Heroku).

In particular, you should provide all details of the differences between the
deployed version and the development version, if any, including:
- Different values for environment variables (Heroku Config Vars)?
- Different configuration files?
- Separate git branch?

In addition, if it is not obvious, you should also describe how to run your
code locally.

## Manually Install vim on heroku:

If you will want to see files on remote server using vim you can type:

`heroku run bash`

And after use this script:

```bash	
# Staically linked vim version compiled from https://github.com/ericpruitt/static-vim
# Compiled on Jul 20 2017
mkdir ~/vim
cd ~/vim
curl 'https://s3.amazonaws.com/bengoa/vim-static.tar.gz' | tar -xz
export VIMRUNTIME="$HOME/vim/runtime"
export PATH="$HOME/vim:$PATH"
cd -
```
