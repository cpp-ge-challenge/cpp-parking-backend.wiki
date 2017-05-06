# Predix Deployment
## manifest.yml
     applications:
      - name: cpp-parking-backend
        buildpack: https://github.com/heroku/heroku-buildpack-scala.git 
        memory: 1GB

## application.conf
    redis {
      host = "localhost"
      port = "port"
      password = "password"
      database = "0"

      hashmapkey = "cpp_"
    }