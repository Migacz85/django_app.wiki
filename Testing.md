<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Testing](#testing)
  - [Automated testing:](#automated-testing)
  - [List of automated tests](#list-of-automated-tests)
  - [Coverage](#coverage)
    - [Manual Coverage](#manual-coverage)
- [Manual tests](#manual-tests)
    - [[pass] Registration of the user](#pass-registration-of-the-user)
    - [[pass] Login page test](#pass-login-page-test)
    - [[pass] Adding new issues](#pass-adding-new-issues)
    - [[pass] Vote button in bug section is adding one vote](#pass-vote-button-in-bug-section-is-adding-one-vote)
    - [[pass] Bug Vote button is working correctly for all users](#pass-bug-vote-button-is-working-correctly-for-all-users)
    - [[pass] Vote button in feature section](#pass-vote-button-in-feature-section)
    - [[pass] Cart should allow to delete items from the list](#pass-cart-should-allow-to-delete-items-from-the-list)
    - [[pass] Checkout after payment should upvote all features in cart](#pass-checkout-after-payment-should-upvote-all-features-in-cart)
    - [[pass] When card number is incorrect display message to the user about that](#pass-when-card-number-is-incorrect-display-message-to-the-user-about-that)
    - [[fail] When calling directly the link  https:/domain.com/checkout/cart_success/ item should not be](#fail-when-calling-directly-the-link--httpsdomaincomcheckoutcart_success-item-should-not-be)
    - [[pass] Features/Issues should show total number of categorized by status issues on chart page](#pass-featuresissues-should-show-total-number-of-categorized-by-status-issues-on-chart-page)
  - [[pass] Actions that are reserved for logged users should redirect not logged user to login page](#pass-actions-that-are-reserved-for-logged-users-should-redirect-not-logged-user-to-login-page)
- [Bugs](#bugs)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


## Testing

### Automated testing:

If you just want to run automated test locally in shell run:

`python manage.py test`

or if you sourced `deploy.sh` and typed 3 just type:

`t`

Results of automated testing can be found in coverage html report [in this link](https://migacz85.github.io/django_app/htmlcov/)

All test files can be found in directory /master/app_name/
- test_form.py
- test_models.py
- test_views.py
files. 

Explanation of what automated tests are suppose to test can be found in 
doc strings in every automated test. 

### List of automated tests

Here the list of automated tests:  (Can be a little different from what is in code)

Check this file:
[Home tests](https://github.com/Migacz85/django_app/blob/master/Home/test_views.py)
If you are looking for this tests:

- """Home page is loading home.html"""
- """Register is using registration.html"""
- """Register link on post is returning status 200"""
- """Register page can create an new user when details are valid"""
- """Login page on post is returning status 200"""
- """Login page is redirecting to home page if user is logged in"""

Check this file:
[Mail test](https://github.com/Migacz85/django_app/blob/master/Home/test_mail.py)
If you are looking for this tests:

- """ Test if the sending message is correct

Check this file:
[Form tests](https://github.com/Migacz85/django_app/blob/master/Home/test_forms.py)
If you are looking for this tests:

- """Test for matching passwords in  registration form"""
- """Form is not valid when user don't enter a password"""
- """Form is valid only when user enter name and password"""

### Coverage 

If you will want for example run:
- coverage report
- check the results
- and then decide to update html coverage of your local and remote repository
with commit name "Update: html Coverage"
 
You can simply run `source deploy.sh` choose 5 and press enter.

#### Manual Coverage 

If you don't want to use script above you can do them manually:

1. To be able to write automated test and run them first install coverage:

`pip3 install coverage`

2. Test individual app in your Django project by using command:

 `coverage run --source=your_app_name manage.py test`

3. For generating a coverage test in html simply type:

`coverage html` 

## Manual tests

#### [pass] Registration of the user

1. Go to register page
2. Type username, mail, password1, password2
3. Click register.

Expectation:

1. Redirect logged user to the home page
2. Create new user in db
3. Display successful message. 

#### [pass] Login page test 

1. Go to the login page 
2. Type username and password
3. Enter login

Expectation:

1. Log the user in. 
2. Display successful message. 
3. Show the logout link
4. Hide register and login link from navigation

#### [pass] Adding new issues

1. Go to the Bugs or Features
2. Click Add new Bug/Features
3. In form select Bug/Feature
4. Fill title, content, image, tag forms
5. Click submit

Expectation:

A new bug/feature should be created with:

- 0 Votes,
- 0 Comments,
- Current date and time, 
- Image should be in post, (And image should be stored on amazon s3)

Site should redirect to newly created issue where user can:

- edit newly created issue
- go back to the bug list

#### [pass] Vote button in bug section is adding one vote

1. Go to the bug webpage
2. Select one bug from the list (you will be redirected to details of this issue) 
3. Click on vote
4. Second time click on vote

Expectation:

Vote button should toggle and add one, and take one point in votes.

#### [pass] Bug Vote button is working correctly for all users 


1. Go to the bug webpage
2. Select one bug from the list (you will be redirected to details of this issue) 
3. Click on vote
4. Logout and login to another user account 
4. Go to the same issue that was previously upvoted. 
6. Click upvote

Vote button should add one and then toggle and add one, and take one point in votes.


#### [pass] Vote button in feature section

1. Go to the feature webpage
2. Select one feature from the list (you will be redirected to details of this issue) 
3. Click on vote

Expectation: 

Vote button should change and indicate that this issue was added to the cart. 
Clicking on cart webpage should show added feature on the list.
Clicking again on vote button should remove item from the cart. 

#### [pass] Cart should allow to delete items from the list

1. Add few features to the cart 
2. Click trash icon 

Expectation:

Item should be removed from the cart

#### [pass] Checkout after payment should upvote all features in cart
 
1. Add 4242 4 times in credit card number
2. add 111 in CVV field
3. Select Month and Year
4. Click 'Pay Now' 

Expectation:

All features that were in the cart should be upvoted
If user bought already a vote for specified feature he 
still should be able to vote on the same feature.

#### [pass] When card number is incorrect display message to the user about that

1. Enter not valid credit card 4242
2. Security code 111
3. Click pay

Expectation:

Site should inform that "We were unable to pay using this card"

#### [fail] When calling directly the link  https:/domain.com/checkout/cart_success/ item should not be
upvoted 

1. Go to your browser.
2. Add to the root url of webapp '/checkout/cart_success'

Expectation:

Features from cart should not be upvoted 


#### [pass] Features/Issues should show total number of categorized by status issues on chart page

1. Go to chart page
2. Check charts 
3. Go to the feature/bug section and add one 
4. Come back to chart page 

Expectation:
Charts should show new properly counted values

### [pass] Actions that are reserved for logged users should redirect not logged user to login page

1. Go to details of bug/feature click upvote.
2. Go to bug/feature list and click add new button.

Expectation:

Redirect to login page.


## Bugs 

Bugs that were left unfixed:

- When using pygal charts are surrounded by `b'\n '` text
This is causing error in console:
`Uncaught SyntaxError: Invalid or unexpected token`
What is strange that this error message is not showing up on Django 1.+ when implemented that way. So I just opened an issue for that:

However I opened an issue that [can be checkout here](https://github.com/Kozea/pygal/issues/461)

- When user is resetting password it should be checked firstly in database if email exist.
Currently no information is given to the user if email is not in db. But that should be implemented.
