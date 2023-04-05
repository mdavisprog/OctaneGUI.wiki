# Image
An Image is displayed through a loaded Texture object. The texture set can be a standalone texture, or UV coordinates can be defined to only show part of a texture. The tint of the image can also be set to change the color. 

## Functions
|Name|Description|
|---|---|
|OnPaint|This is called for all controls of a given Window when a repaint request is issued. This can come from another control or from outside the library such as an event fired from the frontend.<br><br>BrushThe object to add painting commands to. |
|OnLoad|A Window may have its controls defined within a JSON stream. The Window will parse the stream into a hierarchy of JSON objects and is passed to each control to give them an opportunity to load any properties that define the control. The stream can come from a list of places such as a disk, memory, or network stream.<br><br>RootThe Json object containing the properties to load for this control. |
|OnSave|This may be called from any number of places which may wish to get information about controls. This JSON object can then be used to serialize the information to disk or be displayed in some other output device.<br><br>RootThe Json object to write properties of this control into. |
