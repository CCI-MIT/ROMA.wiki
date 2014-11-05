If changes are made to the ROMA Client or Core, they have to be deployed separately to be available to all users using maven. We use the [GitHub Maven Plugin](https://github.com/github/maven-plugins) to automate this deployment. This page describes the necessary steps to perform this deployment to the "mvn-repo" branch.

1.) Configure your GitHub Profile

According to a [bugreport](https://github.com/github/maven-plugins/issues/69), your profile has to include a public email address and a public name in order to use the plugin. Please add these credentials here: [Edit Profile](https://github.com/settings/profile)

2.) Configure your local maven installation

Add a `github` server to your local `~/.m2/settings.xml` config file. If you do not want to disclose your Github password you can also work with an OAUTH2 token.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">
    <servers>
<server>
      <id>github</id>
      <username>YOUR-GITHUB-USER</username>
      <password>YOUR-GITHUB-PW</password>
    </server>
    </servers>
</settings>

```

3.) Perform deployment

Client (and core respectively) can be deployed using

```sh
cd ROMA/client
mvn clean compile deploy -Dmaven.test.skip=true
```