## Overview
BugQuery is comprised of 3 codependent projects:
 - **BugQueryServerSide** is a server application, that runs using Spring Boot. The application serves the website, communicates with the MySQL database (and helps parse it), and includes code for stack trace extraction and comparison.
 - **BugQueryPlugin** is a plugin for Eclipse, that extends its stack trace handling mechanisms. 
 - **The database**, which is an index of stack traces from questions, and relevant answers, sorted by exception type.

## Requirements
If you'd like to contribute to the plugin, please use [Eclipse for RCP and RAP Developers](http://www.eclipse.org/downloads/packages/eclipse-rcp-and-rap-developers/neon3), which includes all the necessary packages, and also supports the server application. To work on the server application alone (the BugQuery website, most algorithms), most current versions of Eclipse will do.

## Setup BugQuery
1. Clone BugQuery using `git clone git@github.com:TechnionYP5777/Bugquery.git`
2. Launch Eclipse, go to the `file` menu, and select `import...`
3. In the import dialog, select `Existing Maven Projects` from `Maven`
4. For the root directory select `/Bugquery/BugQueryParent`, then click `Select All` and `Finish`