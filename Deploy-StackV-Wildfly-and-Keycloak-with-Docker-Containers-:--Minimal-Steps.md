1. Keycloak container with initial admin user
```
docker pull mail2xiyang/keycloak
docker run -p 8543:8543 -e ADMIN_USER=admin -e ADMIN_PASSWORD=password --name keycloak -d -t docker.io/mail2xiyang/keycloak
```

2. Wildfly container with StackV 
```
docker pull mail2xiyang/stackv
docker run -p 8443:8443 -p 9993:9993 -e KEYCLOAK=$(hostname -f) --name stackv -d -t docker.io/mail2xiyang/stackv
```
_Suppose both containers have been deployed on same host. On Mac OS X, use `localhost` instead of `$(hostname -f)`._

3. KeyCloak configuration
- Login to `https://myserver:8543/auth/admin` using admin:password 
   - Go to StackV Realm -> Users -> click on "View All Users" and then 'admin' -> Credentials 
   - Change the admin password under Credentials so you can use user 'admin' to access StackV portal with full privileges
   - You may also add a new user and configure its "Role Mappings" to have sufficient access privileges
- If your StackV container is on a remote server 
   - On KeyCloak StackV realm, go to Clients and click on StackV
   - Add `https://myserver:8443/StackV-web/*` to the "Valid Redirect URIs" list -> Save

4. Test the deployment in Chrome or Firefox browser
```
https://myserver:8443/StackV-web
```
_Login to Keycloak. Under StackV realm, go Clients -> StackV -> Valid Redirect URIs add the following URI pattern -> Save. Note to replace *myserver* with the actual hostname._
```
https://myserver:8443/StackV-web/*
```
