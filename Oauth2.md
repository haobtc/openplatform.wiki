OAuth2 API

## 1. OAuth2概念

请参考[资料](https://tools.ietf.org/html/rfc6749)

## 2. Oauth2流程

### 获得access_token 

通过在[注册OAuth2 app]：https://bixin.com/auth/settings/oauth/applications/ 注册应用。 
通过获取到的ClientId和ClientSecret。

#### 从你的网站引导到[Bixin网站](https://bixin.com/)

``` 
GET https://bixin.com/auth/oauth/authorize/?state=your-state&response_type=code&client_id=your-client-id
```

Parameters

| Name            | Type     |  Description |
| --------------- | -------- | -------------|
| client_id       | string   | Required     | 
| response_type   | string   | Required, value is always 'code' | 
| redirect_uri    | string   | optional, you must register in [OAuth Manage](https://bixin.com/auth/oauth/settings/applications/)|
| state           | string   | optional, unguessable random string | 
| scope           | string   | optional    | 


#### [bixin](https://bixin.com/)会在redirect到你的网站，并携带相关信息

Response 

```
 your_register_redirect_url?code=code&state=step1-state-value&redirect_uri=your-redirect-uri

```
此处的code 将会在10分钟后过期，并且只能使用一次


#### 请求获取access_token

```
POST https://bixin.com/auth/oauth/get_token/

```

Parameters

| Name            | Type     |  Description |
| --------------- | -------- | -------------|
| client_id       | string   | Required     | 
| client_secret   | string   | Required     |
| code            | string   | Required     | 
| state           | string   | optional     | 

response 

```python
{
   'ok': true,
   'code': 0, 
   'access_token' : your_access_token,
   'expires_in': access_token_expired_time # 7天后过期
}
```

## API 

### 获得用户信息

* `GET https://bixin.com/api/v1/user/profile?access_token=your-access-token`

Response 

```
{
    'ok': True,
    'user_info': {
        'uuid': 'your-uuid',
        'provider': 'haobtc',
        'username': 'your-username',
        'fullname': 'your-fullname',
        'address': 'your-btc-address'
    }
}
```
