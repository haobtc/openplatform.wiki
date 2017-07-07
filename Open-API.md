# Bot认证

使用Basic Authorization
* username: bot_name
* password:  bot_access_web_token

示例代码:

```
import base64
import requests

url = "http://localhost:9999/api/v2/bot.postText"

data = {
        'target_id': 'a573e67b760a44259dc0ee29087ade72',
        'text': 'text',
        'request_id': 'a573e676casa44259dc0ee29081ade013'
        }
bot_name = 'bx_bot_ghost'
bot_access_web_token = '2a734ce13dcb4bb092e35d0ebccb6245'
b = '{}:{}'.format(bot_name, bot_access_web_token)
a = base64.encodestring(b.encode('utf-8')).strip()

headers = {}
headers['Authorization'] = 'Basic {}'.format(a)
headers['User-Agent'] = 'Bot/{}'.format(bot_name)

response = requests.request("POST", url, data=data, headers=headers)
print(response.text)

```

# API 

### 广播文本
https://app.bixin.com/api/v2/bot.broadcastText
### 广播图片
https://app.bixin.com/api/v2/bot.broadcastImage
### 广播文章
https://app.bixin.com/api/v2/bot.broadcastArticle

## 文本消息
https://app.bixin.com/api/v2/bot.postText
* method: POST form
* Params:
	* target_id: #发送对象的id
	* text: 发送文本
	* request_id:   请求消息id 用uuid生成

```
curl -X POST \
  http://localhost:9999/api/v2/bot.postText \
  -H 'authorization: Basic YnhfYm90X2dob3N0OjJhNzM0Y2UxM2RjYjRiYjA5MmUzNWQwZWJjY2I2MjQ1' \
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
### 图片消息
POST https://app.bixin.com/api/v2/bot.postImage


### select 消息
POST https://app.bixin.com/api/v2/bot.postSelect
* Content-Type: application/json
* Params:
	* target_id: #发送对象的id
	* text: 发送文本
	* request_id:   请求消息id 用uuid生成
	* conv_type: 会话类型, 可选[private,group]
	* select 消息内容为数组
		* desc:  select描述
		* image_url: 背景图片url 如: https://bixin.com/static/images/logo_scroll@2x.21af7c9605c2.png
		* action: 跳转连接或者 event 如: https://bixin.com
请求http示例

```
POST /api/v2/bot.postSelect HTTP/1.1
Host: localhost:9999
Content-Type: application/x-www-form-urlencoded
Authorization: Basic YnhfYm90X2dob3N0OjJhNzM0Y2UxM2RjYjRiYjA5MmUzNWQwZWJjY2I2MjQ1
Content-Type: application/json
Cache-Control: no-cache

{
	"request_id": "a573a17a0asess251dc0ee29087adea23",
	"target_id" : "a573e67b760a44259dc0ee29087ade72",
	"conv_type": "private",
	"text": "text",
	"select":[
		{
			"desc": "desc",
			"image_url": "image_url",
			"image_width": "image_width",
			"image_height": "image_height",
			"action": "action"
		},
		{
			"desc": "desc2",
			"image_url": "imgae_url2",
			"image_width": "image_width2",
			"image_height": "image_height2",
			"action": "action2"
		}
		]
}
```
返回:
```
{
    "ok": true,
    "data": {
        "created_at": "2017-07-07T03:51:23.330868",
        "content_type": "select",
        "content": {
            "text": "text",
            "select": [
                {
                    "desc": "desc",
                    "image_url": "image_url",
                    "image_width": "image_width",
                    "image_height": "image_height",
                    "action": "bixin://postevent/?target_id=f2c5609ae91c4a2ab20c4b196aac9b4a&conv_type=bot&text=desc&event=action"
                },
                {
                    "desc": "desc2",
                    "image_url": "imgae_url2",
                    "image_width": "image_width2",
                    "image_height": "image_height2",
                    "action": "bixin://postevent/?target_id=f2c5609ae91c4a2ab20c4b196aac9b4a&conv_type=bot&text=desc2&event=action2"
                }
            ]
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
        "request_id": "a573a17a0asess251dc0ee29087adea23",
        "prev_id": 9369,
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
        "id": 9370,
        "is_mute": false,
        "conv_type": "bot"
    }
}
```
### 文章消息

POST https://app.bixin.com/api/v2/bot.postArticle

* Content-Type: application/x-www-form-urlencoded
* Params:
	* target_id: #发送对象的id
	* text: 发送文本
	* request_id:   请求消息id 用uuid生成
	* conv_type: 会话类型, 可选[private,group]
	* title: artilce 消息标题
	* desc:  artilce 消息标描述
	* image_url: 背景图片url 如: https://bixin.com/static/images/logo_scroll@2x.21af7c9605c2.png
	* action: 跳转连接或者 event 如: https://bixin.com
```
curl -X POST \
  http://localhost:9999/api/v2/bot.postArticle \
  -H 'authorization: Basic YnhfYm90X2dob3N0OjJhNzM0Y2UxM2RjYjRiYjA5MmUzNWQwZWJjY2I2MjQ1' \
  -H 'content-type: application/x-www-form-urlencoded' \
  -H 'user-agent: Bot/bx_bot_ghost' \
  -d 'target_id=a573e67b760a44259dc0ee29087ade72&text=text&request_id=a573e4760as144259dc0ee29087adea23&conv_type=private&title=title%E6%A0%87%E9%A2%98&desc=desc%E6%8F%8F%E8%BF%B0&image_url=https%3A%2F%2Fbixin.com%2Fstatic%2Fimages%2Flogo_scroll%402x.21af7c9605c2.png&action=https%3A%2F%2Fbixin.com'
```
```
{
    "ok": true,
    "data": {
        "created_at": "2017-07-07T03:35:44.246799",
        "content_type": "article",
        "content": {
            "desc": "desc描述",
            "image_url": "https://bixin.com/static/images/logo_scroll@2x.21af7c9605c2.png",
            "background": "https://bixin.com/static/images/logo_scroll@2x.21af7c9605c2.png",
            "title": "title标题",
            "action": "bixin://webview_auth/?url=https://bixin.com&bot_id=f2c5609ae91c4a2ab20c4b196aac9b4a"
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
        "brief": "Article",
        "request_id": "a573e4760as144259dc0ee29087adea23",
        "prev_id": 9366,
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
        "id": 9369,
        "is_mute": false,
        "conv_type": "bot"
    }
}
```
