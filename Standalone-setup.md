# Standalone Setup

## 1. Configure application
 1. Create a folder named `~/.config/acrarium` (e.g. `/home/f43nd1r/.config/acrarium`, see down below for different paths)
 3. Create a file named `application.properties` in that directory (e.g. `/home/f43nd1r/.config/acrarium/application.properties`)  
See [here](Optional-features#advanced-configuration) for configuration options.
 
## 2. Setup database
See [database setup](Configure-existing-database).

## 3. Run application
Download the latest [release `jar`](https://github.com/F43nd1r/Acrarium/releases), then run it directly using java 11+
```bash
java -jar acrarium-1.0.0.jar
```
You can also specify a different "home" path via `-Duser.home=`, which has to come before `-jar`.