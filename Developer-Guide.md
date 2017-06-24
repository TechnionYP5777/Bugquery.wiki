# BugQuery - Developer Guide
If you'd like to contribute to the plugin, please use Eclipse for RCP and RAP Developers, which includes all the necessary packages, and also supports the server application. To work on the server application alone (the BugQuery website, most algorithms), most current versions of Eclipse will do.

## Setup BugQuery
1. Clone BugQuery using `git clone git@github.com:TechnionYP5777/Bugquery.git`
2. Launch Eclipse, go to the `file` menu, and select `import...`
3. In the import dialog, select `Existing Maven Projects` from `Maven`
4. For the root directory select `/Bugquery/BugQueryParent`, then click `Select All` and `Finish`
5. These project were imported into your Eclipse workspace:
 - **BugQueryServerSide** has code for stack trace extraction and comparison, the database parser, and the website.
 - **BugQueryPlugin** is the plug-in project.
 - **BugQueryParent** is a stub.

## BugQueryPlugin
Note: If you'd like to contribute to the plug-in, please use [Eclipse for RCP and RAP Developers](http://www.eclipse.org/downloads/packages/eclipse-rcp-and-rap-developers/neon2rc3).
### Plug-in Contents
- `com.bugquery.actions` has handlers for the commands BugQuery supports. They all send their input to `SendTrace`, which extract a stack trace from the input and sends it to the local server.
- `com.bugquery.stacktrace`: `GetTrace.java` implements several methods of stack trace collection, `ExtractTrace.java` uses a regex to extract a stack trace from the input.
Find more detailed information in the code itself.
- Additional Files:
 - `src/test/java` is the source folder for tests.
 - `META-INF/MANIFEST.MF` has all the meta information about the plug-in.
 - `plugin.xml` defines the plug-in's commands and extension.
 - `icons/bugquery.gif` is the plug-in's toolbar icon.

## Set Up A Server for BugQueryServerSide (Linux)
1. Add the following plug-ins to your Eclipse installation:
 - [Eclipse JST Server Adapters (Apache Tomcat, JOnAS, J2EE)](https://marketplace.eclipse.org/content/eclipse-jst-server-adapters-apache-tomcat-jonas-j2ee)
 - Eclipse > Help > Install New Software > Work with "Neon - http://download.eclipse.org/releases/neon" (for eclipse neon) > Select "Web, XML, Java EE and OSGi Enterprise Development" > Finish (This part is for tomcat versions higher than 8)
 - [Maven (Java EE) Integration for Eclipse WTP (Luna/Mars)](http://marketplace.eclipse.org/content/maven-java-ee-integration-eclipse-wtp-lunamars)
 - The following was checked on Eclipse Neon.
2. Right Click `/BugQueryServerSide/pom.xml`, select `Run as Maven install`
3. Choose Application.java located at the "src/main/java" folder at the "com.bugquery.serverside" package, and run it, you should a see "Spring" character art indicating the server is running.

Visit [http://localhost:8080/BugQueryServerSide/](http://localhost:8080/BugQueryServerSide/) to make sure everything works properly.
