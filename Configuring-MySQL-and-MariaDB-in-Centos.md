### Configuration for MySQL with connector 5.1.39  
_Make sure you have [installed Wildfly 10.0.0.Final] (Installing Wildfly 10.0.0 on Centos 7.1)_

1. Download the MySQL Connector/J JDBC driver by running the wget command with the link to the download page into the /opt directory, like below   
    ```
    wget http://dev.mysql.com/get/Downloads/Connector-J/mysql-connector-java-5.1.39.tar.gz
    ```

    1. If the system does not have wget, install it with `yum install wget`
2. Create an archive of file with `tar -xvzf mysql-connector-java-5.1.39.tar.gz`
3. Make sure you are in the root directory and create a directory within `/opt/wildfly/modules/system/layers/base/com/mysql/main` with the `-p` to allow it to create the subdirectories recursively and copy the mysql-connector-java-5.1.39-bin.jar file into the directory
4. Create a text file module.xml under the same directory with the content below: 
    ```
    <module xmlns="urn:jboss:module:1.3" name="com.mysql">
      <resources>
        <resource-root path="mysql-connector-java-5.1.39.jar"/>
      </resources>
      <dependencies>
        <module name="javax.api"/>
      </dependencies>
    </module>
   ```

6. Copy over the `mysql-connector-java-5.1.39.jar` into /opt/wildfly/modules/system/layers/base/com/mysql/main
5. Start Wildfly by running `/opt/wildfly/bin/standalone.sh` or `systemctl start wildfly.service`. You can check the status of Wildfly by running `systemctl status wildfly.service`. 
6. Go into the /opt/wildfly/standalone/configuraiton directory and edit the standalone-full.xml file to replace `<subsystem xmlns="urn:jboss:domain:datasources:4.0">` with the following under `<profile>`. Make sure to replace the username and password with the ones you created as a management user for Wildfly
    ```
    <subsystem xmlns="urn:jboss:domain:datasources:4.0">  
            <datasources>  
                <datasource jta="true" jndi-name="java:jboss/datasources/MysqlDS" pool-name="MysqlDS" enabled="true" use-java-context="true" use-ccm="true">  
                    <connection-url>jdbc:mysql://localhost:3306/rainsdb</connection-url>  
                    <driver>mysql</driver>  
                    <transaction-isolation>TRANSACTION_READ_COMMITTED</transaction-isolation>  
                    <pool>  
                        <prefill>true</prefill>  
                        <use-strict-min>false</use-strict-min>  
                        <flush-strategy>FailingConnectionOnly</flush-strategy>  
                    </pool>  
                    <security>  
                        <user-name>**REPLACE**</user-name>  
                        <password>**REPLACE**</password>  
                    </security>  
                </datasource>  
                <drivers>  
                    <driver name="mysql" module="com.mysql">  
                        <xa-datasource-class>com.mysql.jdbc.jdbc2.optional.MysqlXADataSource</xa-datasource-class>  
                    </driver>  
                </drivers>  
            </datasources>  
    </subsystem>  

    ```
3. Under the `<interfaces>` and the interface named `"unsecure"`, set the inet-address value to `"0.0.0.0"` to allow it to deploy globally. Then in the `<socket-binding-group>` for the socket-binding name `management-http` and `management-https` change the interface to `"unsecure"`, and make sure all `management` is changed to `unsecure`. 

Now you can move onto installing MariaDB

***

### This is for configuring MariaDB 10.1 in Centos 7.1  
1. To install MariaDB, create a file named `MariaDB.repo` under `/etc/yum.respos.d/` with the following script  

    ```
    # MariaDB 10.1 CentOS repository List - created 2016-05-20 12:50 UTC
    # http://mariadb.org/mariadb/repositories/
    [mariadb]
    name = MariaDB
    baseurl = http://yum.mariadb.org/10.1/centos7-amd64
    gpgkey=https://yum.mariadb.org/RPM-GPG-KEY-MariaDB
    gpgcheck=1
    ```  

2. After the file is put in, install Maria DB with:
    ```
    sudo yum install MariaDB-server MariaDB-client
    ```
3. Start MariaDB with `systemctl start mariadb`

Next is to [deploy VersaStack] (VersaStack Deployment)
