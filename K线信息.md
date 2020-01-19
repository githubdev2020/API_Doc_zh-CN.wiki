> 接口地址：https://api.bitforex.com/api/v1/market/kline  

> 请求格式：GET

> 参数

| 参数名 | 类型 | 是否必填 | 默认值 | 描述 |
| --- | --- | --- | --- |--- |
| symbol | String | 是 |-|交易对类型，如coin-usdt-btc、coin-usdt-eth等 |
| ktype | String | 是 |-|K线类型：<br>1min：一分钟K线<br>5min：五分钟K线<br>15min：十五分钟K线<br>30min：三十分钟K线<br>1hour：一小时K线<br>2hour：二小时K线<br>4hour：四小时K线<br>12hour：十二小时K线<br>1day：每日K线<br>1week：每周K线<br>1month：每月K线 |
| size | int | 否（默认为1） |-|K线数量1-600 |

> 示例
```
# request
GET https://api.bitforex.com/api/v1/market/kline
# Response
{
	"success": true,
	"data": [{
		"close": 990,
		"high": 990,
		"low": 990,
		"open": 990,
		"time": 1516675020000,
		"vol": 1
	}]
}
```
> 返回值说明  

| 参数名 | 类型 | 描述 |
| --- | --- |--- |
| close | double | 收盘价 |
| high | double | 最高价 |
| low | double | 最低价 |
| open | double | 开盘价 |
| time | long | 时间戳，毫秒 |
| vol | double | 成交量 |