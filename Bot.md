## 使用
所有的bot消息中间均采用了AES加密，加密的秘钥可以在之前创建的Vendor中找到。 

### Bot 中打开WebView
从和Bot的对话界面打开Menu和Select按钮或者事件，币信Bot可以处理两种不同的WebView事件： 

##### 打开Webview，不携带任何的用户信息

相关流程如下： 

 * App内点击事件 ```bixin://webview/?url=http://your-define-website.com```, WebView会直接打开 ```http://your-define-website.com```

##### 打开Webview，携带任何的用户信息
App会先调用币信服务器的API并加密用户信息，返回携带用户信息的bot-token。之后webview会跳转到自定义的url中。您可以通过解密bot-token来获取用户的相关信息。

相关流程如下：

* App打开URL：`bixin://webview_auth?url=http://your-define-website.com&bot_target=bot_target`,  会先调用API `<im server>/api/v2/user.bot.webviewSid?bot_id=xxx&url=http://your-define-website.com`，im server加密用户信息： 

```python 

enc = AES.encrypt(vendor.aes_key, 
                  { targetId: curr_user.targetId, 
                    userId: curr_user.id, 
                    timestamp: '1122222', 
                    nonce: 'dddd'})
``` 

* 币信bot的Webview将会打开如下格式的链接：

``` 
http://your-define-website.com?bot-token=<enc>
```


* Bot server通过AES key解密bot-token获得登录后的userId, userTargetId

#### Bot 发送消息给用户[TODO]

