# bot认证
使用Basic Authorization

# API 
## 广播消息
https://app.bixin.com/api/v2/bot.broadcastText
https://app.bixin.com/api/v2/bot.broadcastImage
https://app.bixin.com/api/v2/bot.broadcastArticle

* 发消息
https://app.bixin.com/api/v2/bot.postText
```
curl -X POST \
  http://localhost:9999/api/v2/bot.postText \
  -H 'authorization: Basic YnhfYm90X2dob3N0OjJhNzM0Y2UxM2RjYjRiYjA5MmUzNWQwZWJjY2I2MjQ1' \
  -H 'cache-control: no-cache' \
  -H 'content-type: application/x-www-form-urlencoded' \
  -d 'target_id=a573e67b760a44259dc0ee29087ade72&text=text&request_id=a573e676casa44259dc0ee29087adea23'
```
```
{
    "ok": true,
    "data": {
        "created_at": "2017-07-07T03:08:59.871191",
        "content_type": "text",
        "content": {
            "text": "text"
        },
        "sender": {
            "name": "bx_bot_ghost",
            "nickname": "Ghost bot",
            "avatar_url": "http://192.168.1.103/res/vendor_fin_dollar2.png",
            "gender": "",
            "menu": [
                {
                    "icon_url": "http://192.168.1.103/res/faq.png",
                    "desc": "Test",
                    "action": "bixin://postevent?event=index_view&text=Test&target_id=f2c5609ae91c4a2ab20c4b196aac9b4a&conv_type=bot"
                }
            ],
            "btc_address": "1Har9AL8QyRuQ5DiLfm6kFndscbVR6ctHG",
            "desc": "Bixin Official Service",
            "id": "f2c5609ae91c4a2ab20c4b196aac9b4a",
            "conv_type": "bot"
        },
        "brief": "text",
        "request_id": "a573e676casa44259dc0ee29087adea23",
        "prev_id": 9363,
        "receiver": {
            "name": "echo",
            "nickname": "12555",
            "avatar_url": "http://192.168.1.103/upload/2017/05/11/6146c20c214745f3b29b73216fe47fd1.png",
            "gender": "male",
            "menu": [],
            "btc_address": "1vkJV6bnJdbjocerXjLJkc3tEsjmEjh94",
            "desc": "",
            "id": "a573e67b760a44259dc0ee29087ade72",
            "conv_type": "private"
        },
        "id": 9364,
        "is_mute": false,
        "conv_type": "bot"
    }
}
```

https://app.bixin.com/api/v2/bot.postImage
https://app.bixin.com/api/v2/bot.postEvent
https://app.bixin.com/api/v2/bot.postSelect
https://app.bixin.com/api/v2/bot.postArticle