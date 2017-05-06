# Predix Deployment
## manifest.yml
applications:
  - name: cpp-parking-backend
    buildpack: https://github.com/heroku/heroku-buildpack-scala.git 
    memory: 1GB

## application.conf
redis {
  # Values needed for instantiating a redis client, documented at:
  # https://github.com/playframework/play-plugins/tree/master/redis#configurable
  host = "localhost"
  port = "port"
  password = "password"
  database = "0"

  hashmapkey = "cpp_"
}