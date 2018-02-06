### Json Example
```
{
  "msg": 11000,
  "data": {
    "id": 0,
    "text": "Hello this is control panel.",
    "choices": [
      {
        "text": "Open Baidu",
        "action": "open_url http://baidu.com"
      },
      {
        "text": "Open Google",
        "action": "open_url http://google.com"
      }
    ],
    "bubbleColor": 65280,
    "textColor": 16711680,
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
| duration | int | duration of showing, value is millisecond.<br>if set to -1, the bubble will not disappear automatically |

### Choices Structure

| Name | Type | Explanation | 
| - | :-: | - | 
| text | string | choice text | 
| action | string | see action list below |

### Action List

| Name | Explanation | example |
| - | - | - |
| open_url | open url via system default browser | "open_url http://google.com" | 