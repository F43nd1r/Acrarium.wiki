Note: This guide assumes that you already have set up:

 a)
 - a java webserver (examples assume Tomcat 8.5) and
 - a SQL server (examples assume MySQL 5.7)

or b)
 - docker-compose and
 - a SQL server (examples assume MySQL 5.7)

or c)
 - docker-compose

Steps will be labeled a,b or c in the following text if they only apply to one part.

# 1bc Prepare docker-compose.yml
Create a `docker-compose.yml` file looking like this:
```yml
version: "3.7"
 
services:
```

# 2ab Setup database
 1. Create a new database in your SQL server (Name it e.g. `acrarium`)
 2. Create a new user in your SQL server (Name e.g. `acrarium`. Password will be written as `database_password` below)
 3. Restrict the users access to the newly created database (Optional but recommended)

# 2c Setup database

Add a new service and volume to your compose file:
```yml
services:
    database:
        image: mysql
        container_name: database    
        environment:
            MYSQL_ROOT_PASSWORD: some_secure_password
            MYSQL_DATABASE: acrarium
            MYSQL_USER: acrarium
            MYSQL_PASSWORD: database_password
        expose:
          - "3306"
        volumes:
          - acrarium_data:/var/lib/mysql

volumes:
    acrarium_data:
```

# 3a Setup configuration
 1. Find the home directory of the user running the webserver (e.g. `getent passwd tomcat8` returns `usr/share/tomcat8` as home directory of my `tomcat8` user)
 2. Create a folder named `.acra` in this directory (e.g. `/usr/share/tomcat8/.config/acrarium`)
 3. Create a file named `application.properties` in that directory (e.g. `/usr/share/tomcat8/.config/acrarium/application.properties`)
 4. Add the following lines in that file and adjust them to your setup:
```properties
# spring.datasource.url=jdbc:mysql://<sql host>:<sql port>/<database name>?useSSL=false, e.g.
spring.datasource.url=jdbc:mysql://localhost:3306/acra?useSSL=false
# spring.datasource.username=<sql user name>, e.g.
spring.datasource.username=acra
# spring.datasource.password=<sql user password>, e.g.
spring.datasource.password=password1234
# spring.jpa.database-platform=<sql dialect>, available dialects https://docs.jboss.org/hibernate/orm/5.2/javadocs/org/hibernate/dialect/package-summary.html, e.g.
spring.jpa.database-platform=org.hibernate.dialect.MySQL57Dialect
```

# 3b Setup and configure application

Add a new service to your compose file:
```yml
services:
    application:
        image: f43nd1r/acrarium:latest
        container_name: application
        network_mode: host
        ports:
          - 8080:8080
        environment:
            SPRING_DATASOURCE_URL: jdbc:mysql://localhost:3306/acrarium?useSSL=false&allowPublicKeyRetrieval=true&useLegacyDatetimeCode=false&serverTimezone=UTC
            SPRING_DATASOURCE_USERNAME: acrarium
            SPRING_DATASOURCE_PASSWORD: database_password
            SPRING_JPA_DATABASE-PLATFORM: org.hibernate.dialect.MySQL57Dialect
```

# 3c Setup and configure application

Add a new service to your compose file:
```yml
services:
    application:
        image: f43nd1r/acrarium:latest
        container_name: application
        ports:
          - 8080:8080
        depends_on:
          - database    
        environment:
            SPRING_DATASOURCE_URL: jdbc:mysql://database:3306/acrarium?useSSL=false&allowPublicKeyRetrieval=true&useLegacyDatetimeCode=false&serverTimezone=UTC
            SPRING_DATASOURCE_USERNAME: acrarium
            SPRING_DATASOURCE_PASSWORD: database_password
            SPRING_JPA_DATABASE-PLATFORM: org.hibernate.dialect.MySQL57Dialect
```


# 4a Setup Web application
 1. Download the latest release
 2. Deploy it to your java web server

# 5abc Create an application
 1. Open the deployed application in any web browser
 2. Create an admin account according to screen instructions
 3. Log in with that account
 4. Click on "New App" and follow the instructions
 5. In the end you'll be presented with an ACRA configuration which you should paste into your android project