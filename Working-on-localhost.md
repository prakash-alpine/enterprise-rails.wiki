
Following are the instructions for getting the enterprise rails blueprint running in your local environment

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
[[images/entrprise_rails_localhost.png]]

*** STEPS
1. Checkout code from https://github.com/prakash-alpine/enterprise-rails.git
2. Add environment variables to your .bash_profile file
3. Open a new terminal window and make sure the environment variables are set correctly
4. 

