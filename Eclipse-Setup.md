To set up the development environment for CatBox, you first need to install [Eclipse for Java EE Developpers](http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/neon1a). The link provided is for Neon 1A package, it is reccomended you download the latest up-to-date package.

You also need a Tomcat distribution.CatBox is being developped on [Tomcat 9](https://tomcat.apache.org/download-90.cgi) but it is reccomended you get the latest version.

You will need Buildship Gradle installed to use Gradle for this project. Gradle makes dependency management so much easier for this project, and most of this page will be rewritten as a result.

# MeowLib
**It is reccomended you add the MeowLib project first, as the Frontend and the Backend depend on the DTO classes found in the library.**
Create a new Gradle Project and point it to where MeowLib is. Done

# Backend
## JavaFX
It is reccomended to install de e(fx)clipse plugin from the Java Marketplace for JavaFX.

## Gradle
Create a new Gradle Project and point it to where Backend is. Done.

# Frontend
Frontend needs to be setup as a Dynamic Web Project in Eclipse. Switch to the Java EE perspective in Eclipse and from the File Menu, select new Create then Dynamic Web Project. Create a new Tomcat server and use this for the project. Then select Location and navigate to CatBox/Frontend.

## Gradle
Right-click the project and select Configure > Add Groovy nature. Done.