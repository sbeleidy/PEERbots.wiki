This document outlines all the logging capabilities we plan to implement in the PEERBots app. 
Terminology will focus on the intent of the user and the logging types are broken down into two categories - [**Authoring**](#Authoring) and [**Teleoperation**](#Teleoperation). Additionally, all logs will contain some [**global attributes**](#Global-Attributes) and hence will not be included in the documentation of each individual logging capability.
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
- [showAll](#showAll)
   - showAllPalettes

#### **Teleoperation**
- [blink](#blink)
   - blinkRobot
- [change](#change)
   - changeConnection
   - changePalette
   - changeVoice
- [end](#end)
   - endConnection
   - endLog
- [initialize](#initialize)
   - initializeConnection
   - initializeLog
- [move](#move)
   - *moveRobot*
- [rotate](#rotate)
   - *rotateCounterClockwise*
   - *rotateClockwise*
- [switchTo](#switchTo) 
   - switchToFace
   - switchToController
- [say](#say)
   - sayButton
   - sayQuick
- [toggle](#toggle)
   - toggleLocalTTS
- [update](#update)
   - updateTTS
### Global Attributes
Attributes assigned to all logging capabilities.
```json
{
        "date": "The current date (yyyy-mm-dd)",
        "time": "The time the event occurred (local)"
}
```
Example :
```json
{
        "date": "2021-07-01",
        "time": "07:51:03 EST"
}
```

## Authoring
create, copy, delete, export, hide, import, modify, revert, share, showAll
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
	"speech": "The text that is converted to audio as output.",
	"color": "The background color of the robot face.",
	"emotion": "Emotion displayed by the robot face.",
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
	"speech": "Blue",
	"color": "Blue",
	"emotion": "Neutral",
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
	"speech": "The text that is converted to audio as output.",
	"color": "The background color of the robot face.",
	"emotion": "Emotion displayed by the robot face.",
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
	"speech": "Blue",
	"color": "Blue",
	"emotion": "Neutral",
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
	"palette": "The title of the palette to be exported.",
        "buttons": [{
		"title": "Name of the first exported button.",
		"color": "The background color of the robot face.",
		"emotion": "Emotion displayed by the robot face.",
		"speech": "The text that is converted to audio as output.",
		"goal": "The main goal of the communication.",
		"subgoal": "The sub-goal of the communication.",
		"proficiency": "The proficiency type of communication."
	}, {
		"title": "Name of the following exported button.",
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
	"logType": "exportPalette",
	"palette": "Colors",
        "buttons": [{
		"title": "Light Blue",
		"color": "Light Blue",
		"emotion": "Neutral",
		"speech": "Light Blue",
		"goal": "None",
		"subgoal": "None",
		"proficiency": "None"
	}, {
		"title": "Blue",
		"color": "Blue",
		"emotion": "Neutral",
		"speech": "Blue",
		"goal": "None",
		"subgoal": "None",
		"proficiency": "None"
	}]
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
		"title": "Name of the first imported button.",
		"color": "The background color of the robot face.",
		"emotion": "Emotion displayed by the robot face.",
		"speech": "The text that is converted to audio as output.",
		"goal": "The main goal of the communication.",
		"subgoal": "The sub-goal of the communication.",
		"proficiency": "The proficiency type of communication."
	}, {
		"title": "Name of the following imported button.",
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
	"palette": "Colors 2",
        "buttons": [{
		"title": "Magenta",
		"color": "Magenta",
		"emotion": "Neutral",
		"speech": "Magenta",
		"goal": "None",
		"subgoal": "None",
		"proficiency": "None"
	}, {
		"title": "Brown",
		"color": "Brown",
		"emotion": "Neutral",
		"speech": "Brown",
		"goal": "None",
		"subgoal": "None",
		"proficiency": "None"
	}]
}
```
## modify
### modifyButton
This event occurs when the user modifies any attribute of a button in an existing palette.
```json
{
    	"logType": "modifyButton",
        "buttonID" : "Button identifier",
        "palette" : "Name of the palette the button is in.",
        "title": "Name of the modified button.",
	"attributeChanged": "The attribute of the button which was changed.",
    	"previousValue": "The previous content of the modified button.",
    	"newValue": "The updated content of the modified button."
}
```
Example:
```json
{
	"logType": "modifyButton",
        "buttonID" : "FRJ24",
        "palette" : "Funny Robot Jokes",
        "title": "He was looking for Pluto!",
        "attributeChanged": "Goal",
	"previousValue": "Communication",
	"newValue": "Emotional"
}
```
### modifyGazeX
This event occurs when the user modifies the horizontal gaze of the robot's eyes.
```json
{
    	"logType": "modifyGazeX",
    	"previousValue": "The previous horizontal gaze value.",
    	"newValue": "The updated horizontal gaze value."
}
```
Example:
```json
{
	"logType": "modifyGazeX",
	"previousValue": -45,
	"newValue": 45
}
```
### modifyGazeY
This event occurs when the user modifies the vertical gaze of the robot's eyes.
```json
{
    	"logType": "modifyGazeY",
    	"previousValue": "The previous vertical gaze value.",
    	"newValue": "The updated vertical gaze value."
}
```
Example:
```json
{
	"logType": "modifyGazeY",
	"previousValue": -35,
	"newValue": 15
}
```
### modifyPaletteTitle
This event occurs when the user modifies the title of an existing palette.
```json
{
    	"logType": "modifyPaletteTitle",
    	"previousValue": "The previous name of the palette.",
    	"newValue": "The updated title of the palette."
}
```
Example:
```json
{
	"logType": "modifyPaletteTitle",
	"previousValue": "Funny Robot Jokes",
	"newValue": "Happy Robot Jokes"
}
```
### modifyPitch
This event occurs when the user modifies the pitch of the robot's voice.
```json
{
    	"logType": "modifyPitch",
    	"previousValue": "The previous pitch value",
    	"newValue": "The updated pitch value"
}
```
Example:
```json
{
	"logType": "modifyPitch",
	"previousValue": 0.1,
	"newValue": 2
}
```
### modifyRate
This event occurs when the user modifies the speed/rate of the robot's voice.
```json
{
    	"logType": "modifyRate",
    	"previousValue": "The previous rate value",
    	"newValue": "The updated rate value"
}
```
Example:
```json
{
	"logType": "modifyRate",
	"previousValue": 0.1,
	"newValue": 3
}
```
### modifySpeed
This event occurs when the user modifies the speed of the robot.
```json
{
    	"logType": "modifySpeed",
    	"previousValue": "The previous speed.",
    	"newValue": "The updated speed."
}
```
Example:
```json
{
	"logType": "modifySpeed",
	"previousValue": 0.1,
	"newValue": 3
}
```
### modifyVolume
This event occurs when the user modifies the volume of the robot's voice.
```json
{
    	"logType": "modifyVolume",
    	"previousValue": "The previous volume.",
    	"newValue": "The updated volume."
}
```
Example:
```json
{
	"logType": "modifyVolume",
	"previousValue": 0.1,
	"newValue": 3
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
	"palette": "The title of the shared palette.",
        "buttons": [{
		"title": "Name of the shared button.",
		"color": "The background color of the robot face.",
		"emotion": "Emotion displayed by the robot face.",
		"speech": "The text that is converted to audio as output.",
		"goal": "The main goal of the communication.",
		"subgoal": "The sub-goal of the communication.",
		"proficiency": "The proficiency type of communication."
	}, {
		"title": "Name of the shared button.",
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
	"logType": "sharePalette",
	"palette": "First Meeting-PEERbot Palette",
        "buttons": [{
		"title": "Hi",
		"color": "Yellow",
		"emotion": "Happy",
		"speech": "Hi",
		"goal": "Communication",
		"subgoal": "Expressive language",
		"proficiency": "Exposure"
	}, {
		"title": "I am a baby robot",
		"color": "Pink",
		"emotion": "Surprised",
		"speech": "I am a baby robot",
		"goal": "Communication",
		"subgoal": "Expressive language",
		"proficiency": "Understanding"
	}]
}
```
## showAll
### showAllPalettes
This event occurs when the user displays hidden palette.
```json
{
	"logType": "showAllPalettes",
	"palettes": ["The title of the previously hidden palette/s."]
}
```
Example : 
```json
{
	"logType": "showAllPalettes",
	"palettes": ["Colors", "Funny Robot Jokes"]
}
```
## Teleoperation
blink, change, end, initialize, move, rotate, switchTo, say, toggle, update.
## blink
### blinkRobot
This even occurs when the user selects the send blink button in the control.
```json
{
	"logType": "blinkRobot"
}
```
Example : 
```json
{
	"logType": "blinkRobot"
}
```
## change
### changeConnection
This event occurs when the user changes the connection mode of the robot.
```json
{
	"logType": "changeConnection",
	"previousValue": "The previous send mode selected.",
	"newValue": "The new send mode the user switched to."
}
```
Example : 
```json
{
	"logType": "changeConnection",
	"previousValue": "HTTP",
	"newValue": "Agora"
}
```
### changePalette
This event occurs when the user changes the button palette from the control.
```json
{
	"logType": "changePalette",
	"previousValue": "The previous palette selected.",
	"newValue": "The new palette the user switched to."
}
```
Example : 
```json
{
	"logType": "changePalette",
	"previousValue": "Funny Robot Jokes",
	"newValue": "Colors"
}
```
### changeVoice
This event occurs when the user changes the voice of the face from the control.
```json
{
	"logType": "changeVoice",
	"previousValue": "The previous voice selected.",
	"newValue": "The new voice the user switched to."
}
```
Example : 
```json
{
	"logType": "changeVoice",
	"previousValue": "Alex",
	"newValue": "Lekha"
}
```
## toggle
### toggleLocalTTS
This event occurs when the user selects the local text-to-speech checkbox.
```json
{
	"logType": "toggleLocalTTS",
        "newValue": "The new configuration of the LocalTTS checkbox (On/Off)"
}
```
Example : 
```json
{
	"logType": "toggleLocalTTS",
        "newValue": "Off"
}
```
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
## initialize
### initializeConnection
This event occurs when the face and the control of the robot is connected.
```json
{
	"logType": "initializeConnection",
	"connectionType": "The network interface used.",
        "connectionData": "Details of the connection specific to the network type."
}
```
Example : 
```json
{
	"logType": "initializeConnection",
	"connectionType": "AGORA",
	"connectionData": {
		"roomName": "Testing Room"
	}
}
```
### initializeLog
This event occurs when the use switched the Data Log on.
```json
{
	"logType": "initializeLog",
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
        "localTTS": "The local text-to-speech checkbox configuration"
}
```
Example : 
```json
{
	"logType": "initializeLog",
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
        "localTTS": "On"
}
```
## move
### moveRobot
This event occurs when the user changes the robots position.
```json
{
	"logType": "moveRobot",
	"vector": [
		"X-Axis Value",
		"Y-Axis Value"
	]
}
```
Example : 
```json
{
	"logType": "moveRobot",
	"vector": [
		-1,
                 0
	]
}
```
## rotate
### rotateCounterClockwise
This event occurs when the user rotates the robot counter clockwise.
```json
{
	"logType": "rotateCounterClockwise",
	"degrees": "The amount of degrees the robot moved from it's original position"
}
```
Example:
```json
{
	"logType": "rotateCounterClockwise",
	"degrees": 15
}
```
### rotateClockwise
This event occurs when the user rotates the robot clockwise.
```json
{
	"logType": "rotateClockwise",
	"holdTime": "The amount of time the button was held (sec)"
}
```
Example:
```json
{
	"logType": "rotateClockwise",
	"holdTime": 2
}
```
## switchTo
### switchToControl
This event occurs when the users switches from the robot face to the control on their device.
```json
{
	"logType": "switchToControl"
}
```
Example : 
```json
{
	"logType": "switchToControl"
}
```
### switchToFace
This event occurs when the users switches from control to robot face on their device.
```json
{
	"logType": "switchToFace"
}
```
Example : 
```json
{
	"logType": "switchToFace"
}
```
## say
### sayButton
This event occurs when the user selects a button from a palette.
```json
{
	"logType": "sayButton",
        "palette": "The name of the current palette",
	"title": "Name of the button.",
	"speech": "The text that is converted to audio as output.",
	"color": "The background color of the robot face.",
	"emotion": "Emotion displayed by the robot face.",
	"goal": "The main goal of the communication.",
	"subgoal": "The sub-goal of the communication.",
	"proficiency": "The proficiency type of communication."
}
```
Example : 
```json
{
	"logType": "sayButton",
        "palette": "OldMacDonald-Yoga-PEERbot Palette",
	"title": "Good morning everyone",
	"speech": "Good morning everyone",
	"color": "Light Blue",
	"emotion": "Happy",
	"goal": "Communication",
	"subgoal": "Greetings",
	"proficiency": "Exposure"
}
```
### sayQuick
This event occurs when the user uses the quick speech method.
```json
{
	"logType": "sayQuick",
        "palette": "The name of the palette currently loaded",
	"speech": "The text that is sent to the face to be converted to audio as output."
}
```
Example : 
```json
{
	"logType": "sayQuick",
        "palette": "OldMacDonald-Yoga-PEERbot Palette",
	"speech": "Good morning everyone!"
}
```
## update
### updateTTS
This event occurs when the user updates the text-to-speech configuration in control.
```json
{
	"logType": "updateTTS"
}
```
Example : 
```json
{
	"logType": "updateTTS"
}
```



