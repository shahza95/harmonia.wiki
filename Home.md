# Harmonia
Table of Contents:
1. Developer Software Requisites
2. How to Build Application
3. How to Run Application
4. How to Run Tests
***

## 1. Developer Software Requisites
### Apache Maven
https://maven.apache.org/install.html

## 2. How to Build Application
Clean target folder, download dependencies, run build processes (so far is just unit & integration tests)
1. Open terminal
2. Go to root directory: /harmonia
3. Enter command: `$ mvn clean install`

This is also possible from Eclipse's interface (right click parent project folder (harmonia) -> Run As -> Maven install)

## 3. How to Run Application (Locally)
Spring boot deploys applications onto embedded Tomcat server. 

Backend: http://localhost:8080

Frontend: http://localhost:8090

### From Terminal
Ways to run apart through maven plugin: https://docs.spring.io/spring-boot/docs/current/reference/html/using-boot-running-your-application.html
#### Back End
1. Open terminal
2. Go to directory: /harmonia/harmonia-app-server
3. Run command: `$ mvn spring-boot:run`

#### Front End
1. Open terminal
2. Go to directory: /harmonia/harmonia-web-server
3. Run command: `$ mvn spring-boot:run`

Main user entry to application: **http://localhost:8090/home**

### From Eclipse
#### Back End
1. Locate file harmonia-app-server/src/main/java/syed/shahza/harmonia/backend/HarmoniaApp.java
2. Right click the file -> Run As -> Java Application

#### Front End
1. Locate file harmonia-web-server/src/main/java/syed/shahza/harmonia/frontend/HarmoniaWebApp.java
2. Right click the file -> Run As -> Java Application

## 4. How to Run Tests
### Unit & Integration
These all run at once as part of the maven build process:
1. Open terminal
2. Go to root directory: /harmonia
3. Enter command: `$ mvn clean install`

#### Running Individual from Eclipse
1. Locate **/*Test.java file (i.e. any test class)
2. Right click the file -> Run As -> JUnit Test
### End to End
#### From Terminal
#### From Eclipse