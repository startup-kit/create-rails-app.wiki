
## Metadata
TODO 

## External dependency
TODO

## Internal dependency
TODO

## Technology stack
TODO

## Codebase Overview
### Directory structure

```
.
├── app
│   ├── assets
│   ├── javascript
│   ├── controllers
│   ├── jobs
│   ├── mailers
│   ├── models
│   ├── helpers
│   ├── views
│   ├── decorators ... The object-oriented layer of presentation logic
│   ├── services   ... Refactor fat ActiveRecord models and 
│   └── validators ... Custom validations class
└── lib
    └──<Code name> ... Unrelated code from application logic. E.g) API client or utility class
```

## Contributing guide
### Code of Conduct
### Semantic Versioning
### Bugs
**Find Known Issues**<br/>
**Reporting New Issues**

## License



<br/><br/><br/><br/><br/><br/><br/><br/><br/>
-----

> Current README. Because original README is updated fluently

# create-rails-app [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-green.svg)](https://github.com/startup-kit/create-rails-app/pulls)

## Setup
**Required software**

- Docker: https://docs.docker.com/install/


## Build

```
git clone git@github.com:startup-kit/create-rails-app.git
```

## Deploy

### Before release

- https://github.com/ankane/secure_rails

## Miscellaneous

### Replacing the Rails Asset Pipeline with Webpack

TODO

### Test with Circle CI

Setup:

```
$ cat config/database.yml
default: &default
  adapter: postgresql
  encoding: utf8
  host: db
  username: postgres
  password:
  # For details on connection pooling, see Rails configuration guide
  # http://guides.rubyonrails.org/configuring.html#database-pooling
  pool: <%= ENV.fetch("RAILS_MAX_THREADS") { 5 } %>

test:
  <<: *default
  host: <%= ENV["PGHOST"] || "db" %>
  database: <YOUR APP>_test
```

```yml
version: 2
jobs:
  build:
    working_directory: ~/app
    docker:
      - image: circleci/ruby:2.6.1-node
        environment:
          PGHOST: localhost
          PGUSER: postgres
          RAILS_ENV: test
          RAILS_MASTER_KEY: $RAILS_MASTER_KEY
      - image: postgres:9.5
        environment:
          POSTGRES_USER: postgres
          POSTGRES_DB: app_test
          POSTGRES_PASSWORD: ""

    steps:
      - checkout

      - restore_cache:
          keys:
            - gem-cache-v1-{{ arch }}-{{ .Branch }}-{{ checksum "Gemfile.lock" }}
            - gem-cache-v1-{{ arch }}-{{ .Branch }}
            - gem-cache-v1

      # Bundle install dependencies
      - run: bundle install --path vendor/bundle -j "$(getconf _NPROCESSORS_ONLN)"

      - save_cache:
          key: gem-cache-v1-{{ arch }}-{{ .Branch }}-{{ checksum "Gemfile.lock" }}
          paths:
            - vendor/bundle

      # Run the code analyser
      - run: bundle exec rubocop

      # Wait for DB
      - run: dockerize -wait tcp://localhost:5432 -timeout 1m

      # Setup the database
      - run: bundle exec rails db:setup

      # Run the tests
      - run: bundle exec rspec
```

- [Caching Dependencies](https://circleci.com/docs/2.0/caching/) 


## License

Create Rails App © Sam Yamashita. Released under the [MIT](LICENSE)<br/>
Authored and maintained by Sam Yamashita with help from [contributors](https://github.com/sotayamashita/create-rails-app/contributors).



<br><br><br><br>
----
<br><br><br><br>

## 

```bash
git clone git@github.com:startup-kit/create-rails-app.git
```


## Deploy

### on Heroku

```

```

1. Create a new pipeline
1. 

### on Elastic Beanstalk




```
docker-compose run web rails new . --force --skip-bundle --skip-yarn --skip-coffee --no-deps --database=postgresql
docker-compose build
```

## Deployment

### on Elastic Beanstalk (web tier)

**Database connection**

https://docs.aws.amazon.com/ja_jp/elasticbeanstalk/latest/dg/AWSHowTo.RDS.html


---


# create-rails-app

## Execute commands in services

The general structure of the `exec` command is:

```bash
$ docker-compose exec <service> <command>
```

`<service>` is the name of the container service as described in the `docker-compose.yml` file and `<command>` is the command you want to launch inside the service.

## Run with other services

### Sidekiq

```diff
version: '3'
services:
  ...
+  redis:
+    image: redis:5.0-alpine
+    restart: always
+    volumes:
+      - ./tmp/srv/app/redis:/var/lib/redis

+  worker:
+    build: .
+    restart: always
+    command: bundle exec sidekiq -C config/sidekiq.yml -e development
+    volumnes:
+      - .:/app
+    depends_on:
+      - db
+      - redis
+    environment:
+      - REDIS_URL=redis://redis:6379
```

## References

- [Best practices for writing Dockerfiles](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)
- [Docker development best practices](https://docs.docker.com/develop/dev-best-practices/)
- [ShellCheck](https://www.shellcheck.net/)
- https://github.com/ledermann/docker-rails