Helpy was designed with Heroku in mind, and is simple to get up and running by following these steps:

#### Prerequisites:

* An account on Heroku.
* You have installed the Heroku toolbelt and logged in from the command line

#### Installation:

#####1. Clone Helpy to your local system:

    mkdir helpy  
    cd helpy  
    git clone https://github.com/scott/helpy.git  
    heroku login

#####2. Configure and Push to Heroku:

Using your preferred editor, open settings.yml and configure the option.  See [the Settings.yml reference page for more information](https://github.com/scott/helpy/wiki/Settings.yml-Reference).  You will also want to set up Mandrill for email support, and Cloudinary for image support, and add the associated api keys to settings.yml and cloudinary.yml.

Next issue the following commands in your terminal:

    heroku create
    git push heroku master
    heroku run rake db:migrate
    heroku run rake db:seed
    heroku ps:scale web=1
    heroku open

#####3. Optional: Load sample data:

Helpy includes a rake task to populate the database with sample users and support tickets.  Note, this is not easily reversible without resetting the database, so only run this if you wish to test or demo the system:

    heroku run rake db:populate