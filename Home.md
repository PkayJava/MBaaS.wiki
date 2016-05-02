Welcome to the MBaaS wiki!
# Demo Url
* address : http://pkayjava.ddns.net:9080/mbaas-server
* login : admin
* password : admin

# Server Requirement
* Java 8
* Apache Tomcat 8
* MariaDB 10.1 & MySQL 5.6
* Ubuntu 15.10
* Hyperic Sigar 1.7.0 => /usr/lib
* :/>sudo apt-get install sysstat

# Build & Compile Requirement
* Java 8
* Gradle 2
* MariaDB 10.1 & MySQL 5.6

# Development Requirement
* Java 8
* Gradle 2
* MariaDB 10.1 & MySQL 5.6
* Ubuntu 15.10
* Hyperic Sigar 1.7.0 => /usr/lib
* Eclipse / IntelliJ
* git
* :/>sudo apt-get install sysstat

# Compile & Build
:/>cd ~

:/>mkdir -p ~/.xml

:/>git clone https://github.com/PkayJava/MBaaS.git

:/>cd ~/MBaaB

:/>cp mbaas-server/mbaas.properties.xml ~/.xml

:/>gradle run