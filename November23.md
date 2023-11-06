# November 2023

* [Application](#Application)
    * [System Info](#System-Info)
* [Canvas](#Canvas)
* [Combo Box](#Combo-Box)
* [Control](#Control)
    * [Context Menu](#Context-Menu)
* [Mouse](#Mouse)
* [Library](#Library)
* [Network](#Network)
* [Scripts](#Scripts)
* [Syntax](#Syntax)
* [Tools](#Tools)
    * [Commands](#Commands)
    * [Mouse](#Tools-Mouse)
* [Unit Tests](#Unit-Tests)

Here is a list of updates for November 2023 which includes updates since March 2023. A new control Canvas has been introduced which allows for controls to be painted in an infinite scrollable area which the user can pan using the mouse. For a full list of updates, please refer to the [commit](https://github.com/mdavisprog/OctaneGUI/tree/26e99ee38dd86dbf05adc3b42a56509142a1aeaf) history.

## Application
Member variables wrapped in the TOOLS condition have been moved to always be compiled. This caused issues with other projects using OctaneGUI and using a version of the library which was compiled with TOOLS enabled while the user project did not define this flag. This change helps keep clashes between these configurations.

The initialization process has been updated to print any error message associated with loading the Json stream.

### System Info


## Canvas
The Canvas control has been introduced to allow for painting controls in an infinite scrollable area. The user can pan the Canvas control using the mouse.

## Combo Box
The ComboBox control has added a SetExpandCB function to prevent clashes with the parent's SetExpand function.

## Control
A virtual OnRemoved function has been added to notify the control when it has been removed from a Container, which is passed as an argument to the function.

Callbacks OnFocused and OnUnfocused have been moved from CustomControl to Control. This allows objects to register these callbacks for all controls.

### Context Menu
Controls now support implementing a context menu. This is done by setting a callback through the SetOnCreateContextMenu function. The callback will pass the control and a menu object for the callback to populate to display. The context menu is opened through the right mouse button.

## Library
An OctaneGUIConfig.cmake has been introduced to allow for including this library as a package for other projects.

## Mouse
Added None mouse cursor type. This can be used to hide the mouse cursor.

## Network
A Network object has been introduced. Nothing has been implemented yet, but will be expanded in the future.

## Scripts
The VSVars.bat file has been updated to detect Visual Studio 2022 Community Edition.

## Syntax
Rules object has been added to define highlighting rules for specific languages. This update includes rules for C++ and Json. The Highlighter object has been updated to hold a reference to the rules to determine how the text should be highlighted.

## Tools
All tools windows ID have been updated to prepend '__TOOLS__' to the string. This will help prevent any name collisions with user defined windows.

### Commands
A new Commands object has been introduced. This object holds a list of commands with a callback, and can be invoked through the command palette. This makes it easy for user projects to register their own custom commands.

### Mouse {#Tools-Mouse}
A new Mouse window has been added. This window displays the current window the mouse is interacting with, the hovered control, the focused control, and the mouse position. To properly support displaying this information, hooks were added to the Application object for mouse events.

## Unit Tests
The following test suites have been updated:

* Button
* CheckBox
* ListBox
* RadioButton
* Scrollable
* Splitter
* Text
* TextInput
