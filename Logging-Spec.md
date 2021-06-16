# Logging Spec
All logs will contain the following attributes:
## switchVoice
This event occurs when the user changes the voice of the face from the control.
```json
{
	"time": "The time the event occurred (EST/local)",
	"logType": "switchVoice",
	"previousValue": "The previous voice selected.",
	"newValue": "The new voice the user switched to."
}
```
Example : 
```json
{
	"time": "07:51:03 EST",
	"logType": "switchVoice",
	"previousValue": "Alex",
	"newValue": "Lekha"
}
```