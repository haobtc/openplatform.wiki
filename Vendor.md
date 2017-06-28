### Vendor信息

```lang=python
class Vendor(Model):
      name
      secret          
      site_url
      aes_key
      callback_url 
```
* name(具有唯一性)
* site_url(平台通过site_url + '?platform-sid=<sid>'的方式访问Vendor网站,Vendor网站拿到sid, 向平台请求API,可以获得此用户的信息，如user_id, username, fullname等)
* callback_url(当有平台相关事件发生，比如用户通过Payment付款，平台调用Vendor的callback_url通知Vendor)
* aes_key(vendor交互过程中的数据加密的秘钥)。

### Vendor交互

用户同Vendor交互的过程包括网站和币信App两部分，网站交互过程： 

1. 用户在bixin.com网站, 点击连接进入 `https://bixin.com/vendor/<vendor_name>/go`, 网站将会redirect到 `vendor.site_url?platform-sessionid=xxxx`. 
2. vendor.site_url网站拿到platform-sessionid, 调用api: `https://bixin.com/platform/api/v1/user/session/<platform-sessionid>` 便可获得用户信息。

获取Vendor到Bixin共享数据串的凭证：access_token： 

1. 使用 `https://bixin.com/platform/token?vendor=<vendor.name>&secret=<vendor.secret>` 获得access_token(带有expired时间，可重复申请).
2. 使用上述获得的access_token 访问其他API.

### Vendor Credit
Vendor的信用额度, Vendor的信用额度视情况而定。

### Vendor Fund
Vendor在平台的各种货币余额, 用户充值则增加，用户提现则减少，用户提现金额超过Fund余额+信用额度，则提现不能成功.

### 用户余额 Vendor User Fund
用户在一个Vendor中的货币余额，比如BTC 0.5, CNY 1000 这样，由Vendor自行设置, 只用来显示和统计总用户余额，不做提现凭证.

### 充值和提现
* 充值, 用户向Vendor发送money
* 提现, Vendor向用户发送money

### 支付(Payment)
用户经过确认然后支付给Vendor,可用于以下用途： 

* 直接划转
* 担保交易

### 转账 
用户和Vendor之间的资金流转

* user2vendor, 用户发送money给Vendor, Deposit
* vendor2user,  Vendor发送money给用户, Withdraw

## Vendor 常见用例

* 理财，用户在Vendor上充值，生成利息后提现。需要同一种货币的充值和提现功能。
* 矿池,  不需要充值，只提现。
* B2C,  Vendor是B, 用户充值，获得商品，正常情况下不需要提现，只有退货(refund)情况才需要提现, 平台需要提供担保。

## RESTful API 列表

API 主要参照微信API的方式,  `https://bixin.com//platform/api/v1` 开头的URL都需要携带access_token访问,  access_token 通过 `https://bixin.com/platform/token` 访问，需要预存 vendor_name 和 secret。

### Token

#### GET /platform/token
使用vendor name 和secret 获得access_token

参数：

* vendor 
* secret  

### 用户

#### POST /platform/api/v1/user/:userid/fund
更新用户的显示余额

参数：

* :userid
* currency
* amount

#### GET /platform/api/v1/user/list 
获得绑定Vendor的用户列表

参数：

* offset[default 0]
* limit[default 100]

#### GET /platform/api/v1/user/:userid 
获得用户信息

参数： 

* :userid

#### GET /platform/api/v1/user/session/:sid 
通过platformapi-sid 获得用户信息

参数： 

* :sid

### 转账(Transfer)

#### POST /platform/api/v1/withdraw/create
提现给用户

参数： 

* user
* currency
* amount
* note [optional]
* client_uuid

#### POST /platform/api/v1/deposit/create
用户充值到Vendor,  只有内部Vendor才能调用, 第三方只能调用payment接口

参数： 

* user
* currency
* amount
* note [optional]
* client_uuid

#### GET /platform/api/v1/transfer/list
获得Vendor全部转账列表

参数：

* offset[default 0]
* limit[default 100]

#### GET /platform/api/v1/transfer/:transferid
获得某个转账信息

参数：

* :transferid

### 支付
#### POST /platform/api/v1/payment/create 
Vendor 请求一个用户付款

参数： 

* user
* currency
* amount
* client_uuid
* ttl [optional] 在10-3600之间
* note [optional]

#### POST /platform/api/v1/payment/:uuid/refund 
支付退款

参数：

* :uuid payment uuid
* client_uuid
* note [optional]

#### GET /platform/api/v1/payment/list 
获得支付的列表

参数：

* offset[default 0]
* limit[default 20]

#### GET /platform/api/v1/payment/:uuid/
获得一个payment的详情

参数：

* :uuid
