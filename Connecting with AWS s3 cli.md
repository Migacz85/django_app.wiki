<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Setup of amazon aws i3](#setup-of-amazon-aws-i3)
  - [General plan for setup amazon s3](#general-plan-for-setup-amazon-s3)
- [Getting started with amazon CLI](#getting-started-with-amazon-cli)
  - [Get access to amazon cli:](#get-access-to-amazon-cli)
- [Configuring accounts](#configuring-accounts)
  - [Advantages of aws-shell:](#advantages-of-aws-shell)
  - [Installation aws and aws-shell cli](#installation-aws-and-aws-shell-cli)
- [Executing initial plan and configuring AWS s3 from shell](#executing-initial-plan-and-configuring-aws-s3-from-shell)
  - [Creating Group](#creating-group)
  - [Creating User and adding it to group](#creating-user-and-adding-it-to-group)
  - [Creating a bucket with policy](#creating-a-bucket-with-policy)
  - [Bucket commads](#bucket-commads)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Setup of amazon aws i3 
### General plan for setup amazon s3

Because heroku is not a server for a storage, external server on s3 need 
to be configured. Here are general steps that's need to be taken to 
configure it.
 
0. Get access to amazon 
1. Create bucket
2. Grant public read access to this bucket
3. Turn on static website hosting
4. Give permission in bucket policy
 		in "Resource" ["arn:aws:s3:::niels-ecommerce/ * "] 
5. Go to iam 
6. Create a group "manage-ecommerce"
7. Create policy 
8. Search for s3
9. Give it a name that make sens to you for example "manage-ecommerce"
10. In Resource put arn from bucket 
11. In Resource put arn from bucket with "/*" at the end 
12. Find policy and attach it to new created group "manage-ecommerce"
13. Create a user and give him a name 
14. Give him a programmatic access 
15. Give him a group permission
16. Download keys from user.
17. Go to bucket grant public read acces to this object

## Getting started with amazon CLI
### Get access to amazon cli:

In order to start you need to have account on amazon web services

1. Create new Group
	1. Open the IAM console.
	2. Give their administrator rights
	3. Create new user
2. Getting secret access keys
	1. Open the IAM console.
	2. In the navigation pane of the console, choose Users.
	3. Choose your IAM user name (not the check box).
	4. Choose the Security credentials tab and then choose Create access key.
	5. To see the new access key, choose Show. Your credentials will look something like this:
		- Access key ID: AKIAIOSFODNN7EXAMPLE
		- Secret access key: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
	6. To download the key pair, choose Download .csv file. Store the keys in a secure location.
7. Run this command and paste credentials generated above.

## Configuring accounts  

`aws configure `

After this process you would be able to manage group and users on i3. 
As well with creations of buckets, moving, syncing, copying files etc. 
Treat this as your "main" access to aws services. In order to use
bucket that will be used from Django site is better to create new group
and user with limited privileges that can access only i3 with specified
bucket.

For different users:

This can be handy for testing how users permissions are acting.
For configuration default account:

`aws configure --profile user_name`

To check on what profile you are on:

`.profile`


### Advantages of aws-shell: 

- fuzzy finding
- autocompletion 	
- help
- vim keybindings

I found `aws-shell` extremely helpful even better from `aws` - in 
terms of manually creating groups and users. But `aws` can be ideal in 
future for scripting. 

### Installation aws and aws-shell cli

1.  Install globally

	`sudo pip install awscli`
	`sudo pip aws-shell` 

2. You can start using it by running 

	`aws`

   Or interactive aws-shell with autocompletion.
  
   `aws-shell`

3. Get information about command in particular service by:

	`aws s3 help`

##  Executing initial plan and configuring AWS s3 from shell  

### Creating Group

0. Run aws-shell

	`aws-shell`

1. Create group	

	`iam create-group --group-name s3websites` 

2. Show groups you have 

	`iam list-groups` 

3. Attaching group policy 

	`iam attach-group-policy --group-name s3websites --policy-arn arn:aws:iam::aws:policy/AmazonS3FullAccess`

4. Check policy group of given group

	`iam list-attached-group-policies --group-name Admins`

### Creating User and adding it to group

1. Add user

	`iam create-user --user-name django`

2. Give user a programmatic access

	`iam create-access-key --user-name django`

3. This will print AccessKeyId with SecretAccessKey

### Creating a bucket with policy

1. Create bucket

`s3 mb s3://unicorn2`

2. Check if bucket is created

`s3 ls` 

3. Grant public read access to this bucket

`s3api put-bucket-acl --bucket unicorn2 --acl public-read`

4. Show Permissions and owners

`s3api get-bucket-acl --bucket unicorn2` 


5. Turn on static website hosting

`aws s3 website s3://www.mywebsite.com --index-document index.html `

6. Add and Check bucket policy status 

`s3api put-bucket-policy --bucket unicorn2 --policy file://policy.json`     

```json
policy.json:
{
   "Statement": [
      {
         "Effect": "Allow",
         "Principal": "*",
         "Action": "s3:GetObject",
         "Resource": "arn:aws:s3:::unicorn2/*"
      },
      {
         "Effect": "Deny",
         "Principal": "*",
         "Action": "s3:GetObject",
         "Resource": "arn:aws:s3:::unicorn2/private/*"
      },
      {
         "Effect": "Allow",
         "Principal": {
            "AWS": "arn:aws:iam::189963384236:user/django"

         },
         "Action": [
            "s3:DeleteObject",
            "s3:PutObject"
         ],
         "Resource": "arn:aws:s3:::unicorn2/*"
      }
   ]
}
```

7. Check policy status

	`s3api get-bucket-policy-status --bucket unicorn2`


### Bucket commads

1. Make/Remove bucket

`s3 mb s3:/mynewbucket`

`s3 rb s3:/mynewbucket`

2. Copying files 

`s3 cp local_file s3:/mydestinationbucket` 

3. Show what is in the bucket by:

`aws s3 ls s3:/bucket_to_check`

4. Manually sync files from folder with server

`aws s3 sync --acl public-read --sse --delete /path/to/static/site/ s3://unicorn2`

The above command will ensure that all the files inside of the
/path/to/static/site/ folder are copied into your bucket. The –acl public-read
option tells Amazon to ensure all the files you upload are publicly readable.
The –sse options tells Amazon to store these files encrypted at rest. The
–delete flag tells Amazon to delete any files from your bucket that don’t exist
in your local folder.


**Super usefull links**

*Start with amazon shell*

https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html
https://aws.amazon.com/cli/
https://github.com/awslabs/aws-shell

*Creating a user*

https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_create.html#id_users_create_cliwpsapi

*Managing groups*

https://docs.aws.amazon.com/IAM/latest/UserGuide/id_groups_manage_delete.html
https://docs.aws.amazon.com/IAM/latest/UserGuide/getting-started_create-admin-group.html?shortFooter=true

*Usage of s3 in command line*

https://youtube.com/watch?v=WrVqrvIQRAI

