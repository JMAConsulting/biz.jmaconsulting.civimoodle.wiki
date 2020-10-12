# Overview

CiviMoodle extension integrates CiviCRM and the Moodle online learning system. Users register and pay for courses in CiviCRM, and the registrations are pushed to Moodle for course enrolment. During the enrolment process, a moodle user account is automatically created (or updated) based on the participant's contact information and Drupal username. The extension only works with Drupal and would need a bit of work to support WordPress and Joomla - a pull request of code or funding would be welcome.

# Installation 

## Setup Moodle
* In Moodle, create a new web service (Site Administration menu » Plugins » Web services » External Services). Name your new service “civimoodle”.  Add the following API calls to the service: 
![](https://user-images.githubusercontent.com/3735621/95454883-a8f99d80-098a-11eb-8897-fbac9f69d3ec.png)
* Create a new user role (Site Administration menu » Users » Permissions » Define Roles) called “webservices”.  Give it the same permissions as a manager, but also allow it to request a token and connect via REST (search permissions for: moodle/webservice:createmobiletoken and webservice/rest:use).
* Create a new user "civicrm" and assign it a password (Site Administration » Users » Accounts » Add a New User).
* Grant the new user the “webservices” role (Site Administration » Users » Permissions » Assign System Roles).
* Get a webtoken.  Visit:
 https://YourMoodleDomain.org/login/token.php?username=civicrm&password=PasswordOfCiviCRMUser&service=civimoodle.  The “token” will be listed inside the quotation marks.


## Setup CiviCRM
* Install the CiviCRM extension (biz.jmaconsulting.civimoodle)
* Go to the CiviCRM Moodle Integration page (Administer menu » System Settings » CiviCRM Moodle Integration) page and provide the following information:
1. Moodle Webtoken - This is the webtoken from above.
2. Moodle domain - This is the URL of your Moodle site, dg https://YourMoodleDomain.org.



# Link an Event to Moodle Courses
After installation, you can link CiviCRM events to one or more Moodle courses, and later you can facilitate Moodle course enrolment via event registration. The steps are as follows:
* Create a new CiviCRM Event, or edit an existing event.
* On the “New Event” page is a new section “Available Courses”.  Select one or more courses to which CiviCRM event participants should be enrolled.
* Save the event.
* If you want to enable online registration for an event with linked Moodle courses, you must be sure to collect a username and password on the registration screen.  On the event’s “Online Registration” tab, ensure that one of your “Include” profiles includes the “Username” and “Password” custom fields from the “Moodle Credentials” field set.

# Enroll a Contact
Registering a CiviCRM contact into an event will automatically add them to the associated Moodle courses, creating a Moodle contact at the same time if necessary.

All CiviCRM contacts must have a Moodle username and password to be enrolled in courses.  On public-facing event registration pages, you can include the fields for the username and password (see above).  For back-end registration, you can manually enter a username and password (see screenshot below).
![](https://user-images.githubusercontent.com/3735621/95455643-d0049f00-098b-11eb-985d-5b40709bca9a.png)
 
## Examples
Below are screenshots showing Moodle before and after a CiviCRM course registration.

### Before event registration(/enrollment) 
![](https://user-images.githubusercontent.com/3735621/95455944-35f12680-098c-11eb-9a7f-32a9b76b06de.png)

### After event registration, user ‘Monish Deb’ is enrolled in course “M1 - Introduction”.
![](https://user-images.githubusercontent.com/3735621/95456106-72bd1d80-098c-11eb-958b-0c55c0a0a9c2.png)


