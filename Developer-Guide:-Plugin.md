This guide assumes you meet the requirements described in [[our developer guide|Developer Guide]], and that you followed the setup instructions that appear there.

## Plugin content
### Metadata
Plugin projects in Eclipse define their extension points and dependencies in a file called `plugin.xml`, which, in our case, is located in `BugQueryPlugin/plugin.xml`. Menus and keyboard shortcuts are also defined here, along with the ID and version of the plugin.
### Extracting traces
After a program crashes we want to take its output and forward it to dispatch. We can gather the trace using these methods:
- Using a button above the console, a behavior that's defined in the `com.bugquery.console` package. It uses the `org.eclipse.ui.console.consolePageParticipants` extension point for `ConsoleExtender.java`, which initializes an action - the button defined in `ConsoleQuery.java`.
- Using a command handler (defined in `plugin.xml` using `org.eclipse.ui.handlers` and `org.eclipse.ui.commands`). The commands we currently support, defined in `com.bugquery.actions`:
    - The `Get Trace from Clipboard` command, handled in `FromClipboard.java`. It uses the default toolkit to get the output from the system clipboard (function `fromClipboard()`), or opens up a `ClipboardDialog` in `fromClipboardDialog()`. A `ClipboardDialog`, defined in `ClipboardDialog.java` (in the `com.bugquery.stacktrace` package), is a dialog that automatically sends `ctrl+v` once the text field is in focus. The handler collects the output and sends it to `Dispatch.query(String)`.


### Marker factory
### Dispatch

