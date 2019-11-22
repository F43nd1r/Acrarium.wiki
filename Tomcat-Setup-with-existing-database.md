## Create a new mysql database and user
```mysql
CREATE DATABASE acrarium;
CREATE USER acrarium IDENTIFIED BY '[[secure_password]]';
GRANT ALL PRIVILEGES ON acrarium.* TO acrarium@localhost;
```

# Configure application
 1. Find the home directory of the user running the webserver (e.g. `getent passwd tomcat8` returns `usr/share/tomcat8` as home directory of my `tomcat8` user)
 2. Create a folder named `.config/acrarium` in this directory (e.g. `/usr/share/tomcat8/.config/acrarium`)
 3. Create a file named `application.properties` in that directory (e.g. `/usr/share/tomcat8/.config/acrarium/application.properties`):
```properties
# spring.datasource.url=jdbc:mysql://<sql host>:<sql port>/<database name>?useSSL=false, e.g.
spring.datasource.url=jdbc:mysql://localhost:3306/acra?useSSL=false
# spring.datasource.username=<sql user name>, e.g.
spring.datasource.username=acrarium
# spring.datasource.password=<sql user password>, e.g.
spring.datasource.password=[[secure_password]]
# spring.jpa.database-platform=<sql dialect>, available dialects https://docs.jboss.org/hibernate/orm/5.2/javadocs/org/hibernate/dialect/package-summary.html, e.g.
spring.jpa.database-platform=org.hibernate.dialect.MySQL57Dialect
```

# Run application
Download the latest [release `war`](https://github.com/F43nd1r/Acrarium/releases), then deploy it to tomcat and start it.


## Setup application
Go to `localhost:8080` and follow instructions to create your first account. After logging in you will be able to create your first app.