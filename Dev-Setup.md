Configuring a development environment

# Tools

## Java code

* [JSE 13+](http://www.oracle.com/technetwork/java/javase/downloads/index.html) or [Open JDK13](http://jdk.java.net/13/)
* IDE [IntelliJ](https://www.jetbrains.com/idea/) or [Eclipse (java package)](http://www.eclipse.org/downloads/eclipse-packages/) + [Lombok](https://projectlombok.org/)
* (recommended) [Docker](https://www.docker.com/)
* (recommended) [Maven 3.5.2+](https://maven.apache.org/download.cgi)
* A MySQL (or another compatible) database

## Everything else

* [Visual Studio Code](https://code.visualstudio.com/)
* npm

# Database setup

For the below samples, we need a MySQL server for `ligoj-api` container.

Note: At the first start, schema is updated/created and the initial data is inserted into the database.

## With your own database

```sql
mysql --user=root
CREATE DATABASE `ligoj` DEFAULT CHARACTER SET utf8mb4 DEFAULT COLLATE utf8mb4_bin;
GRANT ALL PRIVILEGES ON `ligoj`.*  TO 'ligoj'@'localhost' IDENTIFIED BY 'ligoj';
FLUSH PRIVILEGES;
quit
```

## With a fresh new database 

```
docker run --name ligoj-db -d -p 3306:3306 -e MYSQL_RANDOM_ROOT_PASSWORD=yes -e MYSQL_DATABASE=ligoj -e MYSQL_USER=ligoj -e MYSQL_PASSWORD=ligoj -d mysql:5.7
```
# Building

Docker build (ARG) variables:

```
NEXUS_URL : Repository base host used to download the WAR files
VERSION   : Ligoj version, used to build the WAR_URL
WAR_URL   : Full WAR URL, built from NEXUS_URL and VERSION
```

# Running

## With Maven CLI

```
git clone https://github.com/ligoj/ligoj
mvn spring-boot:run -f app-api/pom.xml& 
mvn spring-boot:run -f app-ui/pom.xml&
```

## With your IDE

From your IDE, without Maven runner (but Maven classpath contribution), create and execute 2 run configurations with the following main classes :

```
org.ligoj.boot.api.Application
org.ligoj.boot.web.Application
```

Notes these launchers (*.launch) are already configured for Eclipse.
See [Wiki page](https://github.com/ligoj/ligoj/wiki/Dev-Setup) for more information.

# Packaging

When the WAR is built you can enable minified CSS/JS with the maven profile 'minify'. This requires 'clean-css-cli' NPM module.

```
npm install clean-css-cli -g
mvn clean package -Pminifiy -DskipTests=true
```

# Deploying

Nexus OSS

```
mvn clean deploy -Dgpg.skip=false -Psources,javadoc,minify -DskipTests=true
```

Bintray

```
mvn deploy -Dgpg.skip=false -Psources,javadoc,bintray,minify -DskipTests=true
```

# Setup notices

For java enable, when using Eclipse compiler, enable 'Store information about method parameters (usable with reflection)' in general preferences/Java/Compiler