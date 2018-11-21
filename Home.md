## Welcome to the Dad's Garage wiki!

### What is Dad's Garage?
Dad's Garage is a simple all-in-one website with a built in content management system (CMS) that allows you to manage your vehicle inventory. 

### How to Install Dad's Garage?
What you need:
* Web Server (running PHP)
* Database

Now, don't be scared away by those two requirements if you're not technically savvy. This entire system was built with the average Joe in mind. You can simply use an online hosting solution, such as GoDaddy, to upload the install file and host your database. You will need some information regarding the database connection, but we'll get to that in a little bit.

1. Once you have your web server setup, simply download the [install.php](https://raw.githubusercontent.com/dynamiccookies/DadsGarage/master/install.php) file (or copy the code, paste it into a notepad/text file, and save it as install.php) and upload it to your web server's directory. 
1. After that, browse to the install.php file. Example: If your domain is www.example.com, go to www.example.com/install.php
1. You should now be presented with the installation page. Click the Install button to begin the install. (Developers can choose a different branch to install at this point if they'd like.)
   1. You will be taking to the Settings page after the install has completed.
1. On the Settings page, you will be asked for the database's Host Name, Database Name, Username, and Password. 
   1. These are the settings from your hosting source. If you used a service like GoDaddy, you'll need to create a new database and enter its information into these fields.
1. Click Save once you've entered the database information and you'll be ready to begin!

### How to Update Dad's Garage?
The Dad's Garage application will automatically check for new versions. To update to a new version, simply click the Update button if it's available. 

Updating the application will not affect any of your data. Your data is stored in your database and the config.ini.php file, neither of which are modified in the update process.