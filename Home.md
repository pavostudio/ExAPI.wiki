### WebSocket Interface / WebSocket接口
```
ws://127.0.0.1:10086/api
```


### Json Structure / JSON结构
```
{
  "msg": 10000,
  "msgId": 1,
  "data": some data
}
```

| Name | Type | Explanation | 
| - | :-: | - | 
| msg | int | message type<br>消息类型 | 
| msgId | int | message identifier<br>消息标识符 | 
| data | object | object data<br>数据对象 |


### API List / API列表
* [[MSG:11000] Text Bubble / 文本气泡](https://github.com/pavostudio/ExAPI/wiki/%5BMSG:11000%5D-TEXT-BUBBLE)
* [[MSG:12000] Set Background / 设置背景](https://github.com/pavostudio/ExAPI/wiki/%5BMSG:12000%5D-Set-Background)
* [[MSG:12100] Set 360 Background / 设置全景背景](https://github.com/pavostudio/ExAPI/wiki/%5BMSG:12100%5D-SET-360-BACKGROUND)
* [[MSG:13000] Set Model / 设置模型](https://github.com/pavostudio/ExAPI/wiki/%5BMSG:13000%5D-SET-MODEL)
* [[MSG:13100] Remove Model / 移除模型](https://github.com/pavostudio/ExAPI/wiki/%5BMSG:13100%5D-Remove-Model)
* [[MSG:14000] Set Effect / 设置特效](https://github.com/pavostudio/ExAPI/wiki/%5BMSG:14000%5D-Set-Effect)
* [[MSG:14100] Add Effect / 添加特效](https://github.com/pavostudio/ExAPI/wiki/%5BMSG:14100%5D-Add-Effect)
* [[MSG:14200] Remove Effect / 移除特效](https://github.com/pavostudio/ExAPI/wiki/%5BMSG:14200%5D-Remove-Effect)