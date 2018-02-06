### INTERFACE / 接口
···
ws://127.0.0.1:10086/api
···


### JSON STRUCTURE / JSON结构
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


### API LIST / API列表
* [[MSG:11000] TEXT BUBBLE / 文本气泡](https://github.com/pavostudio/ExAPI/wiki/%5BMSG:11000%5D-TEXT-BUBBLE)
* [[MSG:12000] SET BACKGROUND / 设置背景](https://github.com/pavostudio/ExAPI/wiki/%5BMSG:12000%5DSET-BACKGROUND)
* [[MSG:12100] SET 360 BACKGROUND / 设置全景背景](https://github.com/pavostudio/ExAPI/wiki/%5BMSG:12100%5D-SET-360-BACKGROUND)
* [[MSG:13000] SET MODEL / 设置模型](https://github.com/pavostudio/ExAPI/wiki/%5BMSG:13000%5D-SET-MODEL)