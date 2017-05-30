## Install from Docker Hub image
1. Pull StackV image

`docker pull mail2xiyang/keycloak`

2. Run StackV container

`docker run -p8543:8543 -d -t mail2xiyang/keycloak `

Note: Use provided SSL keystore via `-e KEYSTORE=/config/keycalok.jks -v /host/path:/config` option. (_In case selinux causes permission issue, run `chcon -Rt svirt_sandbox_file_t /host/path`_)
)
Note: To add a keycloak admin user, run either from host or inside the container
```
docker exec 9472dbebe2d3 add-user.sh -u admin -p password
docker exec 9472dbebe2d3 restart-keycloak.sh
```

You may also add admin user when starting the container by passing env variables to `docker run`

`-e ADMIN_USER=admin -e ADMIN_PASSWORD=password`.

### _Instead of Docker Hub, build your StackV image from source_
1. Get StackV source (use M8 branch for now)

`cd $STACKV_HOME/StackV-ear/src/main/docker/Keycloak`

2. Build StackV image to local repository

`docker build -f Dockerfile -t keycloak .`
