This document outlines all the logging capabilities we plan to implement in the PEERBots app. 
Each logging type is named keeping in mind the intent of the user and are broken down into two categories - **Authoring** and **Teleoperation**.
#### Authoring
- [create](#create)
   - createButton
   - createPalette
- [copy](#copy)
   - copyButton
- [delete](#delete) 
   - deleteButton
   - deletePalette 
- [export](#export) 
   - exportPalette
- [hide](#hide)
   - hidePalette
- [import](#import)
   - importPalette
- [modify](#modify)
   - modifyButton
   - modifyGazeX
   - modifyGazeY
   - modifyPaletteTitle
   - modifyPitch
   - modifyRate
   - modifySpeed
   - modifyVolume
- [revert](#revert)
   - revertButton
- [share](#share)
   - sharePalette
- [show](#show)
   - showAllPalettes

#### **Teleoperation**
- [end](#end)
   - endConnection
   - endLog
- [initialize](#initialize)
   - initializeConnection
   - initializeLog
- [move](#move)
   - *moveRobot*
   - blinkRobot
- [rotate](#rotate)
   - *rotateCounterClockwise*
   - *rotateClockwise*
- [select](#select)
   - talkButton
   - talkQuick
   - updateTTS
   - checkLocalTTS
   - uncheckLocalTTS
- [change](#change)
   - changeConnection
   - changePalette
   - changeVoice
- [switchTo](#switchTo) 
   - switchToFace
   - switchToController

Additionally, all logs will contain the following attributes:
#### *date*
Specifies the local date. 
```json
{
        "date": "The current date (yyyy-mm-dd)"
}
```
Example :
```json
{
        "date": "2021-07-01"
}
```
#### *time*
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

# Authoring
create, copy, delete, export, hide, import, modify, revert, share, show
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
This event occurs when the user copies a button in a palette.
```json
{
	"logType": "copyButton",
        "palette": "The name of the current palette",
	"title": "Name of the copied button.",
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
	"logType": "copyButton",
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
## export
### exportPalette
This event occurs when the user exports a palette.
```json
{
	"logType": "exportPalette",
	"palette": "The title of the palette to be exported."
}
```
Example : 
```json
{
	"logType": "exportPalette",
	"palette": "Colors"
}
```
## hide
### hidePalette
This event occurs when the user hides a palette.
```json
{
	"logType": "hidePalette",
	"palette": "The title of the palette to be hidden."
}
```
Example : 
```json
{
	"logType": "hidePalette",
	"palette": "Colors"
}
```
## import
### importPalette
This event occurs when the user imports a palette through a .csv file.
```json
{
	"logType": "importPalette",
	"palette": "The title of the imported palette.",
	"buttons": [{
		"title": "Name of the deleted button.",
		"color": "The background color of the robot face.",
		"emotion": "Emotion displayed by the robot face.",
		"speech": "The text that is converted to audio as output.",
		"goal": "The main goal of the communication.",
		"subgoal": "The sub-goal of the communication.",
		"proficiency": "The proficiency type of communication."
	}, {
		"title": "Name of the deleted button.",
		"color": "The background color of the robot face.",
		"emotion": "Emotion displayed by the robot face.",
		"speech": "The text that is converted to audio as output.",
		"goal": "The main goal of the communication.",
		"subgoal": "The sub-goal of the communication.",
		"proficiency": "The proficiency type of communication."
	}]
}
```
Example : 
```json
{
	"logType": "importPalette",
	"palette": "Colors 2"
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
### modifyGazeX
This event occurs when the user modifies the horizontal gaze of the robot's eyes.
```json
{
    	"logType": "modifyGazeX",
    	"previousValue": "The previous horizontal gaze value.",
    	"newValue": "The updated horizontal gaze value.",
    	"attributeChanged": "GazeX"
}
```
Example:
```json
{
	"logType": "modifyGazeX",
	"previousValue": -45,
	"newValue": 45,
	"attributeChanged": "GazeX"
}
```
### modifyGazeY
This event occurs when the user modifies the vertical gaze of the robot's eyes.
```json
{
    	"logType": "modifyGazeY",
    	"previousValue": "The previous vertical gaze value.",
    	"newValue": "The updated vertical gaze value.",
    	"attributeChanged": "GazeY"
}
```
Example:
```json
{
	"logType": "modifyGazeY",
	"previousValue": -35,
	"newValue": 15,
	"attributeChanged": "GazeY"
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
### modifyPitch
This event occurs when the user modifies the pitch of the robot's voice.
```json
{
    	"logType": "modifyPitch",
    	"previousValue": "The previous pitch value",
    	"newValue": "The updated pitch value",
    	"attributeChanged": "Pitch"
}
```
Example:
```json
{
	"logType": "modifyPitch",
	"previousValue": 0.1,
	"newValue": 2,
	"attributeChanged": "Pitch"
}
```
### modifyRate
This event occurs when the user modifies the speed/rate of the robot's voice.
```json
{
    	"logType": "modifyRate",
    	"previousValue": "The previous rate value",
    	"newValue": "The updated rate value",
    	"attributeChanged": "Rate"
}
```
Example:
```json
{
	"logType": "modifyRate",
	"previousValue": 0.1,
	"newValue": 3,
	"attributeChanged": "Rate"
}
```
### modifySpeed
This event occurs when the user modifies the speed of the robot.
```json
{
    	"logType": "modifySpeed",
    	"previousValue": "The previous speed.",
    	"newValue": "The updated speed.",
    	"attributeChanged": "Speed"
}
```
Example:
```json
{
	"logType": "modifyVolume",
	"previousValue": 0.1,
	"newValue": 3,
	"attributeChanged": "Volume"
}
```
### modifyVolume
This event occurs when the user modifies the volume of the robot's voice.
```json
{
    	"logType": "modifyVolume",
    	"previousValue": "The previous volume.",
    	"newValue": "The updated volume.",
    	"attributeChanged": "Volume"
}
```
Example:
```json
{
	"logType": "modifyVolume",
	"previousValue": 0.1,
	"newValue": 3,
	"attributeChanged": "Volume"
}
```
## revert
### revertButton
This event occurs when the user reverts a deleted button from a palette.
```json
{
	"logType": "revertButton",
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
	"logType": "revertButton",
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
## share
### sharePalette
This event occurs when the user shares a palette.
```json
{
	"logType": "sharePalette",
	"palette": "The title of the shared palette."
}
```
Example : 
```json
{
	"logType": "sharePalette",
	"palette": "First Meeting-PEERbot Palette"
}
```
## show
### showPalette
This event occurs when the user displays hidden palette.
```json
{
	"logType": "showPalette",
	"palette": ["The title of the previously hidden palette/s."]
}
```
Example : 
```json
{
	"logType": "showPalette",
	"palette": ["Colors", "Funny Robot Jokes"]
}
```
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
This event occurs when the user decides to stop the logging of data.
```json
{
	"logType": "endLog",
}
```
Example : 
```json
{
	"logType": "endLog",
}
```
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
This event occurs when the use switched the Data Log on.
```json
{
	"logType": "initialiseLog",
        "palette": "The current palette.",
	"volume": "The volume of the robot.",
        "rate": "The rate of the robot.",
        "pitch": "The pitch of the robot.",
        "gazeY": "The vertical gaze of the robot.",
        "gazeX": "The horizontal gaze of the robot.",
        "speed": "The speed of the robot.",
        "connectionType": "The network interface used.",
        "connectionData": "Details of the connection specific to the network type.",
        "currentVoice": "The voice the robot face is currently using.",
        "localTTS": "The current value of the local text to speech configuration"
}
```
Example : 
```json
{
	"logType": "initialiseLog",
        "palette": "Colors",
	"volume": 0.5,
        "rate": 1,
        "pitch": 1,
        "gazeY": 15,
        "gazeX": 0,
        "speed": 2,
        "connectionType": "None",
        "connectionData": "null",
        "currentVoice": "Alex",
        "localTTS": 1
}
```
## move
### moveRobot
This event occurs when the user changes the robots position.
## rotate
### rotateCounterClockwise
This event occurs when the user rotates the robot counter clockwise.
### rotateClockwise
This event occurs when the user rotates the robot clockwise.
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
### selectSendBlink
This event occurs when the users wants to make the robot face blink.
```json
{
	"logType": "selectSendBlink"
}
```
Example : 
```json
{
	"logType": "selectSendBlink"
}
```
### selectSwitchToFace
This event occurs when the users switches from control to robot face on their device.
```json
{
	"logType": "selectSwitchToFace"
}
```
Example : 
```json
{
	"logType": "selectSwitchToFace"
}
```
### selectUpdateTTS
This event occurs when the user updates the Text-To-Speech configuration in the Speech Panel.
```json
{
	"logType": "selectUpdateTTS",
        "LocalTTS" : "If Local Text-To-Speech is selected. (True/False)"
}
```
Example : 
```json
{
	"logType": "selectUpdateTTS",
        "LocalTTS" : "True"
}
```
## switch
### switchSendMode 
This event occurs when the user changes the connection mode of the robot.
```json
{
	"logType": "switchSendMode",
	"previousValue": "The previous send mode selected.",
	"newValue": "The new send mode the user switched to."
}
```
Example : 
```json
{
	"logType": "switchSendMode",
	"previousValue": "HTTP",
	"newValue": "Agora"
}
```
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


