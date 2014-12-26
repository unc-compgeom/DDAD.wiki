The Graphical User Interface (GUI) comprises 7 components: [menubar](#menubar), [toolbar](#toolbar), [orthographic widget](#orthographic-widget), [perspective widget](#perspective-widget), [interactive panel](#interactive-panel), [statusbar](#statusbar), and [console](#console).

![GUI Overview](http://cs.unc.edu/~freeman/DDAD/media/gui-overview.png)

##### Menubar

* 3 high level menus (File, Edit, Help)
* File 
  * currently empty but should contain Saving and Loading files
  * reason no functionality exists is due to the difficulty in deciding a general file format while the system            undergoes active development
  * area for future work (see [this](https://github.com/unc-compgeom/DDAD/issues/6) issue)
* Edit
  * contains one element: Preferences, which is split into 3 major panels
  * Left: list of subsections, which is parameterized by what’s selected
    * list currently only has one item: “Grid settings” 
  * Right: detailed view of currently selected subsection
    * content changes based on the selection made at the Left
    * eg. if "Grid settings" from the Left is selected, the user can select the minor & major grid colors
  * Bottom: buttons labeled "ok" "cancel" "apply" & "default"
    * "Default" resets any modifications made in the settings to default values
      * _todo: investigate when/where defaults are set_
    * "Apply" "Ok" & "Cancel" work as they normally would
  * while there are currently many settings, the dialog sets forth a framework into which developers can add new configurations settings
  * Settings & Defaults bring up the notion of a configuration file (eg.  .ini)
    * _todo: elaborate on this_
  * should also contain "Copy/Paste/Duplicate" -> currently not implemented
* Help
  * contains 2 elements
    * link to user manual
    * "About" dialog
      * provides information about the program & links to the project webpage

##### Toolbar

* consists of 4 elements 
  * 3 buttons control input mode (Select, Translate, Rotate)
    * these buttons are mutually exclusive
    * clicking on any of these buttons “unchecks” any creation buttons that may have been selected
    * "Select" mode currently works in a mutually exclusive fashion
    * when in this mode, the user can only select one object in the scene b/c if the user could select multiple objects,  the # of states the program can be in increases 
    * e.g. the "algorithms" menu in the "compute" tab would need to be filtered by algorithms that are applicable to combinations of different object types; however, some algorithms would make sense (e.g. taking the convex hull would work for any combination of objects)
    * having multiple objects selected at the same time is a new area of exploration
    * if you have multiple objects selected, then the "Modify" tab also has to be reconfigured re: selection granularity
    * in most CAD systems, you can hold SHIFT or CTRL to select more objects or hold ALT to remove objects from selection
  * "Translate" and "Rotate" are planned features
* 4th button concerns whether or not the user snapped to the integer grid in the orthographic widget

##### Orthographic Widget

(grid)

##### Perspective Widget

(3D rendering w/ camera)

##### Interactive Panel

* "Create" tab 
  * open by default 
  * subdivided into (1) gallery of objects & (2) a “creation method” panel
  * allows user to select from gallery of geometric objects
  * “creation method” panel - parameterized by the selected object type(s)
  * each object can be created in different ways; these ways can overlap (eg. click inside the orthographic view to create either a point set or a polyline)
  * however, some creation methods are unique to a particular object type (eg. a polytope might have a user-controlled length, width, and height)
  * initially nonexistent because no geometric objects are selected to be made (user is placed in “select” mode by default)
  * when the user clicks on a particular geometric object, this panel appears and each possible creation method will be listed in a drop down menu 
  * as the user changes the selection in the drop down menu, additional relevant GUI elements will appear; these elements are contingent upon the selected drop down component
  * eg. suppose “click in orthographic” is selected in the drop down menu, then explanatory text appears; if you change the selection to “from file,” then the explanatory text will be replaced w/ a file chooser and “generate” button
  * buttons are mutually exclusive to each other (eg. can’t create a polyline & a polytope concurrently)
  * buttons are also mutually exclusive to buttons on the toolbar (eg. “select”, “translate”, “rotate”) 
* “Modify” tab
  * currently empty
  * idea is that the user can choose “selection granularity” (eg. a polytope is composed of faces, edges, & vertices; the user should be able to select the polytope as a whole OR, once the polytope is selected, choose to select its components)
  * ^only featured currently planned for this tab
  * will only have one element inside it: the name of the currently selected object w/ a “+” sign that can expand into a “component tree”
* Compute tab
  * composed of (1) the name of the selected object & (2) a drop down menu of potentially executable algorithms for the selection
  * Idea— the list of algorithms will follow the same protocol that the drop down menu from the “Create” tab follows (eg. parameters or predicates are contingent upon the selected algorithm)
  * once the user is satisfied w/ the algorithm selection & any parameters, they would like to execute the algorithm 
  * for this, we provide a set of media controls; in particular, they can click on the “Run” button, which will begin algorithm execution 
  * Alternative: user input is disabled when the algorithm is running — provide a list of buttons, click the button, then program runs into a state such that user can’t do anything until the algorithm is finished running (no modifying, etc.)

##### Statusbar

The statusbar provides a way of sending messages to the user, depending on application context. For example, when the user is creating a polyline, the application cycles through 2 different states. First, the user needs to click in the orthographic view to position the initial vertex, so we might simply display: "Left-click in the orthographic view to place first vertex." Second, the user can either place additional vertices in the same fashion, or terminate the polyline by right-clicking; the status bar should be updated to reflect the user's options: "Left-click again to add more vertices, or right-click to terminate polyline." Finally, after the user right-clicks to terminate, we transition back to creating a new polyline, so the message should update as well.

The main window defines a slot for updating the statusbar message (`void onUpdateStatusBarMsg(const QString& status)`). To trigger the handler from another QObject, you must ensure that the instance is connected to the main window, then emit an appropriate signal. For more information, see Qt's documentation on [signals and slots](http://qt-project.org/doc/qt-4.8/signalsandslots.html) and [QStatusBar](http://qt-project.org/doc/qt-4.8/qstatusbar.html).

TODO: add figures

##### Console

The console is designed to provide non-developers with useful information in case they experience unexpected (but non-terminal) behavior. By logging to the console, developers can ask these users to inspect the console to understand the application behavior. The console is not meant as a replacement of the IDE console. By default, the console is hidden from view, but may be expanded at any time.
