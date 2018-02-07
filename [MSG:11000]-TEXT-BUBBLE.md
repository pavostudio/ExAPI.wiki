### Description / 描述
```
Show text bubble with specific model

指定的模型显示文本气泡
```

### Example / 示例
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

| Name | Type | Explanation | 
| - | :-: | - | 
| id | int | index of model, range is 0-4<br>模型序号，范围0-4 | 
| text | string | text to show<br>supported tags: [Rich Text](https://docs.unity3d.com/Manual/StyledText.html)<br>要显示的文本 | 
| choices | array | choice buttons<br>按钮选项 |
| bubbleColor | int | bubble color, RGB Integer (e.g. 0xFFFFFF)<br>气泡颜色，RGB整形值|
| textColor | int | text color, RGB Integer (e.g. 0xFFFFFF)<br>文本颜色，RGB整形值 |
| textWidth | int | width of text<br>文本宽度 |
| duration | int | duration of showing, value is millisecond.<br>if set to -1, the bubble will not disappear automatically <br>显示时长，单位为毫秒<br>若设置为-1，气泡将不会自动消失|


### Response / 回应
```
{
  "msg": 11000,
  "msgId": 1,
  "data": 0 //clicked button index / 点击的按钮序号
}
```
