<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Testing](#testing)
  - [Coverage](#coverage)
  - [Manual tests](#manual-tests)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


## Testing

### Automated testing:

Results of automated testing can be found in coverage html report [in this link](https://migacz85.github.io/django_app/htmlcov/)

All test files can be found in directory /master/app_name/
- test_form.py
- test_models.py
- test_views.py
files. 

## Manual tests

### [pass] Registration of the user

1. Go to register page
2. Type username, mail, password1, password2
3. Click register.

Expectation:

1. Redirect logged user to the home page
2. Create new user in db
3. Display successful message. 

### [pass] Login page test 

1. Go to the login page 
2. Type username and password
3. Enter login

Expectation:

1. Log the user in. 
2. Display successful message. 
3. Show the logout link
4. Hide register and login link from navigation

### [pass] Adding new issues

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

### [pass] Vote button in bug section

1. Go to the bug webpage
2. Select one bug from the list (you will be redirected to details of this issue) 
3. Click on vote
4. Second time click on vote

Expectation:

Vote button should toggle and add one, and take one point in votes.


### [pass] Vote button in feature section

1. Go to the feature webpage
2. Select one feature from the list (you will be redirected to details of this issue) 
3. Click on vote

Expectation: 

Vote button should change and indicate that this issue was added to the cart. 
Clicking on cart webpage should show added feature on the list.
Clicking again on vote button should remove item from the cart. 

### [pass] Cart should allow to delete items from the list

1. Add few features to the cart 
2. Click trash icon 

Expectation:

Item should be removed from the cart

### [pass] Checkout after payment should upvote all features in cart
 
1. Add 4242 4 times in credit card number
2. add 111 in CVV field
3. Select Month and Year
4. Click 'Pay Now' 

Expectation:

All features that were in the cart should be upvoted
If user bought already a vote for specified feature he 
still should be able to vote on the same feature.

### [pass] When card number is incorrect display message to the user about that

1. Enter not valid credit card 4242
2. Security code 111
3. Click pay

Expectation:

Site should inform that "We were unable to pay using this card"

### [fail] When calling directly the link  https:/domain.com/checkout/cart_success/ item should not be
upvoted 

1. Go to your browser.
2. Add to the root url of webapp '/checkout/cart_success'

Expectation:

Features from cart should not be upvoted 


### Features/Issues should show total number of categorized by status issues on chart page

1. Go to chart page
2. Check charts 
3. Go to the feature/bug section and add one 
4. Come back to chart page 

Expectation:
Charts should show new properly counted values


## Additional information about how to create automated tests

Test names should start with "test_" string without the quotes. 

1. To run automated tests run in master directory:

`python manage.py test` 

### Coverage 

1. To be able to write automated test and run them first install coverage:

`pip3 install coverage`

2. Test individual app in your Django project by using command:

 `coverage run --source=your_app_name manage.py test`

3. For generating a coverage test in html simply type:

`coverage html` 


## Requirements for this section

In this section, you need to convince the assessor that you have conducted
enough testing to legitimately believe that the site works well. Essentially,
in this part you will want to go over all of your user stories from the UX
section and ensure that they all work as intended, with the project providing
an easy and straightforward way for the users to achieve their goals.

Whenever it is feasible, prefer to automate your tests, and if you've done so,
provide a brief explanation of your approach, link to the test file(s) and
explain how to run them.

For any scenarios that have not been automated, test the user stories manually
and provide as much detail as is relevant. A particularly useful form for
describing your testing process is via scenarios, such as:

1. Contact form:
    1. Go to the "Contact Us" page
    2. Try to submit the empty form and verify that an error message about the required fields appears
    3. Try to submit the form with an invalid email address and verify that a relevant error message appears
    4. Try to submit the form with all inputs valid and verify that a success message appears.

In addition, you should mention in this section how your project looks and
works on different browsers and screen sizes.

You should also mention in this section any interesting bugs or problems you
discovered during your testing, even if you haven't addressed them yet.

If this section grows too long, you may want to split it off into a separate
file and link to it from here.


