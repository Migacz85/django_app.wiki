<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Deployment](#deployment)
- [Install vim on heroku:](#install-vim-on-heroku)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Deployment

Before deployment on external server in settings.py this variable need to be
updated with link to your website: 

`ALLOWED_HOSTS = ['your_website']`
 
This section should describe the process you went through to deploy the project
to a hosting platform (e.g. GitHub Pages or Heroku).

In particular, you should provide all details of the differences between the
deployed version and the development version, if any, including:
- Different values for environment variables (Heroku Config Vars)?
- Different configuration files?
- Separate git branch?

In addition, if it is not obvious, you should also describe how to run your
code locally.

## Install vim on heroku:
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


