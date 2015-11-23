# Getting Started

This document lists the steps to get the Dummy/Bootstrap connector working on an AEM 6.1 GA build.

1) Get the latest version of Dummy Connector from the Git repo 
2) Download the [Archiva Servlet](http://helpx.adobe.com/experience-manager/kb/HowToUseCQ5AsMavenRepository/_jcr_content/main-pars/download/file.res/cq5-archiva-servlet-1.5.zip) and install it on your local AEM instance using the package manager.
3) Once this is done verify if the http://localhost:4502/maven/repository link works. You might see a blank screen, but that’s ok.
4) Update your Maven settings.xml with the included entries for AEM repository

`<repositories>
    <repository>
        <id>localinstance</id>
        <name>AEM local repository</name>
        <url>http://localhost:4502/maven/repository</url>
        <releases>
            <enabled>true</enabled>
        </releases>
        <snapshots>
            <enabled>true</enabled>
        </snapshots>
    </repository>
</repositories>
 
<pluginRepositories>
    <pluginRepository>
        <id>localinstance</id>
        <name>AEM local repository</name>
        <url>http://localhost:4502/maven/repository</url>
        <releases>
            <enabled>true</enabled>
        </releases>
        <snapshots>
            <enabled>true</enabled>
        </snapshots>
    </pluginRepository>
</pluginRepositories>
 
<servers>
    <server>
        <id>localinstance</id>
        <username>admin</username>
        <password>admin</password>
    </server>
</servers>`

5) Navigate to the dummy-connector directory and run the following command

`mvn clean install -U`

6) You can also run the build and install the connector package on the local AEM instance using the following mvn goal

`cd ~/git/dummy-connector/content
mvn clean install vault:install`