<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Testing](#testing)
  - [Coverage](#coverage)
  - [Manual tests](#manual-tests)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Testing

All test can be found in directory /master/app_name/
- test_form.py
- test_models.py
- test_views.py
files. 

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

### Manual tests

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


