Welcome to the MBaaS wiki!
# Getting Started 
* https://pkayjava.github.io/MBaaS

# Demo Url
* Does not working, Internet is cut off
* address : http://skh2016.ddns.net:9080/mbaas-server
* login : admin
* password : admin

# Server Requirement
* Java 8
* Apache Tomcat 8
* MariaDB 10.1 or MySQL 5.6
* Ubuntu 16.04
* Hyperic Sigar 1.6.4 => /usr/lib

# Build & Compile Requirement
* Java 8
* Gradle 2
* MariaDB 10.1 or MySQL 5.6

# Development Requirement
* Java 8
* Gradle 2
* MariaDB 10.1 or MySQL 5.6
* Ubuntu 16.04
* Hyperic Sigar 1.6.4 => /usr/lib
* Eclipse / IntelliJ
* git

# Compile & Build
:/>cd ~

:/>mkdir -p ~/.xml

:/>git clone https://github.com/PkayJava/MBaaS.git

:/>cd ~/MBaaB

:/>cp mbaas-server/mbaas.properties.xml ~/.xml

:/>build.sh