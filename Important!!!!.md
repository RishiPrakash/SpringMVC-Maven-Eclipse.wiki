Welcome to the SpringMVC-Maven-Eclipse wiki!

1. Create initial structure with 
```
mvn archetype:generate -DgroupId=SpringMVC -DartifactId=SpringMVCExamples 
	-DarchetypeArtifactId=maven-archetype-webapp -DinteractiveMode=false
```
 2.  use the following dependencies in pom.xml
```
<dependency>
  <groupId>org.springframework</groupId>
  <artifactId>spring-webmvc</artifactId>
  <version>3.1.2.RELEASE</version>  
</dependency>
<dependency>
<groupId>javax.servlet</groupId>
<artifactId>jstl</artifactId>
<version>1.2</version>
</dependency>

```
3. For reference following is my project directory tree view

```
.
├── pom.xml
├── src
│   └── main
│       ├── java
│       │   └── SpringMVC
│       │       ├── Actor.java
│       │       └── HelloController.java
│       ├── resources
│       └── webapp
│           ├── WEB-INF
│           │   ├── sayHello.jsp
│           │   ├── springmvc-servlet.xml
│           │   └── web.xml
│           └── index.jsp
└── target
    ├── classes
    │   └── SpringMVC
    │       ├── Actor.class
    │       └── HelloController.class
    ├── m2e-wtp
    │   └── web-resources
    │       └── META-INF
    │           ├── MANIFEST.MF
    │           └── maven
    │               └── SpringMVC
    │                   └── SpringExMVCExamples
    │                       ├── pom.properties
    │                       └── pom.xml
    ├── maven-status
    │   └── maven-compiler-plugin
    │       └── compile
    │           └── default-compile
    │               ├── createdFiles.lst
    │               └── inputFiles.lst
    └── test-classes
```