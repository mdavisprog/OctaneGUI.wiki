# November 2022

* [Code Base](#Code-Base)
* [Combo Box](#Combo-Box)
* [Control](#Control)
* [File Dialog](#File-Dialog)
* [List Box](#List-Box)
* [Scroll Bar](#Scroll-Bar)
* [Splitter](#Splitter)
* [Table](#Table)
* [Tools](#Tools)
    * [Profile Viewer](#Profile-Viewer)
* [Window](#Window)
* [Unit Tests](#Unit-Tests)

[[Images/November22/Splitter_Fit.png]]

Here is the list of updates for the month of November. Major improvements include changes to the Splitter and Table controls. The Splitter control now allows for more than two containers. The Table control now uses the Splitter control for its header and allowing for each column to be resizable. For a full list of updates, please refer to the [commit](https://github.com/mdavisprog/OctaneGUI/commits/6eefb96db9a51b067bf612f7a757889f3f12c50c) history. Thanks to [Waqar144](https://github.com/Waqar144) for providing additional support.

## Code Base
The project is now compiled with the max warning levels and all warnings are now treated as errors. This is an effort to attempt to catch errors at compile time. The compilers that the code base has been tested against are MSVC, AppleClang, and GCC.

## Combo Box

[[Images/November22/ComboBox_Resize_Before.png]] [[Images/November22/ComboBox_Resize_After.png]]

The minimum drop down size has been fixed to take into account scroll bar buttons if they are visible.

## Control
The Control class now has the ability to forward mouse events to its parent if SetForwardMouseEvents is true. This is useful for containers which may wish to handle mouse events, but not have to provide a custom Control class in order to achieve this.

## File Dialog

[[Images/November22/FileDialog_FileList.png]]

The file list in the File Dialog has been converted to be a table. This will allow for showing additional information about files such as type and file size, similar to how files are displayed in Window's Explorer or Mac's Finder.

## List Box

[[Images/November22/ListBox_MultiSelect.gif]]

Support for multi-selection. When enabled, multiple items can be selected while the control key is pressed. A new property 'MultiSelect' has been introduced to toggle this behavior. The Overview application has been updated to allow toggling this feature to test out the behavior.

## Scroll Bar

[[Images/November22/ScrollBar_Before.gif]] [[Images/November22/ScrollBar_After.gif]]

Scroll bar movement has been fixed to now follow the mouse position. Previously, the scroll bar position was updated with the delta mouse movement, which would de-synchronize the the engagement point of the mouse with the scroll bar. With these changes, the scroll bar movement and mouse are now synchronized.

## Splitter

[[Images/November22/Splitter_MultiSplit.gif]]

The Splitter control has been updated to now support any number of containers. A new property 'Fit' has been added that will attempt to evenly fit all splitters within the full size of the container.

## Table

[[Images/November22/Table_Overview.png]]

The Table control has been refactored to now use a Splitter control to allow for adjustable column sizes. A new property 'RowSelectable' has been introduced to allow for an entire row to be selected.

## Tools
Some improvements have been made to the tools interface.

### Profile Viewer
Moved allocation of this control to the Tools interface and deprecated the static allocation.

## Tree
The tree control has been fixed to now use the font height and potential icon width as the child offset. Previously, this value relied on the size of the container, but this required an initial layout to occur. Trees that are initialized with data at container initialization would not use the correct values for the offset.

[[Images/November22/Tree_Offset_Before.png]] [[Images/November22/Tree_Offset_After.png]]

## Window

[[Images/November22/Window_Focus.gif]]

Custom title bars now support showing the focused state of the window. New theme properties Window_Focused and Window_Title_Focused have been introduced to set the background and text color when the window is focused.

## Unit Tests
The following test suites have been added/updated:

* ListBox
* Splitter
* Table
