With new versions coming out regularly, you may wonder how to update your installation.  These are the essential steps:

    cd helpy
    git pull

Wait for the updates to arrive.  Resolve any conflicts (may happen if you have customized anything.)

    bundle install
    RAILS_ENV=production rake assets:precompile
    RAILS_ENV=production rake db:migrate
    service nginx reload && service unicorn restart