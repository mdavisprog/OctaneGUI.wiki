# CheckBox
A CheckBox control consists of an opaque button along with a label. They can have up to three different states: None, Intermediate, Checked. The default behavior is to only allow a None and Checked state but can be configured to have an Intermediate state setting its TriState setting to true. 

## Functions
|Name|Description|
|---|---|
|SetWindow|This function is defined to be virtual as some controls may need to perform additional logic when the owning window has changed.<br><br>InWindowThe new owning Window object for this control. |
|OnPaint|This is called for all controls of a given Window when a repaint request is issued. This can come from another control or from outside the library such as an event fired from the frontend.<br><br>BrushThe object to add painting commands to. |
|Update|Notifies the control that it's layout is complete within a given container. |
|OnLoad|A Window may have its controls defined within a JSON stream. The Window will parse the stream into a hierarchy of JSON objects and is passed to each control to give them an opportunity to load any properties that define the control. The stream can come from a list of places such as a disk, memory, or network stream.<br><br>RootThe Json object containing the properties to load for this control. |
|OnSave|This may be called from any number of places which may wish to get information about controls. This JSON object can then be used to serialize the information to disk or be displayed in some other output device.<br><br>RootThe Json object to write properties of this control into. |
