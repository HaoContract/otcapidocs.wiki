接口列表

| 种类 | 请求URL | method | 描述 | 验证 |
|----|----|----|----|----|
|通用|[/common/rates](#get-commonrates-获取平台汇率)| GET | 获取平台汇率 | N |
|钱包|[/merchant/v2/orders](#post-merchantv2orders-认购)| POST | 认购  | Y |
|钱包|[/merchant/v2/orders/sell](#post-merchantv2orderssell-出售)| POST | 出售  | Y |
|钱包|[/merchant/v2/orders/show](#get-merchantv2ordersshow-商户订单查询)| GET | 商户订单查询 | Y |

以下是接口描述的事例，请按照下列格式复制填写上述接口的具体描述信息：

### GET /common/rates 获取平台汇率


注意：
 - 该汇率即：认购订单的 usdt 价格
 - 汇率来源为火币即时 usdt 价格，系统每5分钟与火币价格同步一次


请求参数：
（无）

响应数据：

|参数名|Required|数据类型|描述|取值范围|
| ---- | ---- | ---- | ---- | ---- |
| usdt_rmb | true | float | 认购价格 |
| usdt_rmb_sell | true | float | 出售价格 |

请求响应范例
```php
{
  "code": 0,
  "msg": "",
  "data": {
    "usdt_rmb": 7.1, // 认购价格
    "usdt_rmb_sell": 7.1, // 出售价格
  }
}
```


### POST /merchant/v2/orders 认购

注意：
 - 认购成功会返回订单信息及访问链接
 - 每笔订单有唯一的访问链接
 - 用户支付有效期为15分钟，若15分钟内未标记为「已支付」，则订单自动撤销
 - 订单访问链接有效期为2小时，2小时后无论是否支付，该链接均不可重新访问
 - 订单访问链接过期后，可以根据「商户订单查询」接口重新获取，每次请求均会生成不同的访问链接
 - 若订单15分钟内未支付且重新下单，则平台不会创建新的订单，而会返回上一笔订单，商户可根据 merchant_order_id 判断是否为新订单
 - 平台支持3种客户账号类型（手机、邮箱、用户名），商户可根据旗下客户账号类型任选一种作为入参，若入参包含多个账号类型，则优先级为：phone > email > username
 - 客户账号请保持唯一，若订单如果出现问题，账号可以帮助商户定位到具体哪个会员
 - 商户订单号建议使用英文加数字，以免和其他商户的订单号规则重复，导致下单失败，例：TEST201901201041111111

手续费：
 - 认购 usdt 会产生一定比例的手续费
 - 手续费为内扣方式，举例：认购 1000 usdt，手续费为 2%，则交易成功后商户实际得到 980 usdt
 - 交易及手续费明细可在商户后台查看


请求参数：

|参数名|Required|数据类型|描述|默认值|取值范围|
| ---- | ---- | ---- | ---- | ---- | ---- |
| cash_amount | true | string | 购买量（法币） |
| legal_currency_id | false | int | 法币id | 1 | 1人民币、7台币 |
| phone | true if without email/username | string | 手机号码（手机、邮箱、用户名3选1且需要保持唯一）|
| email | true if without phone/username | string | 邮箱 （手机、邮箱、用户名3选1且需要保持唯一）|
| username | true if without phone/email | string | 用户名（手机、邮箱、用户名3选1且需要保持唯一）|
| callback | true | string | 商户回调接口 |
| merchant_order_id | true | string | 商户订单id，需要保证唯一性 |
| remark | true | string | 备注（便于商户对账，建议包含「打款人姓名、打款银行卡号」至少1项）|

响应数据：

|参数名|Required|数据类型|描述|取值范围|
| ---- | ---- | ---- | ---- | ---- | ---- |
| order_id | true | string | 平台订单id |
| legal_currency_id | true | int | 法币id | 1 | 1人民币、7台币 |
| account | true | string | 下单账号（手机/邮箱/用户名） |
| cash_amount | float | string | 购买量（法币） |
| price | true | float | 价格（法币） |
| status | true | string | 状态 | 'ordered' - 已下单 <br> 'paid' - 已支付 <br> 'success' - 成功 <br> 'cancelled' - 已取消 |
| created_at | true | datetime | 下单时间 |
| updated_at | true | datetime | 更新时间 |
| merchant_order_id | true | string | 商户订单id，需要保证唯一性 |
| merchant_callback | true | string | 商户回调地址 |
| remark | true | string | 备注 |
| redirect | true | string | 访问链接 |


请求响应范例
```
{
  "code": 0,
  "msg": "下单成功",
  "data": {
    "order_id": 2193,
    "legal_currency_id": 1,
    "account": "test@gmail.com",
    "cash_amount": 7100,
    "price": 7.1,
    "status": "ordered",
    "created_at": "2019-12-18 12:55:23",
    "merchant_order_id": "PALA20191218205520807332",
    "merchant_callback": "http://tt-api.test/mine/orders/callback",
    "remark": "test",
    "redirect": "http://otc.workwithme.vip/#/dealDetail/2193/eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOlwvXC9leC1hcGkudGVzdFwvYXBpXC9vdGNcL21lcmNoYW50XC92Mlwvb3JkZXJzIiwiaWF0IjoxNTc2Njc0MTcwLCJleHAiOjE1ODUzMTQxNzAsIm5iZiI6MTU3NjY3NDE3MCwianRpIjoiRk1sQWRyMkYzUk52WVRHUiIsInN1YiI6NDY4NCwicHJ2IjoiODdlMGFmMWVmOWZkMTU4MTJmZGVjOTcxNTNhMTRlMGIwNDc1NDZhYSJ9.ZF6zn4HZWhRJTI-Q1zmGSBWopw8tPaadK_zJhlZYSZo"
  }
}
```


### POST /merchant/v2/orders/sell 出售

注意：
 - 出售价格为平台出售汇率，举例当前出售汇率为 7.1，出售 1000usdt，平台将向所提供的收款方式打款 7100 rmb
 - 出售 usdt 会产生一定比例的手续费
 - 手续费为额外扣除，举例：出售 1000 usdt，手续费为 2%，则实际扣除商户 1020 usdt
 - 手续费为实时扣除，因此请确保平台账户里有充足余额，否则可能导致出售失败，提示「余额不足」


请求参数：

|参数名|Required|数据类型|描述|默认值|取值范围|
| ---- | ---- | ---- | ---- | ---- | ---- |
| phone | true if without email/username | string | 手机号码（手机、邮箱、用户名3选1且需要保持唯一）|
| email | true if without phone/username | string | 邮箱 （手机、邮箱、用户名3选1且需要保持唯一）|
| username | true if without phone/email | string | 用户名（手机、邮箱、用户名3选1且需要保持唯一）|
| amount | true | string | 出售量（usdt）|
| legal_currency_id | false | int | 法币id | 1 | 1人民币、7台币 |
| callback | true | string | 商户回调接口 |
| merchant_order_id | true | string | 商户订单id，需要保证唯一性 |
| account | true | string | 收款账号 |
| name | true | string | 收款户名 |
| bank | true | string | 收款银行 |
| branch | true | string | 收款银行支行 |

响应数据：
（无）

请求响应的数据范例
```
{
  "code": 0,
  "msg": "下单成功",
  "data": null
}
```


### GET /merchant/v2/orders/show 商户订单查询

请求参数：

|参数名|Required|数据类型|描述|默认值|取值范围|
| ---- | ---- | ---- | ---- | ---- | ---- |
| merchant_order_id | true | string | 商户订单id，需要保证唯一性 |

响应数据：

|参数名|Required|数据类型|描述|取值范围|
| ---- | ---- | ---- | ---- | ---- |
| order_id | true | string | 平台订单id |
| legal_currency_id | false | int | 法币id | 1 | 1人民币 |
| account | true | string | 下单账号（手机/邮箱/用户名） |
| cash_amount | float | string | 购买量（法币） |
| price | true | float | 价格（法币） |
| status | true | string | 状态 | 'ordered' - 已下单 <br> 'paid' - 已支付 <br> 'success' - 成功 <br> 'cancelled' - 已取消 |
| created_at | true | datetime | 下单时间 |
| updated_at | true | datetime | 更新时间 |
| merchant_order_id | true | string | 商户订单id，需要保证唯一性 |
| merchant_callback | true | string | 商户回调地址 |
| remark | true | string | 备注 |
| redirect | true | string | 访问链接 |

请求响应的数据范例
```
{
  "code": 0,
  "msg": "",
  "data": {
    "order_id": 2193,
    "legal_currency_id": 1,
    "cash_amount": 7100,
    "price": 7.1,
    "status": "success",
    "created_at": "2019-12-18 12:55:23",
    "merchant_order_id": "PALA20191218205520807332",
    "merchant_callback": "http://tt-api.test/mine/orders/callback",
    "remark": "test",
    "redirect": "http://otc.workwithme.vip/#/dealDetail/2193/eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOlwvXC9leC1hcGkudGVzdFwvYXBpXC9vdGNcL21lcmNoYW50XC92Mlwvb3JkZXJzXC9zaG93IiwiaWF0IjoxNTc2Njc0NTA1LCJleHAiOjE1ODUzMTQ1MDUsIm5iZiI6MTU3NjY3NDUwNSwianRpIjoiaXdWc3AyNXU2WnZuVVU3eSIsInN1YiI6NDY4NCwicHJ2IjoiODdlMGFmMWVmOWZkMTU4MTJmZGVjOTcxNTNhMTRlMGIwNDc1NDZhYSJ9.ClggqTCAf1VLnTW9Cfc8fAvcuyK87EMyoC3yGI_lcyM"
  }
}
```


### POST callback 回调异步通知

 - 平台会使用相同的签名方法及 Access Key 和 Secret Key 进行签名，商户端需要进行验签以确保回调请求合法有效
 - 商户端回调接口需要给与回调响应，若 code > 0，则平台会重试3次回调请求（每10分钟1次），若回调请求依然失败，请联系平台客服解决

认购回调相应参数：
|参数名|Required|数据类型|描述|取值范围|
| ---- | ---- | ---- | ---- | ---- | ---- |
| order_id | true | string | 通道订单id |
| merchant_order_id | true | string | 商户订单id |
| status | true | string | 状态 | 'success' 成功（入金）<br> 'paid' 已支付（出金）|
| payment_url | false | string | 支付凭证url（出金） |

回调期待响应
|参数名|Required|数据类型|描述|取值范围|
| ---- | ---- | ---- | ---- | ---- |
| code | true | int | 回调响应状态码 | 0成功，非0失败

回调响应成功的数据范例
```
{
  "code": 0,
  "msg": "回调成功",
  "data": null
}
```

回调响应失败的数据范例
```
{
  "code": 100000,
  "msg": "回调失败",
  "data": null
}
```

