### Json Example
```
{
  "msg": 11000,
  "msgId": 1,
  "data": {
    "id": 0,
    "text": "Hello this is control panel.",
    "choices": [
      "Open Baidu",
      "Open Google"
    ],
    "bubbleColor": 65280,
    "textColor": 16711680,
    "textWidth": 300,
    "duration": 3000
  }
}
```

### Structure

| Name | Type | Explanation | 
| - | :-: | - | 
| id | int | model index, range is 0-4 | 
| text | string | text to show<br>supported tags: [Rich Text](https://docs.unity3d.com/Manual/StyledText.html) | 
| choices | array | choice buttons |
| bubbleColor | int | bubble color, RGB Integer (e.g. 0xFFFFFF)|
| textColor | int | text color, RGB Integer (e.g. 0xFFFFFF) |
| textWidth | int | width of text |
| duration | int | duration of showing, value is millisecond.<br>if set to -1, the bubble will not disappear automatically |


### Response
```
{
  "msg": 11000,
  "msgId": 1,
  "data": 0 //clicked button index
}
```
