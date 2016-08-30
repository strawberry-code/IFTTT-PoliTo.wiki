# <a id="How_to_install"></a>**Installation guide**

### Requirements

*   The [Spring Tool Suite](https://spring.io/tools) IDE
*   The [Apache Tomcat 8.0.36](http://it.apache.contactlab.it/tomcat/tomcat-8/v8.0.36/bin/apache-tomcat-8.0.36.zip) server
*   A GitHub desktop client (optional)

### Installation guide

1.  From STS, create a new Maven Project
2.  Configure the new project with these settings:
    1.  Archetype: maven-archetype-webapp
    2.  GroupID: it.polito.ai.ifttt
    3.  Artifact: progetto
3.  Add the project to Tomcat Server
4.  [Clone](github-mac://openRepo/https://github.com/cristiano-c/progetto) or download the [.zip](https://github.com/cristiano-c/progetto/archive/master.zip)
5.  Copy, paste and replace the GitHub folder content onto the STS project yet created
6.  Make sure to relocate the Git repository in the correct folder
7.  On STS click "Update Maven Project" and wait the libraries downloading
8.  Run on Server, select Tomcat click and enjoy