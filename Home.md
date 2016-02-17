Welcome to the MBaaS wiki!

# Server Requirement
* Java 8
* Apache Tomcat 8
* MariaDB 10.1

# Build & Compile Requirement
* Java 8
* Apache Maven 3
* MariaDB 10.1

# Development Requirement
* Java 8
* Apache Maven 3
* MariaDB 10.1
* Ubuntu 15.10
* Eclipse / IntelliJ
* git

# Compile & Build
:/>cd ~

:/>mkdir -p ~/.xml

:/>git clone https://github.com/PkayJava/MBaaS.git

:/>cd ~/MBaaB

:/>cp mbaas-jooq/mbaas-jooq.properties ~/.xml

:/>cp mbaas-server/mbaas.properties.xml ~/.xml

:/>mvn clean install -DskipTests