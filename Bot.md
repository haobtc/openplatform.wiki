## Bot信息

```lang=python
class Bot(Model):
       name
       vendor
       callback_url
       aes_key
```

## 使用
#### Bot 中打开WebView
从和Bot的对话界面打开Menu和Select中的链接，可以附带加密后的用户信息，这样bot server可以解密获得用户登录信息。

* App打开URL：`bixin://webview_auth?url=http://aa.com&bot_target=bot_target`,  会先调用API `<im server>/api/v2/user.bot.webviewSid?bot_id=xxx&url=http://aa.com`， im server加密用户信息： 

```python 
enc = AES.encrypt(bot.aes_key, 
                  { targetId: curr_user.targetId, 
                    userId: curr_user.id, 
                    timestamp: '1122222', 
                    nonce: 'dddd'})
``` 
 
返回为：   

``` 
http://aa.com?bot-token=<enc>

```

* 客户端接到添加后的url, 用webview打开
* Bot server通过解密bot-token获得登录后的userId, userTargetId, 如果Bot没有相应的AES key,则无法解析，bot-token是无用的字符串。
