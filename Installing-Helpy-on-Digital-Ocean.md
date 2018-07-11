[Digital Ocean](https://www.digitalocean.com/?refcode=1368cfa70df6) is a premium cloud hosting provider, and is highly recommended for your Helpy site.  These instructions use the Ruby on Rails one click app available from [Digital Ocean](https://www.digitalocean.com/?refcode=1368cfa70df6):

##### 1. Sign up for an account at [Digital Ocean](https://www.digitalocean.com/?refcode=1368cfa70df6)

##### 2. Log in, and create a 2GB Ruby on Rails Droplet (server) for your Helpy instance. 
This creates a fully configured server, that needs just a little bit of configuration to get Helpy running.  SSH into your new droplet.

##### 3. Clone Helpy to your server:

    cd /home/rails
    git clone https://github.com/scott/helpy.git
    cd helpy

##### 4. Update your database.yml with the supplied password variable:

    nano config/database.yml
    In the production section, change the username to `rails` and the password to `ENV['APP_DATABASE_PASSWORD']` 

##### 5. Install Gems:

    gem install json -v '1.8.2' && gem install unf_ext -v '0.0.6' && gem install bcrypt -v '3.1.10' && gem install byebug -v '4.0.1' && gem install ffi -v '1.9.8' && gem install hitimes -v '1.2.2' && gem install pg -v '0.18.1' && gem install raindrops -v '0.13.0' && gem install rdiscount -v '2.1.8' && gem install therubyracer -v '0.12.1' && gem install unicorn -v '4.8.3' && gem install web-console -v '2.1.2'
    bundle install

##### 6. Create and change permissions on the production.log

    touch /home/rails/helpy/log/production.log
    chmod 0664 /home/rails/helpy/log/production.log

##### 7. Create and Prepare the database

    RAILS_ENV=production rake assets:precompile
    su rails
    . /etc/default/unicorn
    RAILS_ENV=production rake db:create
    RAILS_ENV=production rake db:migrate
    RAILS_ENV=production rake db:seed
    exit
    chown -R rails: /home/rails/helpy

##### 8. Remove incompatible GEM versions

    gem uninstall raindrops -v '0.15.0' && gem uninstall unicorn -v '4.9.0' && gem uninstall rack -v '1.6.4'

##### 9. Configure and restart the Webserver:

Add the location of the Helpy site in the server config files.  Replace `rails_project` with `helpy` in each of the following files:

    nano /etc/unicorn.conf
    nano /etc/default/unicorn
    nano /etc/nginx/sites-enabled/rails

##### 10. Configure the settings and restart the server

    nano settings.yml
    nano cloudinary.yml
    service nginx reload && service unicorn restart