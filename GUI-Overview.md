The Graphical User Interface (GUI) comprises 7 components: [menubar](#menubar), [toolbar](#toolbar), [orthographic widget](#orthographic-widget), [perspective widget](#perspective-widget), [interactive panel](#interactive-panel), [statusbar](#statusbar), and [console](#console).

![GUI Overview](http://cs.unc.edu/~freeman/DDAD/media/gui-overview.png)

##### Menubar

The menubar comprises 3 high-level menus: File, Edit, and Help. It exists primarily as a scaffold for future functionality.

The File menu is currently empty but has an open [issue](https://github.com/unc-compgeom/DDAD/issues/6) to implement saving and loading of files. To do this, we need a mechanism for serializing and deserializing the scene, which is a major undertaking.

The Edit menu contains one element, Preferences (there are issues to add [duplicating]() and [copy/paste]().) Clicking Preferences will open a dialog which is split into 3 major panels. On the left is a list of subsections. The list currently contains only Grid Settings. On the right is a detailed view of the selected subsection. This detail view is parameterized by the list on the left. Finally, the bottom contains 4 buttons: Default, Cancel, Apply, and Ok. The most interesting of these is Default, which requires the application to somehow define defaults.

Settings & Defaults bring up the notion of a configuration file (e.g. .ini.) While currently there are not many settings, the dialog sets forth a framework into which developers can add new configurations settings.

The Help menu contains two simple elements. The first is a link to the user manual (this wiki). The second is an About dialog that provides information about the program version and a link to the project webpage.

##### Toolbar

The toolbar comprises 4 elements: 3 buttons to control input mode (Select, Translate, and Rotate), and 1 button to toggle [[snapping to grid|integer-grid-and-snapping]]. 

The three input mode buttons are mutually exclusive with one another and with the creation buttons in the [interactive panel](#interactive-panel). The select mode is initially activated and allows the user to [[pick|picking]] one object at a time via left-clicking in the [orthographic](#orthographic-widget) and [perspective](#perspective-widget) views. See [this](https://github.com/unc-compgeom/DDAD/issues/8) issue for plans to allow for multiple-object selection. [Translate](https://github.com/unc-compgeom/DDAD/issues/10) and [rotate](https://github.com/unc-compgeom/DDAD/issues/9) modes are also slated for future development.

##### Orthographic Widget

The orthographic widget allows users to precisely create and manipulate objects against the backdrop of an integer grid. The integer grid has minor and major grid lines. Minor lines are drawn in a lighter color. Major lines occur after a certain number of minor lines - the default is 8. 

Users are able to zoom in and out and pan around the grid. As the user zooms out, the grid adapts so that the lines are not drawn too close together. At the highest zoom level, minor lines are drawn 1 unit apart. After the user zooms out a ways, the grid adapts to draw minor lines 8 units apart. After more zooming, the grid adapts to draw minor lines 64 units apart, and so on.

##### Perspective Widget

The perspective widget allows the user to control a 3D perspective camera that renders the current scene. Users may change the camera's orientation and move forward, backward, laterally, up, and down.

##### Interactive Panel

The interactive panel comprises three tabs: Create, Modify, and Compute.

The create tab is open by default. It initially has only a gallery of geometric objects. The buttons in the gallery are mutually exclusive with one another and with the input mode buttons in the [toolbar](#toolbar). Once the user selects one of the geometric objects, an additional "Creation Method" panel will appear with additional options. The options are parameterized by the selected object type; often these methods will overlap (e.g. clicking inside the orthographic view to create a point set or polyline), but may be unique (e.g. a polytope may have a user-defined length, width, and height). Each method will be listed in a dropdown menu at the top of the panel. As the user changes between methods, method-specific controls will appear below the dropdown. For example, when "Click" is selected, explanatory text appears; if you change the selection to "File," then the explanatory text will be replaced with a file chooser and "Generate" button.

The modify tab is meant to let the user choose the "selection granularity," or the level at which operations are applied. For example, a polytope is composed of vertices, edges, and faces. Each of these, along with the whole polytope, are selectable levels of granularity. When "edges" is selected, picking operations will choose from only the object's edges, when "vertices" is selected, picking operations will choose from only the object's vertices, and so on. Most of this functionality is not yet implemented, see [this](https://github.com/unc-compgeom/DDAD/issues/7) issue for more information.

The compute tab is composed of the name of the selected object and a drop down menu of applicable algorithms. The dropdown of algorithms follows the same logic as the creation method dropdown, meaning that as you change your selection relevant parameters will appear below. Once the user is with the algorithm selection and any parameters, they would like to execute the algorithm. For this, we provide a set of media controls. In particular, they may click the "Run" button which will begin algorithm execution. Once the algorithm is running, editing controls will be disabled.

##### Statusbar

The statusbar provides a way of sending messages to the user, depending on application context. For example, when the user is creating a polyline, the application cycles through 2 different states. First, the user needs to click in the orthographic view to position the initial vertex, so we might simply display: "Left-click in the orthographic view to place first vertex." Second, the user can either place additional vertices in the same fashion, or terminate the polyline by right-clicking; the status bar should be updated to reflect the user's options: "Left-click again to add more vertices, or right-click to terminate polyline." Finally, after the user right-clicks to terminate, we transition back to creating a new polyline, so the message should update as well.

The main window defines a slot for updating the statusbar message (`void onUpdateStatusBarMsg(const QString& status)`). To trigger the handler from another QObject, you must ensure that the instance is connected to the main window, then emit an appropriate signal. For more information, see Qt's documentation on [signals and slots](http://qt-project.org/doc/qt-4.8/signalsandslots.html) and [QStatusBar](http://qt-project.org/doc/qt-4.8/qstatusbar.html).

##### Console

The console is designed to provide non-developers with useful information in case they experience unexpected (but non-terminal) behavior. By logging to the console, developers can ask these users to inspect the console to understand the application behavior. The console is not meant as a replacement of the IDE console. By default, the console is hidden from view, but may be expanded at any time.