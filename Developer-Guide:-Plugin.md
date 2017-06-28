This guide assumes you meet the requirements described in [[our developer guide|Developer Guide]], and that you followed the setup instructions that appear there.

## Plugin content
### Metadata
Plugin projects in Eclipse define their extension points and dependencies in a file called `plugin.xml`, which, in our case is located in `BugQueryPlugin/plugin.xml`. This file also defines the ID and version of the plugin.
### Extracting traces
After a program crashes we want to take its output and forward it to dispatch. We can gather the trace using these methods:
* From a button above the console, a behavior that's defined in the `com.bugquery.console` package. 
### Marker factory
### Dispatch

