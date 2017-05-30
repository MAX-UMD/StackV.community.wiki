1. Keycloak container with initial admin user
```
docker pull mail2xiyang/keycloak
docker run -p 8543:8543 -e ADMIN_USER=admin -e ADMIN_PASSWORD=password --name keycloak -d -t mail2xiyang/keycloak
```

2. Wildfly container with StackV 
```
docker pull mail2xiyang/stackv
docker run -p 127.0.0.1::8080 -p 8443:8443 -e KEYCLOAK=$(hostname -f) --name stackv -d -t mail2xiyang/stackv
```
_Suppose both containers have been deployed on same host. On Mac OS X, use `localhost` instead of `$(hostname -f)`._

3. Test the deployment in Chrome or Firefox browser
```
https://myserver:8443/StackV-web
```
_Login to Keycloak. Under StackV realm, go Clients -> StackV -> Valid Redirect URIs add the following URI pattern -> Save. Note to replace *myserver* with the actual hostname._
```
https://myserver:8443/StackV-web/*
```


_First time user needs to register with the Keycloak server and wait for admin to assign appropriate ACL roles._