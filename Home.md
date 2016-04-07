Welcome to the MBaaS wiki!
# Demo Url
* address : http://pkayjava.ddns.net:9080/mbaas-server
* login : admin
* password : admin

# Server Requirement
* Java 8
* Apache Tomcat 8
* MariaDB 10.1
* Ubuntu 15.10
* Hyperic Sigar 1.7.0 => /usr/lib

# Build & Compile Requirement
* Java 8
* Apache Maven 3
* MariaDB 10.1

# Development Requirement
* Java 8
* Apache Maven 3
* MariaDB 10.1
* Ubuntu 15.10
* Hyperic Sigar 1.7.0 => /usr/lib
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

//run with jetty server with unit testing
:/>mvn jetty:run -DskipTests

// run with tomcat server with unit testing
:/>mvn tomcat7:run -DskipTests
