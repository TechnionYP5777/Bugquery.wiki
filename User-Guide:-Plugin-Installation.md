## Overview
Our plugin for Eclipse is available in the Eclipse Marketplace, [at this link](https://marketplace.eclipse.org/content/bugquery-plugin). If you have a current version of Eclipse (that includes Eclipse Marketplace Client), you can use either the client in your IDE, or the plugin's page in the website.

If your installation of Eclipse doesn't include a Marketplace client, go to the [[this section|User Guide: Plugin Installation#Install without Eclipse Marketplace]]. 

### Table of contents
- [Install using Eclipse Marketplace](#install-using-eclipse-marketplace)
    - [Install from the IDE](#install-from-the-ide)
    - [Install from the Eclipse Marketplace Website](#install-from-the-eclipse-marketplace-website)
- [Install without Eclipse Marketplace](#install-without-eclipse-marketplace)

## Install using Eclipse Marketplace
### Install from the IDE
Open Eclipse, and select `Eclipse Marketplace...` from the `Help` menu. 

![Imgur](http://i.imgur.com/BxaG0Aq.png)

Search for "BugQuery" in the Marketplace Client and click on the `Install` button.

![Imgur](http://i.imgur.com/o2A6Ost.png)

Accept the license, and click `Finish`.

![Imgur](http://i.imgur.com/VQIV8tM.png)

If you get a security warning click `OK`.

![Imgur](http://i.imgur.com/8WARtYw.png)

The plugin should now be installing.

![Imgur](http://i.imgur.com/RzZBxkC.png)

When the installation is complete, click `Yes` to restart the program and use the plugin.

![Imgur](http://i.imgur.com/d1UL7ny.png)



### Install from the Eclipse Marketplace Website
Go to [marketplace.eclipse.org/content/bugquery-plugin](https://marketplace.eclipse.org/content/bugquery-plugin) in you favorite browser.

![Imgur](http://i.imgur.com/vGU9sqD.png)

Drag the install button ![Imgur](http://i.imgur.com/ptQCSpH.png) into your running Eclipse workspace. If your version of Eclipse includes a Marketplace client, a dialog called `Confirm Selected Features` should open (if not, please use a method that doesn't require Eclipse Marketplace). 
Click `Confirm >`.

![Imgur](http://i.imgur.com/E1wA69b.png)

Continue as you would installing from the IDE (see above - confirm the license and restart).

## Install without Eclipse Marketplace

Open Eclipse, and select `Install New Software...` from the `Help` menu.

![Imgur](http://i.imgur.com/0SEERn0.png)

In the Install window, click on `Add...`.

![Imgur](http://i.imgur.com/pHZVqT6.png)

Fill in the following, and click `OK`.
```
Name: BugQuery
Location: http://ssdlbugquery.cs.technion.ac.il/feature
```

![Imgur](http://i.imgur.com/14zFaWy.png)

Select `BugQuery` from `BugQuery Tools`,  and click `Next >`.

![Imgur](http://i.imgur.com/vRFxnV7.png)

Accept the license, and click `Finish`.

![Imgur](http://i.imgur.com/VQIV8tM.png)

If you get a security warning click `OK`.

![Imgur](http://i.imgur.com/8WARtYw.png)

The plugin will now install.

![Imgur](http://i.imgur.com/fOLPfMm.png)

When the installation is complete, click `Yes` to restart the program and use the plugin.

![Imgur](http://i.imgur.com/d1UL7ny.png)


### Hacky way:
Download [https://github.com/TechnionYP5777/Bugquery/blob/master/BugQueryServerSide/src/main/resources/static/feature/plugins/com.bugquery.plugin_0.5.0.jar](https://github.com/TechnionYP5777/Bugquery/blob/master/BugQueryServerSide/src/main/resources/static/feature/plugins/com.bugquery.plugin_0.5.0.jar) and put it in your Eclipse directory, in the `dropins` folder.
