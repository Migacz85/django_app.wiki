## Setup secrets environment variables on heroku and localhost

1. If you don't have file `secret.sh` create it.

`touch secret.sh`

2. Set your secrets like that:

```bash
# Secrets for AWS s3
export AWS_ACCESS_KEY_ID='your_secret'
export AWS_SECRET_ACCESS_KEY='your_secret'
# Secrets for stripe 
export STRIPE_PUBLISHABLE='your secret'
export STRIPE_SECRET='your secret'
```

3. Run provided script 

`bash deploy.sh`

4. Choose option 4 for setting heroku press 3 set localhost

Your environment variables will be set on heroku. And if you will run
`deploy.sh` with option 3 (for localhost development). Your localhost app will also respect them.

*Note: your secret key for django will be generated automatically, will be different from localhost 
and it will be on heroku after running the script*


