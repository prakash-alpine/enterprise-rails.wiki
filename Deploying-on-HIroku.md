

### References

1. Set up Hiroku client on MacOSX http://sourabhbajaj.com/mac-setup/Heroku/README.html
2. Build and deploy with Docker https://devcenter.heroku.com/articles/docker
3. Getting started with Ruby on Heroku https://devcenter.heroku.com/articles/getting-started-with-ruby#introduction
4. Deploying Ruby on Rails applications on Heroku  https://devcenter.heroku.com/articles/deploying-ruby-and-rails
5. Deploying Rails applications on Heroku with Puma web server https://devcenter.heroku.com/articles/deploying-rails-applications-with-the-puma-web-server
6. Rails 4 on Heroku https://devcenter.heroku.com/articles/rails4
7. Getting started with Rails 4 on Heroku https://devcenter.heroku.com/articles/getting-started-with-rails4
8. Heroku CLI https://devcenter.heroku.com/categories/command-line
9. Heroku Postgres https://devcenter.heroku.com/articles/heroku-postgresql
10.Heroku images on Docker Hub  https://hub.docker.com/u/heroku/
11. MongoDB on Heroku https://devcenter.heroku.com/articles/mongohq
12. Deploying Docker Rails App  https://blog.codeship.com/deploying-docker-rails-app/
13.

### Prerequisites

1. MacOSX 10.8 or higher
2. Rails 4.2.x
3. xxx


### Environment Variables

    export RAILS_HOME=<path to project directory>
    export RAILS_ENV=development
    export RAILS_PORT=3000
    export DATABASE_HOST=localhost
    export DATABASE_PORT=5432
    export DATABASE_USER=authorize_it
    export SOLR_HOST=localhost
    export SOLR_PORT=8983
    export REDIS_HOST=localhost
    export REDIS_PORT=6379
    export MONGODB_HOME=<path to mongoDB install dir>

### Process Architecture

[[images/enterprise_rails_localhost.png]]



