## Simple Guide to current UI layout
![CircuiTikz UI Layout](https://github.com/Bellafaire/CircuiTikZ-Tool/blob/master/Images%20for%20wiki/Screenshot_1.png?raw=true)
The layout of the UI in the pre-releases is somewhat bare for the moment and is intended to be as functional as possible for the time being. The above image shows each of the menu elements that can be used to build schematics in the CircuiTikz tool. 

**Tool Selector** - allows user to select from available tools and components to place into the schematic window

**Component String Field** - displays the CircuiTikz parameters used in the latex source output. This is where the user can customize the display of the components placed in the schematic window. Parameters added here will only be reflected in the compiled LaTeX document

**Component Label Field** - Allows user to label components as they see fit, purely used inside the CircuiTikz tool and is intended to help users keep their components organized in the components window. 

**Components List Box** - Shows all components that are placed on the schematic window. From this box the user can select and delete any components placed down. 

**Latex display options** - allows user to change display options that can be applied to the entire schematic in the LaTeX output. More will be added soon. 

**Latex String Textbox** - Final output of the program to be copied into a LaTeX document. 

## Schematic Window Controls
Left click - places components (path and non-path) 

center click - pans the window

scroll wheel - zooms in/out

right click - opens property pane (as of pre-release-0.0.6)

## Placing Components
Components can be placed by first selecting the component from the tool selector drop-down

![](https://github.com/Bellafaire/CircuiTikZ-Tool/blob/master/Images%20for%20wiki/Screenshot_2.png?raw=true)

There are two primary types of components in CircuiTikz, namely path and non-path components. Path components are components with a start and end point, whereas non-path components have only a single position. Resistors, Capacitors, Inductors, Voltage Sources, and Diodes (among others) fall into the path component category. 

To place a path component a user must select it from the tool selector then click on the starting position and hold the mouse until they've dragged the path to the end position. Once the user releases the click the component is placed. 

![](https://github.com/Bellafaire/CircuiTikZ-Tool/blob/master/Images%20for%20wiki/Screenshot_4.png?raw=true)
 
Path components will be displayed as a line with a single text label in the center of it, this label can be changed with the "component label" field when the component is selected. To select the component use the "Component" list box, this will update the component label and component string fields with the component's values. These strings can be customized by the user to suit their own needs. 

![](https://github.com/Bellafaire/CircuiTikZ-Tool/blob/master/Images%20for%20wiki/Screenshot_6.png?raw=true)

Updating a component's label will also update it's label in the schematic window, this can be used to more easily identify the component in the components list box or just stay organized. Changing the "Component String" as seen above changes the resistor to display as "R_1" (R with a subscript 1) in CircuiTikz. 

### Deleting Components
To delete a component select the component in the components list box and press the delete key while the item is selected. this will delete the component from the schematic window. Please note, there is currently no undo functionality at the moment and any components deleted are gone for good. 

**note** as of pre-release-0.0.6 right clicking a component will bring up a property pane which has the option to delete a component without selecting it from the component list on the right.

### Saving and Opening Schematics
As of pre-release 0.0.5 schematics can be saved and opened using the "file" menu in the upper left. Using the file chooser will allow the program to save the schematic to a given location or open a flie from any location. 