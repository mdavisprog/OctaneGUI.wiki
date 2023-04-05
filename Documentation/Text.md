# Text
Text controls displays text with a font that is either specified in the Theme object or a font that is specific to this control. The control can either be displayed as a single line or a wrap width can be set to be split into multiple lines. 

## Functions
|Name|Description|
|---|---|
|Update|Notifies the control that it's layout is complete within a given container. |
|OnPaint|This is called for all controls of a given Window when a repaint request is issued. This can come from another control or from outside the library such as an event fired from the frontend.<br><br>BrushThe object to add painting commands to. |
|OnLoad|A Window may have its controls defined within a JSON stream. The Window will parse the stream into a hierarchy of JSON objects and is passed to each control to give them an opportunity to load any properties that define the control. The stream can come from a list of places such as a disk, memory, or network stream.<br><br>RootThe Json object containing the properties to load for this control. |
|OnSave|This may be called from any number of places which may wish to get information about controls. This JSON object can then be used to serialize the information to disk or be displayed in some other output device.<br><br>RootThe Json object to write properties of this control into. |
