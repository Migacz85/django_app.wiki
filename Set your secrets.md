<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Setup secrets environment variables on heroku and localhost](#setup-secrets-environment-variables-on-heroku-and-localhost)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Setup secrets environment variables on heroku and localhost

1. If you don't have file `secret.sh` create it.

`touch secret.sh`

2. Set your secrets like that:

```bash
# Secrets for AWS s3
export AWS_ACCESS_KEY_ID='your acces key'
export AWS_SECRET_ACCESS_KEY=
# Secrets for sending mails 
export EMAIL_USER=
export EMAIL_PASSWORD=
export SECRET_KEY=$(<secret.key)
# Secrets for stripe 
export STRIPE_PUBLISHABLE=
export STRIPE_SECRET=
echo "Secrets loaded"
```

3. Run provided script 

`source deploy.sh`

4. Choose option 4 for setting heroku press 3 to set localhost and start server

Your environment variables will be set on heroku. And if you will run
`deploy.sh` with option 3 (for localhost development). Your localhost app will also respect them.

*Note: your secret key for django will be generated automatically, will be different from localhost 
and it will be on heroku after running the script*


