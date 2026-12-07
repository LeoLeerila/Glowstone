# GLOWSTONE 

## Overview & Objectives

Users need somewhere to put their ideas and keep track of their ongoing projects without the
hassle of using multiple different applications and tools for that. one application could solve the
issue by being a flexible tool for notetaking, as well as keeping a track of tasks while also being
visually appealing and customizable.

The main features of this program are note taking and assistance in organizing.

## Technologies

- Frontend: JavaFX 20.0.1
- Backend: Java JDK 17 or newer
- Database: MariaDB
- Other tools:
  - Maven 3.9.16
  - Docker
  - Jenkins

## Vision

### Vision statement
Our vision is to create a reliable program that assists users of all kinds with organizing and
keeping track of their workflow. The idea is to make the experience customizable so users can
tailor it to their liking and to keep it easy to use so anyone can benefit from it.

### Main goals of the system
- Delivering a fully functional note taking application​

- Giving users control over their workspace​

- Maintaining ease of use

### Key features
- Ways to separate and categorise notes​

- Tags for organization and filtering​

- Ability to add images​

- Language and theme options​

### Definition of success
The project will be considered complete once the criteria above are fulfilled

## Project plan & Sprint structure

### Development methodology
The project uses the agile development method with daily scrum meetings to discuss project requirements, recent and upcoming changes, scheduling and progress checks.

### Sprint lenght
Sprints were generally 2 weeks long with the exceptions of sprint 4 and 8 which were only 1 week long.

We used MVC architecture for the project structure.

#### Sprint 1-4
The main goal for sprints 1-4 was to make a working application.
Frontend and backend were split to different branches in which the features were implemented.
After frontend and backend branches had their features implemented they were merged to a testing branch to connect the backend and frontend features.
After frontend and backend were connected this branch was tested before merging to main.
Frontend Localization with support for English, Finnish and Russian.

#### Sprint 5-8
The main goal for sprints 5-8 was to add localization and documentation while refining the implemented project features further.
Extend the frontend supported languages with Japanese.
MariaDB uses utf8 encoding by default so any text in the supported languages entered by the user will be saved correctly.
Code quality was ensured with SonarQube
Functional and non-functional testing was performed.

## Sprint 1 Project Planning & Vision

### Describe foundational planning artifacts
Project plan and vision document created.

### Project plan summary
Project plan was created which defined project objectives, deliverables, timeline, resoure allocation, risk management, testing and quality assurance.

### Backlog creation
Trello board and user stories were created to keep tack of the project backlog.

### Risk and scope definition
Risk and scope definitions are detailed in the project plan document which can be found through the link below.

### Link to detailed planning documents
[Initial planning documents](./Documents/initial%20planning%20documents/)

### Link to sprint documentation
[Sprint documentation](./Documents/Sprint%20documents/SPRINT%201/)

## Sprint 2 Requirements & Database

### Functional requirements summary
Glowstone is able to take notes and save them to the database.

### Database implementation overview
The database used in Glowstone is MariaDB running in a docker container.
The database stores all dynamic text and images created by the user in Glowstone.
Glowstone automatically creates a new database in MariaDB if the database does not exist, if the database exists Glowstone will read all notes, categories and tabs from the database and display them to the user on startup.

### Unit testing strategy and tools
Unit testing is performed using Junit and implemented as the program develops to ensure it's functionality.


Use Case Diagram
![Glowstone_DB_V2.png](./Documents/diagrams/GlowstoneUseCaseDiagram.pdf)
ER Diagram
![Glowstone_DB_V2.png](./Documents/diagrams/Glowstone_DB_V2.png)

### Link to sprint documentation
[Sprint documentation](./Documents/Sprint%20documents/SPRINT%202/)

## Sprint 3 UI Implementation & CI

### UI framework and design approach
UI frame prioritizes giving as much space for notes as possible. header contains actions you can do in the program
while the left sidebar contains navigation between user created workspaces.

### Screens implemented
Main view of the working area, and a settings popup.

### Code coverage goals and tools
Code coverage is done using Jacoco in combination with Junit and our goal is to maintain around 70-80% coverage.

### Jenkins pipeline description
1. Building the project.
2. Run all tests.
3. Generate Jacoco report.
4. Run SonarQube analysis.
5. Build docker image.
6. Push docker image to docker hub.

### Link to sprint documentation
[Sprint documentation](./Documents/Sprint%20documents/SPRINT%203/)

## Sprint 4 Docker Containerization

Glowstone can run as a standalone javaFX application but is designed to run in a docker container.
Docker is used in the project for compatibility on different devices and ease of use.
MariaDB is required by Glowstone to operate correctly, a ![docker-compose](./docker-compose.yml) file is included in this repository and readme file to setup the MariaDB docker container.
A ![dockerfile](./glowstone/Dockerfile) is included in this repository to build a Docker image of Glowstone.
A seperate ![docker-compose](./DB/mariadb/docker/docker-compose.yml) file is used for development and testing, this file includes adminer for manual database creation and modification.

### Link to sprint documentation
[Sprint documentation](./Documents/Sprint%20documents/SPRINT%204/)

## Sprint 5 UI Localization & Kubernetes
Localization is implemented in the projects control classes, and database tracks the languages notes are created in.

### Describe scalability and internationalization
Scalability is easy as there only needs to be a new resource bundle made with the needed translations, 
and a button to trigger the switch.

### Supported UI languages
- Finnish
- English
- Russian
- Japanese 

### Localization approach
Static text in the UI use Locale and ResourceBundle packages to update the text real time, and while user creates notes
they are saved into the database with the language option they have chosen.

### Link to sprint documentation
[Sprint documentation](./Documents/Sprint%20documents/SPRINT%205/)

## Sprint 6 Database Localization

MariaDB uses utf-8 by default and supports all frontend supported localizations.
Glowstone stores only user generated text and images in the database.

### Link to sprint documentation
[Sprint documentation](./Documents/Sprint%20documents/SPRINT%206/)


## Sprint 7 Quality Assurance

### Explain how quality was ensured
Code quality was ensured with static code analysis using SonarQube.

### SonarQube usage and metrics
SonarQube Summary report
![Glowstone_SonarQube_Summary.png](./Documents/images/Glowstone_SonarQube_Summary.png)

### Code quality goals
Code quality goals were to have security, reliability and maintainability problems at or above B grade in SonarQube.

### Functional and non-functional Testing
User acceptance testing and heuristic evaluation were performed on the program by each member of the group individually and the findings were combined into master documents that can be found in [the reports folder](./Documents/Reports/).

### Link to sprint documentation
[Sprint documentation](./Documents/Sprint%20documents/SPRINT%207/)



## Sprint 8 Documentation & Finalization

### Explain how the project was finalized
The project was finalized with fixing old UI bugs, creating and updating diagrams and updating documentation.

Glowstone UML diagrams
![Class Diagram](./Documents/diagrams/GlowstoneClassDiagram.pdf)
![Deployment Diagram](./Documents/diagrams/GlowstoneDeploymentDiagram.pdf)
![Activity Diagram](./Documents/diagrams/GlowstoneActivityDiagram.pdf)
![Sequence Diagram](./Documents/diagrams/GlowstoneSequenceDiagram.pdf)

## How to Run the Project

requirements:
 - docker
 - X server (linux)
 - [Xming](https://sourceforge.net/projects/xming/) (windows)

#### 1. Setup MariaDB

Download the [docker-compose.yml](./DB/mariadb/docker/docker-compose.yml) file

or

Create a `docker-compose.yml` file containing the following text
```
services:

  db:
    image: mariadb
    restart: unless-stopped
    environment:
      MARIADB_ROOT_PASSWORD: example
    ports:
      - 3306:3306

  adminer:
    image: adminer
    restart: unless-stopped
    ports:
      - 8000:8080
```

Open a terminal in the same folder as the docker-compose.yml file

Start the Mariadb container with `docker compose up -d`

#### 3. Setup X server

##### Windows

Download and install [Xming](https://sourceforge.net/projects/xming/)

Start XLaunch

Use default setting in XLaunch

##### Linux

Download and install `xorg-xhost` if you have X server

or

Download and install `xorg-xwayland` and `xorg-xhost` if you have Wayland

Run `xhost +local:`

#### 3. Download docker image

`docker pull leoleerila/glowstone:v2`

#### 4. Start Glowstone

##### Windows

Run
`docker run --network=host --rm -e DISPLAY=host.docker.internal:0 leoleerila/glowstone:v2`

##### Linux

Run
`docker run --network=host --rm -e DISPLAY=:1 leoleerila/glowstone:v2`

## Testing instructions

requirements:
 - git
 - Java 17
 - Maven
 - Docker

##### To run Glowstone unit tests first clone the Glowstone repository.

run
`git clone https://github.com/LeoLeerila/Glowstone`

##### Start the MariaDB and adminer containers from ![docker-compose.yml](./DB/mariadb/docker/docker-compose.yml) file.

Open a terminal in the same folder as the docker-compose.yml file

Start the containers with `docker compose up -d`

##### Import the ![GlowstoneV2test.sql](./DB/GlowstoneV2test.sql) file in adminer

Open ![localhost:8000](http://localhost:8000/)
Login with
 - username root
 - password example

Select Import
Upload ![GlowstoneV2test.sql](./DB/GlowstoneV2test.sql) with the file upload option.
Select Execute to run the GlowstoneV2test.sql file in MariaDB

##### Navigate to the glowstone directory.

Open a terminal in the same folder as the pom.xml file in the Glowstone/glowstone directory

##### Run the Unit tests

run
`mvn clean test`

##### View unit test results

Open the new directory called target
Navigate to site/jacoco/
Open index.html

## Repository Structure

*  [/Glowstone](.) project root folder
  * [/DB](./DB) contains glowstone and glowstone-test database schemas subfolders contain the MariaDB and adminer docker-compose file
  * [/Documents](./Documents)
    * [/Acceptance\ test\ plan](./Documents/Acceptance%20test%20plan) contains the acceptance test plan
    * [/diagrams](./Documents/diagrams) contains Glowstone UML diagrams
    * [/images](./Documents/images) contains images used in this readme
    * [/Presentation](./Documents/Presentation) contains presentation powerpoint files
    * [/Reports](./Documents/Reports) contains UATesting and static code review reports
    * [/Sprint](./Documents/Sprint%20documents)\ documents contains sprint specific documentation
    * [/glowstone](./glowstone)
      * [/src](./glowstone/src)
        * [/main](./glowstone/src/main)
          * [/java](./glowstone/src/main/java)
            * [/glowstone](./glowstone/src/main/java/glowstone)
                * [/controller](./glowstone/src/main/java/glowstone/controller) contains java classes used to create, update and delete notes in the GUI and save the notes to the database
                * [/main](./glowstone/src/main/java/glowstone/main) contains the main java class used to launch Glowstone
                * [/model](./glowstone/src/main/java/glowstone/model) contains java classes used to construct note, category and tab objects and connect the database
                * [/view](./glowstone/src/main/java/glowstone/view) contains java classes used to render the application window
          * [/resources](./glowstone/src/main/resources) contains localization and styling files
        * [/test](./glowstone/src/test) contains unit tests


## old
## Design & Development Methodology

We used the agile methodology.

We used MVC architecture for the project structure.
![Glowstone_DB_V2.png](./Documents/diagrams/Glowstone_DB_V2.png)
![Glowstone_Relational_Schema_V2.png](./Documents/diagrams/Glowstone_Relational_Schema_V2.png)

Frontend and backend were split to different branches in which the features were implemented.
After frontend and backend branches had their features implemented they were merged to a testing branch to connect the backend and frontend features.
After frontend and backend were connected this branch was tested before merging to main.

MariaDB uses utf8 encoding by default so any text in the supported languages entered by the user will be saved correctly, the supported languages include English, Finnish, Russian and Japanese.

Static text in the app is not stored in the database.

## Functional Testing

![Glowstone_Code_Coverage.png](./Documents/images/Glowstone_Code_Coverage.png)

## Localization settings

![Glowstone_localization_main_view.png](./Documents/images/Glowstone_localization_main_view.png)

To change the localization settings in Glowstone first open the settings menu in the top right corner.

![Glowstone_localization_popup.png](./Documents/images/Glowstone_localization_popup.png)

Select your preferred language from the popup menu.

## Setup & Execution

### Docker image

requirements:
 - docker
 - X server (linux)
 - [Xming](https://sourceforge.net/projects/xming/) (windows)

#### 1. Setup MariaDB

Download the [docker-compose.yml](./DB/mariadb/docker/docker-compose.yml) file

or

Create a `docker-compose.yml` file containing the following text
```
services:

  db:
    image: mariadb
    restart: unless-stopped
    environment:
      MARIADB_ROOT_PASSWORD: example
    ports:
      - 3306:3306

  adminer:
    image: adminer
    restart: unless-stopped
    ports:
      - 8000:8080
```

Open a terminal in the same folder as the docker-compose.yml file

Start the Mariadb container with `docker compose up -d`

#### 3. Setup X server

##### Windows

Download and install [Xming](https://sourceforge.net/projects/xming/)

Start XLaunch

Use default setting in XLaunch

##### Linux

Download and install `xorg-xhost` if you have X server

or

Download and install `xorg-xwayland` and `xorg-xhost` if you have Wayland

Run `xhost +local:`

#### 3. Download docker image

`docker pull leoleerila/glowstone:v2`

#### 4. Start the docker image

##### Windows

Run
`docker run --network=host --rm -e DISPLAY=host.docker.internal:0 leoleerila/glowstone:v2`

##### Linux

Run
`docker run --network=host --rm -e DISPLAY=:1 leoleerila/glowstone:v2`