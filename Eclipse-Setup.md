To set up the development environment for CatBox, you first need to install [Eclipse for Java EE Developpers](http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/neon1a). The link provided is for Neon 1A package, it is reccomended you download the latest up-to-date package.

You also need a Tomcat distribution.CatBox is being developped on [Tomcat 9](https://tomcat.apache.org/download-90.cgi) but it is reccomended you get the latest version.

# MeowLib
**It is reccomended you add the MeowLib project first, as the Frontend and the Backend depend on the DTO classes found in the library.**
From the Java Perspective, go to the File menu, then Create and select Java Project. Select Location and navigate to CatBox/MeowLib. On the next page, go to Libraries and add JUnit 4. Then click Finish.

# Frontend
Frontend needs to be setup as a Dynamic Web Project in Eclipse. Switch to the Java EE perspective in Eclipse and from the File Menu, select new Create then Dynamic Web Project. Create a new Tomcat server and use this for the project. Then select Location and navigate to CatBox/Frontend.

## Build Path
Open Project Settings then Java Build Path to add elements to the Build Path.

### MeowLib
You need MeowLib to access the DTO used by the REST APIs of the project. In Project Settings, go to Java Build Path and in Project, select MeowLib.

### Libraries
Add the JUnit 4 library to the Java Build Path.

### Tomcat/Jersey/Jackson/JSTL/Postgres JARs
Add all the JARs from the WebContent/WEB-INF/lib directory to the build path.

### Runtime Classpath
Open up the Tomcat Server overview page and select Open Launch Configuration. In the Classpath tab, under User Entries, add Postgres JAR. Since Postgres is instanciated dynamically through JDBC DriverManager.

# Backend
## JavaFX
You need to install de e(fx)clipse plugin from the Java Marketplace for the JavaFX prerequisites.

## Build Path
### MeowLib
Add the MeowLib project to the Java Build Path

### Libraries
Add the JUnit 4 and JavaFX SDK libraries.

### JARs
Add the Jackson/Jersey JARs from the Frontend project to the classpath. Also add the Pi4J JARs from the Backend project.