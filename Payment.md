### 对话支付
在Bot聊天界面发送收币消息, 用户点击调出支付界面，用户输入金额并支付。

### JS支付
在Bot打开的WebView界面，通过JS-SDK 调出用户支付界面，用户输入密码并支付。

### 扫码支付
网页显示二维码，二维码字符串：`https://bixin.com/mobile/pay?address=<btc address>&amount=100&message=hello`，通过币信App扫描来完成支付。

### 刷卡支付
用户收款或者用户间转账, Vendor通过提交付款金额到币信平台，获得一个随机数，使用二维码(暂时不支持条形码)展示： `url https://bixin.com/mobile/micropay?nonce=<random_string>`，用户用app扫码后识别url并提交api, 币信平台获知后就从vendor账户中扣款给用户(或从A用户转到B用户)。 

参照微信: `https://pay.weixin.qq.com/wiki/doc/api/micropay.php?chapter=5_4#`

### 区块链支付
通过二维码打开BIP 0021 类URL `bitcoin:<btc address>&amount=1&message=hello`, 调出支付界面，扫码完成支付。

改进
* __支持用户通过币信app发送担保支付到Vendor__