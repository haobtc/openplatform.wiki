### 对话支付
在Bot聊天界面发送收币消息, 用户点击调出支付界面，用户输入金额并支付

### JS支付
 在Bot打开的WebView界面，通过JS-SDK 调出用户支付界面，用户输入密码并支付

### 扫码支付
Vendor的网页显示二维码 `https://bixin.com/mobile/pay?address=<btc address>&amount=100&message=hello`   

### 刷卡支付(micropay)  T855
Vendor刷卡付钱，用户收入或者用户间, Vendor通过提交付款金额到Platform(TODO)获得一个随机数1234，使用二维码(暂时不支持条形码)展示`url https://bixin.com/mobile/micropay?number=1234 , ` ， 用户用app扫码后识别url并提交api（TODO）, Platform获知后就从vendor账户中扣款给用户(或从A用户扣到B用户), 参照微信 https://pay.weixin.qq.com/wiki/doc/api/micropay.php?chapter=5_4#

### 区块链支付
通过二维码打开BIP 0021 类URL `bitcoin:<btc address>&amount=1&message=hello`, 调出支付界面

改进
* __支持用户通过币信app发送担保支付到Vendor__