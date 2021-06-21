# Logging Spec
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

## switchVoice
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
## switchPalette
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
## modifyButtonContent
This event occurs when the user modifies any attribute of a button in an existing palette.
```json
{
    	"logType": "modifyButtonContent",
        "paletteTitle" : "Name of the palette the button is in.",
    	"previousValue": "The previous content of the modified button.",
    	"newValue": "The updated content of the modified button.",
    	"attributeChanged": "The attribute of the button which was changed."
}
```
Example:
```json
{
	"logType": "modifyButtonContent",
        "paletteTitle" : "Funny Robot Jokes",
	"previousValue": "Communication",
	"newValue": "Emotional",
	"attributeChanged": "Goal"
}
```