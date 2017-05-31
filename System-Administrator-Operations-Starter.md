### Add New User and Assign ACL Roles

1. If you are using Keycloak server from the Docker container distribution, your Admin user for the StackV is `admin` with `password=admin`. (Make sure to change the password once logged in.) To create a new StackV user, log in to Keycloak admin console using a system Admin account (not a realm user account). Go to StackV realm and then the Users section in the Keycloak, and click Add User at the top right.

2. A new user can also self-register to StackV realm through the redirected Keycloak sign-in page. After registered, wait for Admin user to assign ACL roles in order to use StackV services.

3. On StackV web portal, roles are managed in the ACL Management page, accessed through the portal navbar, and by sliding to the Roles panel. Unless the user is an account being created for specific applications (scripts, API), you will want to start by assigning the user to the "user" group, which will give him basic portal access, and allow him to view owned instances and navigate the site with restricted scope. An admin or anyone with the ACL role can do this, and also assign any other roles that may be necessary to the new user.

### Plug in Driver Instances for Integrating Subsystems

1. The StackV system is initiated with none driver instance plugged. Clicking into Visualization page will show "Visualization Unavailable". Clicking on Admin Panel (if you are Admin user) may see related error events in Logging.

2. Users with appropriate roles (Admin user has) can go to Driver Management page and then click on "Add Drivers".

3. Pick any driver type to click install. If you have raw XML of driver plugin data, pick "Raw Driver", copy paste to text box and submit. You should then see an instance showing up in "Installed Drivers" list.

4. Go to Admin Panel->Logging to watch the below event shows up. This means model has been pulled from all plugged driver instances. You may also verify by clicking into the Visualization page and see the model graphics showing up.
```
Event: SystemModelCoordinator.autoUpdate.message
Message:	{"message":"Done! - bootStrapped changed to true"}
```
