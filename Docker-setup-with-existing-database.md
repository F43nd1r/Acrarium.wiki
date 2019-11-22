## Create a new mysql database and user
```mysql
CREATE DATABASE acrarium;
CREATE USER acrarium IDENTIFIED BY '[[secure_password]]';
GRANT ALL PRIVILEGES ON acrarium.* TO acrarium@localhost;
```
## Create compose file
Create a `docker-compose.yml` file:
```yml
version: "3.7"

services:
    acrarium:
        image: f43nd1r/acrarium:latest
        container_name: acrarium
        network_mode: host
        ports:
          - 8080:8080
        environment:
            SPRING_DATASOURCE_URL: jdbc:mysql://localhost:3306/acrarium?useSSL=false&allowPublicKeyRetrieval=true&useLegacyDatetimeCode=false&serverTimezone=UTC
            SPRING_DATASOURCE_USERNAME: acrarium
            SPRING_DATASOURCE_PASSWORD: [[secure_password]]
            SPRING_JPA_DATABASE-PLATFORM: org.hibernate.dialect.MySQL57Dialect
```
(More dialects for other mysql variants [here](https://docs.jboss.org/hibernate/orm/5.2/javadocs/org/hibernate/dialect/package-summary.html))

## Start application
Ensure docker and docker-compose are working, then run
```bash
docker-compose up
```

## Setup application
Go to `localhost:8080` and follow instructions to create your first account. After logging in you will be able to create your first app.