# Harmonia
Table of Contents:
1. Developer Software Requisites
2. How to Build Application
3. How to Run Application
4. How to Run Tests
5. H2 Database Console
***
## Preface
Full documentation on the endpoints and functionality is provided in the final report.

The single available lecturer log in credentials are: username: '**user**', password '**pass**'.

To access the main functionality, make sure to create an 'active' lecture, i.e. set the date for today & make sure the current time falls in between the specified start & end times.

Use 'deploy' branch for creating war files to host on cloud services, e.g. Amazon Elastic Beanstalk (https://aws.amazon.com/elasticbeanstalk/)

## 1. Developer Software Requisites
* Apache Maven
https://maven.apache.org/install.html
* Google Chrome browser (for E2E tests)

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

### 3.1. From Terminal
Ways to run apart through maven plugin: https://docs.spring.io/spring-boot/docs/current/reference/html/using-boot-running-your-application.html
#### 3.1.1. Back End
1. Open terminal
2. Go to directory: /harmonia/harmonia-app-server
3. Run command: `$ mvn spring-boot:run`

#### 3.1.2. Front End
1. Open terminal
2. Go to directory: /harmonia/harmonia-web-server
3. Run command: `$ mvn spring-boot:run`

Main user entry to application: **http://localhost:8090/home**

### 3.2. From Eclipse
#### 3.2.1. Back End
1. Locate file harmonia-app-server/src/main/java/syed/shahza/harmonia/backend/HarmoniaApp.java
2. Right click the file -> Run As -> Java Application

#### 3.2.2. Front End
1. Locate file harmonia-web-server/src/main/java/syed/shahza/harmonia/frontend/HarmoniaWebApp.java
2. Right click the file -> Run As -> Java Application

## 4. How to Run Tests
### 4.1. Unit & Integration
These all run at once as part of the maven build process:
1. Open terminal
2. Go to root directory: /harmonia
3. Enter command: `$ mvn clean install`

#### 4.1.1. Running Individual from Eclipse
1. Locate **/*Test.java file (i.e. any test class)
2. Right click the file -> Run As -> JUnit Test
### 4.2. End to End
This project is set up to automate the tests through a Chrome browser

#### 4.2.1. From Eclipse
***
##### 1st Time Set Up
1. Locate file harmonia-end-to-end-test/src/test/java/syed/shahza/harmonia/endtoend/test/RunEndToEndTests.java
2. Right click file -> Run As -> Run configurations... -> Go to tab 'Arguments' -> copy and paste the below 2 lines of text into the 'VM arguments' box (ensure there's no trailing whitespaces)

`-Dspring.profiles.active=chrome-local`

`-Dwebdriver.chrome.driver=chromedriver.exe`

3. Click 'Apply' -> Close -> (follow instructions below)

***
1. Run Back End
2. Run Front End
3. Right click RunEndToEndTests.java -> Run As -> JUnit Test

A chrome browser will automatically open and be controlled automatically, please wait a while till it finishes running all the tests.

## 5. H2 Database Console
The backend application is connected to an embedded, in-memory (transient) H2 database. Everytime the backend is restarted, the data in the database is lost.

##### To Run
1. Run Back End (an H2 console is launched along with the backend)
2. Visit: http://localhost:8080/h2
3. Ensure database name is 'harmonia' & username is 'sa'
4. Click 'Connect'
You can now do manual queries here