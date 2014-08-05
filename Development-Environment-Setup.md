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

