# BugQuery Essentials
This guide provides the essential information you can use to debug your code with BugQuery. It describes in detail the services BugQuery offers online and as a plug-in for Eclipse.

## Eclipse Plug-in

![](https://raw.githubusercontent.com/TechnionYP5777/Bugquery/master/BugQueryServerSide/src/main/resources/static/img/guide/bugquery_window.png)

BugQuery's Eclipse plug-in collects your program's stack trace, and helps you debug by automatically finding a relevant solution online, using BugQuery's index.

This section will help you install the plug-in, and teach you how to use it.

### Set Up

To use this plug-in you must have Eclipse installed on your machine. The plug-in is supported in Eclipse Neon (which you can download from the [Eclipse Foundation website](http://www.eclipse.org/downloads/)). We recommend [Eclipse IDE for Java Developers](https://www.eclipse.org/downloads/packages/eclipse-ide-java-developers/neon3). To install the latest version of the BugQuery plug-in please follow the directions in our [[Client Game Plug in Installation]] wiki. In the future, the plug-in will be available in the Eclipse marketplace.

### Quickly Solve Bugs
![](https://raw.githubusercontent.com/TechnionYP5777/Bugquery/master/BugQueryServerSide/src/main/resources/static/img/guide/bugquery_window_select.png)

First, locate BugQuery's toolbar in the Eclipse toolbar. Click the arrow next to the main icon (![](https://raw.githubusercontent.com/TechnionYP5777/Bugquery/master/BugQueryServerSide/src/main/resources/static/img/guide/bugquery_main.gif)) to select the project you want BugQuery to debug from the drop-down menu.

![](https://raw.githubusercontent.com/TechnionYP5777/Bugquery/master/BugQueryServerSide/src/main/resources/static/img/guide/bugquery_dropdown.png)

There are several methods you can use to debug with BugQuery. The plug-in will use the method you choose to retrieve the stack trace (which includes details about your execution), and then will display search results from our database in your default browser. BugQuery Markers will be added to the relevant lines in your code.

With the BugQuery plug-in installed, you can choose from this selection of stack extraction methods:

![](https://raw.githubusercontent.com/TechnionYP5777/Bugquery/master/BugQueryServerSide/src/main/resources/static/img/guide/bugquery_in_console.png)
* **Extract the trace from a console.** After an unsuccessful execution in Eclipse, the BugQuery plug-in can automatically isolate your program's stack trace from the console output. You can either press the BugQuery button shown above your console, or select the command's icon (![](https://raw.githubusercontent.com/TechnionYP5777/Bugquery/master/BugQueryServerSide/src/main/resources/static/img/guide/bugquery_console.gif)) in the toolbar. You can also use the keyboard shortcut `ctrl+6` (or `⌘+6` in macOS).

![](https://raw.githubusercontent.com/TechnionYP5777/Bugquery/master/BugQueryServerSide/src/main/resources/static/img/guide/bugquery_in_dialog.png)
* **Input the trace yourself.** If other methods fail, you can always initiate a BugQuery search with your own input. Add your query (your stack trace) to the system clipboard using your default copy or cut, and select `Trace from Clipboard` (![](https://raw.githubusercontent.com/TechnionYP5777/Bugquery/master/BugQueryServerSide/src/main/resources/static/img/guide/bugquery_clipboard.gif)) from the BugQuery toolbar. Alternatively, pick `Trace from User Dialog` (![](https://raw.githubusercontent.com/TechnionYP5777/Bugquery/master/BugQueryServerSide/src/main/resources/static/img/guide/bugquery_dialog.gif)) , and insert your query in the window that opens up. Click OK and you are set. You don't have to worry about formatting or adding unnecessary information - the plug-in faithfully extracts the important parts of your input.


## Website
![](https://raw.githubusercontent.com/TechnionYP5777/Bugquery/master/BugQueryServerSide/src/main/resources/static/img/guide/bugquery_website.png)

Temporarily available at [http://yonilx.ddns.net:2017](http://yonilx.ddns.net:2017), the website lets you interact with BugQuery online. Most notably, you can query the database with traces in our [Submit](http://yonilx.ddns.net:2017/submit) page.