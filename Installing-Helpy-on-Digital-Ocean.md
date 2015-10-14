[Digital Ocean](https://www.digitalocean.com/?refcode=1368cfa70df6) is a premium cloud hosting provider, and is highly recommended for your Helpy site.  These instructions use the Ruby on Rails one click app available from [Digital Ocean](https://www.digitalocean.com/?refcode=1368cfa70df6):

1. Sign up for an account at [Digital Ocean](https://www.digitalocean.com/?refcode=1368cfa70df6)
2. Log in, and create a 2GB Droplet (server) for your Helpy instance. SSH into your new droplet.
3. Clone Helpy to your server:

    `cd /home/rails`
    `git clone https://github.com/scott/helpy.git`
    `cd helpy`

4. Update your database.yml with the supplied password variable:

`nano config/database.yml`
In the production section, change the username to `rails` and the password to `ENV['APP_DATABASE_PASSWORD']` 