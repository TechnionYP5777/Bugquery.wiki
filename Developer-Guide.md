# BugQuery - Developer Guide
To contribute to BugQuery, clone it with `git`: navigate to your Eclipse workspace directory, and use the command `git clone git@github.com:TechnionYP5777/Bugquery.git` in your terminal. 

## Set Up BugQuery in Eclipse
1. Launch Eclipse.
2. Go to the `file` menu, and select `import...`
3. In the import dialog, select `Existing Maven Projects` from `Maven`
4. For the root directory select `/Bugquery/BugQueryParent`, then click `Select All` and `Finish`
5. These project were imported into your Eclipse workspace:
 - **BugQueryServerSide** has code for stack trace extraction and comparison, the database parser, and the website.
 - **BugQueryPlugin** is the plug-in project.
 - **BugQueryParent** is a stub.

## BugQueryPlugin
Note: If you'd like to contribute to the plug-in, please use [Eclipse for RCP and RAP Developers](http://www.eclipse.org/downloads/packages/eclipse-rcp-and-rap-developers/heliosr).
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
 - [Maven (Java EE) Integration for Eclipse WTP (Luna/Mars)](http://marketplace.eclipse.org/content/maven-java-ee-integration-eclipse-wtp-lunamars)
2. Download [Apache Tomcat](https://tomcat.apache.org/download-80.cgi), extract it.
3. Add the path to your Tomcat server as a new Server Runtime Environment. Go to `Preferences > Server > Runtime Environment > Add…`, select the version number that matches your installation, mark `create local server`, and click `Finish`.
4. Add as a new server using the New Server wizard (`Window > Show View > Servers`, then right click the window and select `New > Server`)
5. Right Click `/BugQueryServerSide/pom.xml`, select `Run as Maven install`
6. Modify `BugQueryServerSide`'s run configurations: Select Apache Tomcat, press `New`, then `Apply`
7. Run the project as server.

Visit [http://localhost:8080/BugQueryServerSide/](http://localhost:8080/BugQueryServerSide/) to make sure everything works properly.

For a similar setup process, complete with screenshots, try this tutorial: [Using Tomcat 8.5 with Eclipse Neon on Ubuntu](https://marcin-chwedczuk.github.io/using-tomcat-8.5-with-eclipse-neon).
