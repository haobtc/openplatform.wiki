## 使用
### 申请账号
登陆币信开放平台，注册开发者账号。
申请获得第三方vendor所需的vendor_name（全网唯一）, token和secret。

### 引入js文件和配置

```html
<script src="https://bixin.com/static/js/bixin-js.1.0.0.js"></script>
<script>
bixin.config({
  debug: true,
  vendorName: 'my_first_bixin_app', //vendor的名字，全网唯一
  timestamp: 1499394832, //生成签名的时间戳
  nonce: 'CgQLBgEA', //生成签名的随机串
  signature: 'da39a3ee5e6b4b0d3255bfef95601890afd80709', //签名，方法参见下条
  callback: 'https://my.app.com/callback', //vendor的callback地址
  jsApiList: ['openPay'], // 需要调用的api名字列表，如果有不支持的API，则调用bixin.error();
});
</script>
```

### 签名方法
1. 使用vendor的access_token访问 https://bixin.com/platform/api/v1/ticket/jsapi 获得jssdk_ticket（有效期7200秒）。
2. 将nonce, timestamp, jssdk_ticket, callback_url拼接起来获得签名。拼接时，首先对这四个参数进行字典排序，然后使用url键值对的格式将参数拼接成字符串（key_1=value_1&key_2=value_2...），参数名均为小写。最后使用SHA1对生成的字符串进行加密，即可获得认证所需要的签名。

### 签名示例
1. 有如下参数用于生成签名
```python
nonce = 'CgQLBgEA'
timestamp = 1499394832
jssdk_ticket = 'c1b9a4461e1c7574e4bd6c2e0d343c81d7e142b5'
url = 'https://my.app.com/callback'
```

2. 生成签名所需的字符串，如下:
```python
"jssdk_ticket=c1b9a4461e1c7574e4bd6c2e0d343c81d7e142b5&nonce=CgQLBgEA&timestamp=1499394832&url=https://my.app.com/callback"
```

3. 对上面的字符串进行SHA1签名，得到signature:
```python
'43bf92b35718572e4f495307afc484c12ebc7465'
```

4. python代码示例
```python
import hashlib
import urllib

def create_signature(**kw):
    params = sorted(kw.items())
    url_encode = urllib.urlencode(params)

    h = hashlib.sha1()
    h.update(url_encode)
    sig = h.hexdigest()
    return sig

signature = create_signature(
    nonce='CgQLBgEA',
    timestamp=1499394832,
    jssdk_ticket='c1b9a4461e1c7574e4bd6c2e0d343c81d7e142b5',
    url='https://my.app.com/callback'
)
```

成功获得签名后即可开始调用jssdk。

### 验证成功则调用 ready
```javascript
bixin.ready(function() {
// ....
});
```

### 验证和各种失败
```javascript
bixin.error(function(res) {
 // TODO
});
```

## 币信支付
### 调用币信app界面

```javascript
bixin.openPay({
/*  TODO: signature 方法
  nonce: '',
  signature: '',
*/
  amount: '1.05 BTC',
  recipientAddr: '15Rxxxxx',
  note: 'pay to friend'，
  category: data.category,
  arg0: data.arg0,
  arg1: data.arg1,
  arg2: data.arg2,
  arg3: data.arg3,
  arg4: data.arg4,
  arg5: data.arg5,
  arg6: data.arg6,
  arg7: data.arg7,
  arg8: data.arg8,
  arg9: data.arg9,
  success: function(res) {
  },
  error: function(err) {
     // 各种错误，包括用户取消支付
     // TODO: 错误信息
  }
});
```

### 调用币信扫描二维码

```javascript
bixin.scanQRCode({
    needResult: false, // 默认为false，扫描结果由币信处理，true则直接返回扫描结果
    //scanType: ["qrCode",], // 只需支持qrcode
    success: function (res) {
      var result = res.resultStr; // 当needResult 为 true 时，扫码返回的结果
     }
});
```

## 选择联系人
### 弹出选择联系人界面

```javascript
bixin.chooseContact({
    type: "user",   // 支持 "user", "group", "bot"
    success: function(res) {
       var user = res.contact;
      // TODO: 用户信息
      /* {
          userId: 111,
          targetId: 'xxx',
          name: 'xxxx',
          title: '某机器人',
          avatarUrl: 'http://xxx',
          btcAddress: '123xxxx',
       } */
    }
});
```
