# GLOWSTONE 

## Overview & Objectives

Explain what the system is in 5-8 lines #TODO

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

Vision statement #TODO

Main goals of the system #TODO

Key features #TODO
  - 

Definition of success (what makes the project complete) #TODO

## Project plan & Sprint structure

Explain how the project was organized #TODO

Develpment methodology #TODO

Sprint lenght #TODO

Overview of all 8 sprints with goals #TODO

We used the agile methodology.

We used MVC architecture for the project structure.

The project was split into 8 sprints with a length of 2 weeks, sprints 4 and 8 had a length of 1 week.

#### Sprint 1-4
The main goal for sprints 1-4 was to make a working application.
Frontend and backend were split to different branches in which the features were implemented.
After frontend and backend branches had their features implemented they were merged to a testing branch to connect the backend and frontend features.
After frontend and backend were connected this branch was tested before merging to main.
Frontend Localization with support for English, Finnish and Russian.

#### Sprint 5-8 #TODO
The main goal for sprints 5-8 was to add localization and documentation while refining the implemented project features further.
Extend the frontend supported languages with Japanese.
MariaDB uses utf8 encoding by default so any text in the supported languages entered by the user will be saved correctly.
Code quality was ensured with SonarQube
Functional and non-functional testing was performed.

## Sprint 1 Project Planning & Vision

Describe foundational planning artifacts #TODO

Project plan summary #TODO

Backlog creation #TODO

Vision validation #TODO

Risk and scope definition #TODO

Link to detailed planning documents #TODO

## Sprint 2 Requirements & Database

Describe system requirements and data design #TODO

Functional requirements summary #TODO

Database implementation overview #TODO

Unit testing strategy and tools #TODO

The database used in Glowstone is MariaDB running in a docker container.
The database stores all dynamic text and images created by the user in Glowstone.
Glowstone automatically creates a new database in MariaDB if the database does not exist, if the database exists Glowstone will read all notes, categories and tabs from the database and display them to the user on startup.

Use Case Diagram
![Glowstone_DB_V2.png](./Documents/diagrams/GlowstoneUseCaseDiagram.pdf)
ER Diagram
![Glowstone_DB_V2.png](./Documents/diagrams/Glowstone_DB_V2.png)

## Sprint 3 UI Implementation & CI

Describe user interface and automation #TODO

UI framework and design approach #TODO

Screens implemented #TODO

Code coverage goals and tools #TODO

Jenkins pipeline description #TODO
  Build
  Test
  Coverage

## Sprint 4 Docker Containerization

Describe how the system was containerized #TODO

Purpose of Docker in the project #TODO

Services containerized #TODO

Dockerfile and compose overview #TODO

How containers are used in development/testing #TODO

Glowstone can run as a standalone javaFX application but is designed to run in a docker container.
Docker is used in the project for compatibility on different devices and ease of use.
MariaDB is required by Glowstone to operate correctly, a ![docker-compose](./docker-compose.yml) file is included in this repository and readme file to setup the MariaDB docker container.
A ![dockerfile](./glowstone/Dockerfile) is included in this repository to build a Docker image of Glowstone.
A seperate ![docker-compose](./DB/mariadb/docker/docker-compose.yml) file is used for development and testing, this file includes adminer for manual database creation and modification.

## Sprint 5 UI Localization & Kubernetes

Describe scalability and internationalization #TODO

Supported UI languages #TODO

Localization approach #TODO

## Sprint 6 Database Localization

Describe database-level localization #TODO

Language- or region-specific data handling #TODO

Migration or schema changes #TODO

Validation approach #TODO

MariaDB uses utf-8 by default and supports all frontend supported localizations.
Glowstone stores only user generated text and images in the database.


## Sprint 7 Quality Assurance

Explain how quality was ensured #TODO

SonarQube usage and metrics #TODO

Code quality goals #TODO

Functional and non-functional Testing #TODO

Code quality was ensured with static code analysis using SonarQube.
Code quality goals were to have security, reliability and maintainability problems at or above B grade in SonarQube.


SonarQube Summary report
![Glowstone_SonarQube_Summary.png](./Documents/images/Glowstone_SonarQube_Summary.png)

## Sprint 8 Documentation & Finalization

Explain how the project was finalized #TODO

Technical documentation #TODO

User documentation #TODO

Final system architecture diagram #TODO

The project was finalized with fixing old UI bugs, creating and updating diagrams and updating documentation.


Glowstone UML diagrams
![Class Diagram](./Documents/diagrams/GlowstoneClassDiagram.pdf)
![Deployment Diagram](./Documents/diagrams/GlowstoneDeploymentDiagram.pdf)
![Activity Diagram](./Documents/diagrams/GlowstoneActivityDiagram.pdf)
![Sequence Diagram](./Documents/diagrams/GlowstoneSequenceDiagram.pdf)

## How to Run the Project

This section must be practical and reproducible #TODO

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

Explain how testing can be executed #TODO

How to run unit tests #TODO

Test coverage access #TODO

## Repository Structure

Explain the main directories #TODO

/Glowstone project root folder
  /DB contains glowstone and glowstone-test database schemas subfolders contain the MariaDB and adminer docker-compose file
  /Documents
    /Acceptance\ test\ plan contains the acceptance test plan
    /diagrams contains Glowstone UML diagrams
    /images contains images used in this readme
    /Presentation contains presentation powerpoint files
    /Reports contains UATesting and static code review reports
    /Sprint\ documents contains sprint specific documentation
  /glowstone
    /src
      /main
        /java
          /glowstone
            /controller contains java classes used to #TODO
            /main contains the main java class used to launch Glowstone
            /model contains java classes used to construct note, category and tab objects and connect the database
            /view contains java classes used to render the application window
        /resources contains localization and styling files
      /test contains unit tests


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