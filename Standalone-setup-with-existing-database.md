## Create a new mysql database and user
```mysql
CREATE DATABASE acrarium CHARACTER SET utf8;
CREATE USER acrarium IDENTIFIED BY '[[secure_password]]';
GRANT ALL PRIVILEGES ON acrarium.* TO acrarium@localhost;
```

# Configure application
 1. Create a folder named `~/.config/acrarium` (e.g. `/home/f43nd1r/.config/acrarium`)
 3. Create a file named `application.properties` in that directory (e.g. `/home/f43nd1r/.config/acrarium/application.properties`):
```properties
# spring.datasource.url=jdbc:mysql://<sql host>:<sql port>/<database name>?useSSL=false, e.g.
spring.datasource.url=jdbc:mysql://localhost:3306/acrarium?useSSL=false&serverTimezone=UTC
# spring.datasource.username=<sql user name>, e.g.
spring.datasource.username=acrarium
# spring.datasource.password=<sql user password>, e.g.
spring.datasource.password=[[secure_password]]
# spring.jpa.database-platform=<sql dialect>, available dialects https://docs.jboss.org/hibernate/orm/5.2/javadocs/org/hibernate/dialect/package-summary.html, e.g.
spring.jpa.database-platform=org.hibernate.dialect.MySQL57Dialect
```

# Run application
Download the latest [release `war`](https://github.com/F43nd1r/Acrarium/releases), then run it directly using java
```bash
java -jar acrarium-1.0.0.war
```


## Setup application
Go to `localhost:8080` and follow instructions to create your first account. After logging in you will be able to create your first app.