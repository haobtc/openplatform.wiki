## 使用
### 准备
首先需要注册bixin开放平台，获得vendor_name, token和secret

引入 js文件和配置

```lang=html
<script src="//bixin.com/static/js/bixin-js.1.0.0.js"></script>
<script>
bixin.config({
  debug: true,
  vendorName: '....',    // vendor的name
  timestamp: 'timestamp',
  nonce: 'nonce',
  signature: 'signature',
  callback: 'vendor callback url'
  jsApiList: ['openPay'], // 需要调用的api名字列表，如果有不支持的API，则调用bixin.error();
});
</script>
```

签名方法参照微信：
https://mp.weixin.qq.com/wiki/7/aaa137b55fb2e0456bf8dd9148dd613f.html#.E9.99.84.E5.BD.951-JS-SDK.E4.BD.BF.E7.94.A8.E6.9D.83.E9.99.90.E7.AD.BE.E5.90.8D.E7.AE.97.E6.B3.95
* Bot server 通过/platform/api/v1/ticket/jsapi  获得jssdk_ticket(7200秒缓存)

* 使用 nonce, timestamp, jssdk_ticket, callback_url拼接起来获得签名


### 验证成功则调用 ready
```lang=javascript
bixin.ready(function() {
// ....
});
```

### 验证和各种失败
```lang=javascript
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
  success: function(res) {
  },
  error: function(res) {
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

```lang=javascript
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

## TODO: 转发
在webview的菜单，点转发，则弹出对话选择列表，选定一个对话则发送消息到对话
