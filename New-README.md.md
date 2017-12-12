#  Housing Services Victoria Project

[![Travis](https://travis-ci.org/CodeforAustralia/vhs.svg?branch=master)]() <img src="https://img.shields.io/badge/license-GPL-yellowgreen.svg">

### Built With
Laravel 5.4

### Requirements
To run your own version of this web application, install it on a LAMP or LEMP (Linux, nginx, MySQL and PHP) stack. Familiarity with Laravel 5.4+ is required.

The recommended technical stack is:
<ul type="square">
    <li>Apache / nginx</li>
    <li>PHP 7+</li>
    <li>MySQL 5.6+</li>
    <li>Composer</li>
    <li>Laravel - see <a href="https://laravel.com/docs/5.4/installation" target="_blank">https://laravel.com/docs/5.4/installation</a> for more detailed installation instructions</li>
</ul>

### To Generate Data
<b>In order to seed the database with some initial data</b>, you will need to run:-
```
composer dump-autoload
php artisan db:seed
```

This command will
<ul type="square">
    <li>create a list of all Victorian postcodes and suburbs</li>
    <li>create a list of correspondence templates</li>
    <li>create a list of some sample services<br/> 
(that the Department may provide, at this point they are fictional)</li>
    <li>assign the services to existing users</li>
</ul>

Now if you do not have any users in the system yet, you may need to re-run the last step after you have entered or generated some users. The command to do that would be:-

```
php artisan db:seed --class=UserServicesTableSeeder
```

To generate new users, go to the following URL <a href="">https://&lt;your instance&gt;/database</a>. This will generate up to 10 users with user addresses (with random postcodes and related suburbs.)

The first user generated will be an administrator with the login credentials:-
<ul type="none">
<li>E-mail : test@test.com.au</li>
<li>Password: TestPassword</li>
</ul>

```diff
- It is IMPORTANT to immediately change the admin user login details!
* It is IMPORTANT to immediately change the admin user login details!
+ It is IMPORTANT to immediately change the admin user login details!
# It is IMPORTANT to immediately change the admin user login details!
```
<span style="color:red;">It is IMPORTANT to immediately change the admin user login details!</span>

### Notes for the Email Notification

The notification will work when you go to
http://YOURAPPURL/notification

The notification will be sent to the logged in user.

### API Credentials
You may edit the API credentials for TWILIO and Mailgun in the .env file.

### Team
********************
<ul>
    <li>Tatiana Lenz</li>
    <li>Teresa Villanueva</li>
    <li>Rachelle Salvadora</li>
</ul>

### Acknowledgement
********************

A number of FOSS (Free and Open Source) libraries have been used.
<ul>
   <li>Laravel 5.4 - <a href="https://github.com/laravel/laravel#license" target="_blank">MIT license</a></li>
   <li>jQuery 3.2.1 - <a href="https://getbootstrap.com/docs/3.3/getting-started/#license-faqs" target="_blank">MIT license</a></li>
   <li>Bootstrap 3.3.7 - <a href="https://github.com/necolas/normalize.css/blob/master/LICENSE.md" target="_blank">MIT license</a></li>
   <li><a href="https://github.com/legalthings/pdf.js-viewer" target="_blank">PDF.js</a> which is a built of pdf.js 1.7.354 - <a href="https://github.com/mozilla/pdf.js/blob/master/LICENSE" target="_blank">Apache 2.0 License</a></li>

</ul>


