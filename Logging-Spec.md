# Global Attributes
All logs will contain the following attributes:
- *time*\
Specifies the time the user performs an event.
```json
{
        "time": "The time the event occurred (local)"
}
```
Example :
```json
{
        "time": "07:51:03 EST"
}
```
# Categorisation
Log types are derived from the following functionalities
- Authoring 
- Teleoperation
# Authoring
create, copy, delete, export, hide, import, modify, revert, show
## create
### createButton
This event occurs when the user creates a new button in an existing palette.
```json
{
	"logType": "createButton",
	"palette": "The title of the palette the button was created in."
}
```
Example : 
```json
{
	"logType": "createButton",
	"palette": "OldMacDonald-Yoga-PEERbot Palette"
}
```
### createPalette
This event occurs when the user creates a new palette.
```json
{
	"logType": "createPalette",
	"palette": "The title of the new palette."
}
```
Example : 
```json
{
	"logType": "createPalette",
	"palette": "Palette 6"
}
```
## copy
### copyButton
## delete
### deleteButton
This event occurs when the user deletes a button from a palette.
```json
{
	"logType": "deleteButton",
        "palette": "The name of the current palette",
	"title": "Name of the deleted button.",
	"color": "The background color of the robot face.",
	"emotion": "Emotion displayed by the robot face.",
	"speech": "The text that is converted to audio as output.",
	"goal": "The main goal of the communication.",
	"subgoal": "The sub-goal of the communication.",
	"proficiency": "The proficiency type of communication."
}
```
Example : 
```json
{
	"logType": "deleteButton",
        "palette": "Colors",
	"title": "Blue",
	"color": "Blue",
	"emotion": "Neutral",
	"speech": "Blue",
	"goal": "Social",
	"subgoal": "None",
	"proficiency": "Demonstrating"
}
```
### deletePalette
This event occurs when the user deletes a palette.
```json
{
	"logType": "deletePalette",
	"palette": "The title of the deleted palette."
}
```
Example : 
```json
{
	"logType": "deletePalette",
	"palette": "Colors"
}
```
## modify
### modifyButton
This event occurs when the user modifies any attribute of a button in an existing palette.
```json
{
    	"logType": "modifyButton",
        "palette" : "Name of the palette the button is in.",
    	"previousValue": "The previous content of the modified button.",
    	"newValue": "The updated content of the modified button.",
    	"attributeChanged": "The attribute of the button which was changed."
}
```
Example:
```json
{
	"logType": "modifyButton",
        "palette" : "Funny Robot Jokes",
	"previousValue": "Communication",
	"newValue": "Emotional",
	"attributeChanged": "Goal"
}
```
### modifyPaletteTitle
This event occurs when the user modifies the title of an existing palette.
```json
{
    	"logType": "modifyPaletteTitle",
    	"previousValue": "The previous name of the palette.",
    	"newValue": "The updated title of the palette.",
    	"attributeChanged": "Title"
}
```
Example:
```json
{
	"logType": "modifyPaletteTitle",
	"previousValue": "Funny Robot Jokes",
	"newValue": "Happy Robot Jokes",
	"attributeChanged": "Title"
}
```
## export
### exportPalette
## hide
### hidePalette
## import
### importPalette
## revert
### revertButton
## show
### showPalette
# Teleoperation
end, initialise, move, rotate, select, switch
## end
### endConnection
This event occurs when the face and the control of the robot is disconnected.
```json
{
	"logType": "endConnection",
	"connectionType": "The network interface used.",
        "connectionData": "Details of the connection specific to the network type."
}
```
Example : 
```json
{
	"logType": "endConnection",
	"connectionType": "AGORA",
	"connectionData": {
		"roomName": "Testing Room"
	}
}
```
### endLog
## initialise
### initialiseConnection
This event occurs when the face and the control of the robot is connected.
```json
{
	"logType": "initialiseConnection",
	"connectionType": "The network interface used.",
        "connectionData": "Details of the connection specific to the network type."
}
```
Example : 
```json
{
	"logType": "initialiseConnection",
	"connectionType": "AGORA",
	"connectionData": {
		"roomName": "Testing Room"
	}
}
```
### initialiseLog
## move
### moveRobot
## rotate
### rotateLeft
### rotateRIght
## select
### selectButton
This event occurs when the user selects a button from a palette.
```json
{
	"logType": "selectButton",
        "palette": "The name of the current palette",
	"title": "Name of the button.",
	"color": "The background color of the robot face.",
	"emotion": "Emotion displayed by the robot face.",
	"speech": "The text that is converted to audio as output.",
	"goal": "The main goal of the communication.",
	"subgoal": "The sub-goal of the communication.",
	"proficiency": "The proficiency type of communication."
}
```
Example : 
```json
{
	"logType": "selectButton",
        "palette": "OldMacDonald-Yoga-PEERbot Palette",
	"title": "Good morning everyone",
	"color": "Light Blue",
	"emotion": "Happy",
	"speech": "Good morning everyone",
	"goal": "Communication",
	"subgoal": "Greetings",
	"proficiency": "Exposure"
}
```
### selectQuickTTS
This event occurs when the user uses the quick speech method.
```json
{
	"logType": "selectQuickTTS",
	"speech": "The text that is sent to the face to be converted to audio as output."
}
```
Example : 
```json
{
	"logType": "selectQuickTTS",
	"speech": "Good morning everyone!"
}
```
## *share*
## switch
### switchPalette
This event occurs when the user changes the button palette from the control.
```json
{
	"logType": "switchPalette",
	"previousValue": "The previous palette selected.",
	"newValue": "The new palette the user switched to."
}
```
Example : 
```json
{
	"logType": "switchPalette",
	"previousValue": "Funny Robot Jokes",
	"newValue": "Colors"
}
```
### switchVoice
This event occurs when the user changes the voice of the face from the control.
```json
{
	"logType": "switchVoice",
	"previousValue": "The previous voice selected.",
	"newValue": "The new voice the user switched to."
}
```
Example : 
```json
{
	"logType": "switchVoice",
	"previousValue": "Alex",
	"newValue": "Lekha"
}
```


List of log types to be documented.
- initialiseConnection
- initialiseLog
- *copyButton*
- createButton
- createPalette
- deleteButton
- deletePalette
- endConnection
- endLog
- *exportPalette*
- *hidePalette*
- *importPalette*
- modifyButton
- *modifyGazeX*
- *modifyGazeY*
- modifyPaletteTitle
- *modifyPitch*
- *modifyRate*
- *modifySpeed*
- *modifyVolume*
- *revertButton*
- selectButton
- *selectLocalTTS*
- selectQuickTTS
- *selectSendBlink*
- *selectSwitchToFace*
- *selectUpdateTTS*
- *sharePalette*
- *showPalette*
- *switchConnection*
- switchPalette
- switchVoice






