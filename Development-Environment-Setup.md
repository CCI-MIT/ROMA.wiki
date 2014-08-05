# Required Software
1. JDK 7 (http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html)
2. MySQL Server (http://dev.mysql.com/downloads/mysql/)
3. Maven (http://maven.apache.org/download.cgi, On Mac OS X installable through homebrew: `brew install mvn`)

# Setup for Development
## Prepare Database
1. Using mysql create a database called `simulation` with default char set `utf8` and default collation `utf8_general_ci`
2. Create a new user with a password and access rights from your machine. For this guide we will use `msandbox@localhost` with password `msandbox`).
3. Grant all rights on simulation to the user you created in the previous step.
4. Import the SQL dump simulation.sql using the command line tool: `mysql -u msandbox -p simulation < ./simulation.sql`. (GUI MySQL Tools have proven to fail in this step so please stick to the command line tools)

## Setup the webserver
ROMA uses the tomcat7 servlet engine. Since the CoLab platform is using the same servlet engine and is mainly developed side-by-side with ROMA we will use the tomcat7 instance that comes with Liferay for this guide. Please note, if you want to use an independent tomcat7 instance steps will slightly differ from what is presented here.

1.) The Liferay tomcat instance comes without the manager webapp that we will use for deployment. Therefore shut down your instance download a fresh tomcat from http://tomcat.apache.org/download-70.cgi and copy the `webapps/manager` folder to your already existing one. You can deleted the rest of the downloaded files as they will not be needed anymore.

2.) Configure the default admin user for your tomcat manager application in order to be able to deploy later on without additional configuration. Therefore modify `config/tomcat-users.xml` and add:

```xml
<tomcat-users>
   <role rolename="manager-gui"/>
   <role rolename="manager-script"/>
   <role rolename="manager-jmx"/>
   <role rolename="manager-status"/>
   <role rolename="admin-gui"/>
   <role rolename="admin-script"/>
   <role rolename="manager"/>
   <role rolename="tomcat"/>
   <user username="admin" password="" roles="tomcat,manager,manager-gui,manager-script,manager-jmx,manager-status,admin-gui,admin-script"/>
</tomcat-users>
```
3.) Restart your tomcat server.