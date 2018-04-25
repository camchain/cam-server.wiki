cam-server API文档
-------------------

目录
-----

* [一接口说明](#一接口说明)
    * [1环境配置](#1环境配置)
    * [2访问示例（测试网）](#2访问示例测试网)
* [二接口列表](#二接口列表)
    * [1账户操作](#1账户操作)
        * [1.1创建钱包地址](#11创建钱包地址)
        * [1.2验证钱包地址](#12验证钱包地址)
        * [1.3发送资产](#13发送资产)
        * [1.4获取交易内容](#14获取交易内容)
        * [1.5获取指定账户最近的交易](#15获取指定账户最近的交易)
        * [1.6查询账户余额](#16查询账户余额)


### 一接口说明
### 1环境配置

每个 CAM 节点 cam-server 都可选的提供了一套 API 接口，用于从节点获取区块链数据，使得开发区块链应用变得十分方便。接口通过 JSON-RPC 的方式提供，底层使用 HTTP/HTTPS 协议进行通讯。要启动一个提供 RPC 服务的节点，可运行以下命令：

> dotnet cam-server.dll /rpc

若要通过 HTTPS 的方式访问 RPC 服务器，需要在启动节点前修改配置文件 config.json，并设置域名、证书和密码：

```json
{
  "ApplicationConfiguration": {
    "Paths": {
      "Chain": "Chain",
      "Notifications": "Notifications"
    },
    "P2P": {
      "Port": 16333,
      "WsPort": 16334
    },
    "RPC": {
      "Port": 16332,
      "SslCert": " YourSslCertFile.xxx ",
      "SslCertPassword": " YourPassword "
    }
  }
}
```

JSON-RPC 服务器启动后，会监听 TCP 端口，默认端口如下。

|   |主网（Main Net）|测试网（Test Net）|
|-|-|-|
| JSON-RPC HTTPS| 16331| 18331|
|JSON-RPC HTTP | 16332|18332 |

### 2访问示例（测试网）

所有的api请求地址为：http://node6.camatrix.org:16332

请求区块高度

请求参数
```json
{
  "jsonrpc": "2.0",
  "method": "getblockcount",
  "params": [],
  "id": 1
}
```

请求结果
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": 324783
}
```

### 二接口列表
### 1账户操作
### 1.1创建钱包地址

请求参数

参数说明：

创建钱包时需设置标签，用于后期查询对应账户的最近交易

账户标签："zerowood"

```json
{
  "jsonrpc": "2.0",
  "method": "getnewaddress",
  "params": ["zerowood"],
  "id": 1
}
```
返回结果

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "APjD1exi6GrsQwMEz5LSbPj5f9KjXP9LdG"
}
```

### 1.2验证钱包地址

请求参数

参数说明：

需要验证的钱包地址：ANRUbj8BADeEoPPEvJUA1727N25nX2Ucvm

```json
{
  "jsonrpc": "2.0",
  "method": "validateaddress",
  "params": ["ANRUbj8BADeEoPPEvJUA1727N25nX2Ucvm"],
  "id": 1
}
```
返回结果

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "address": "ANRUbj8BADeEoPPEvJUA1727N25nX2Ucvm",
    "isvalid": true
  }
}
```

### 1.3发送资产

请求参数

CAM资产的ID为：ceac4961fe81a783516519d263efe4b614777d427b2eccebd1bdb897b705edec

交易结果可在网上查询：

正式网：https://camchain.xyz/

测试网：http://testnet.camchain.xyz/

参数说明：

资产id：ceac4961fe81a783516519d263efe4b614777d427b2eccebd1bdb897b705edec

从此账户中转出资产：AG5nRuzxW2yjLb1K8c5UwQtrRnjQ6Wf24d

接收资产的账户：ARb9LtCmNwBpwurXG73FR8ofvgoZywi5Nr

转账数额：55

```json
{
  "jsonrpc": "2.0",
  "method": "sendfrom",
  "params": ["ceac4961fe81a783516519d263efe4b614777d427b2eccebd1bdb897b705edec","AG5nRuzxW2yjLb1K8c5UwQtrRnjQ6Wf24d","ARb9LtCmNwBpwurXG73FR8ofvgoZywi5Nr",55],
  "id": 1
}
```
返回结果

返回结果中存在result字段则说明发送交易成功，等待区块确认

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "txid": "0xbb063b1c06ab8001b8da74c5c52f4cfc347971c765c31b1f1299fa5144fcdaaf",
    "size": 262,
    "type": "ContractTransaction",
    "version": 0,
    "attributes": [],
    "vin": [{
      "txid": "0xac17e796182b6a026b66e2144e6adfe23253c4d0dcae275dd795030ec0564cd2",
      "vout": 1
    }],
    "vout": [{
      "n": 0,
      "asset": "0xceac4961fe81a783516519d263efe4b614777d427b2eccebd1bdb897b705edec",
      "value": "55",
      "address": "ARb9LtCmNwBpwurXG73FR8ofvgoZywi5Nr"
    }, {
      "n": 1,
      "asset": "0xceac4961fe81a783516519d263efe4b614777d427b2eccebd1bdb897b705edec",
      "value": "999933",
      "address": "AG5nRuzxW2yjLb1K8c5UwQtrRnjQ6Wf24d"
    }],
    "sys_fee": "0",
    "net_fee": "0",
    "scripts": [{
      "invocation": "4083f4e051bf43dd42a197d73b0911d0454a1f7bb63d40848f4b543075983822479ce6a079268ccf3d0aad2d73004460ffed9606fb13f8a06c87b5b8e76d1a6ed6",
      "verification": "2103d52fe7125a1b8bd05ab222c07441209a4bb653db52d117b7a42d26cbaebecdb5ac"
    }]
  }
}
```


### 1.4获取交易内容

请求参数

参数说明：

交易id：0xbb063b1c06ab8001b8da74c5c52f4cfc347971c765c31b1f1299fa5144fcdaaf

```json
{
  "jsonrpc": "2.0",
  "method": "gettransaction",
  "params": ["0xbb063b1c06ab8001b8da74c5c52f4cfc347971c765c31b1f1299fa5144fcdaaf"],
  "id": 1
}
```
返回结果

timereceived：节点收到请求后，获取交易确认数时的区块时间戳

time：交易所在区块的时间戳

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "timereceived": 1524641841,
    "confirmations": 39,
    "height": 324805,
    "time": 1524640524,
    "txInfo": {
      "txid": "0xbb063b1c06ab8001b8da74c5c52f4cfc347971c765c31b1f1299fa5144fcdaaf",
      "size": 262,
      "type": "ContractTransaction",
      "version": 0,
      "attributes": [],
      "vin": [{
        "txid": "0xac17e796182b6a026b66e2144e6adfe23253c4d0dcae275dd795030ec0564cd2",
        "vout": 1
      }],
      "vout": [{
        "n": 0,
        "asset": "0xceac4961fe81a783516519d263efe4b614777d427b2eccebd1bdb897b705edec",
        "value": "55",
        "address": "ARb9LtCmNwBpwurXG73FR8ofvgoZywi5Nr"
      }, {
        "n": 1,
        "asset": "0xceac4961fe81a783516519d263efe4b614777d427b2eccebd1bdb897b705edec",
        "value": "999933",
        "address": "AG5nRuzxW2yjLb1K8c5UwQtrRnjQ6Wf24d"
      }],
      "sys_fee": "0",
      "net_fee": "0",
      "scripts": [{
        "invocation": "4083f4e051bf43dd42a197d73b0911d0454a1f7bb63d40848f4b543075983822479ce6a079268ccf3d0aad2d73004460ffed9606fb13f8a06c87b5b8e76d1a6ed6",
        "verification": "2103d52fe7125a1b8bd05ab222c07441209a4bb653db52d117b7a42d26cbaebecdb5ac"
      }]
    }
  }
}
```


### 1.5获取指定账户最近的交易

请求参数

账户地址：APjD1exi6GrsQwMEz5LSbPj5f9KjXP9LdG

最近的交易记录数：10

```json
{
  "jsonrpc": "2.0",
  "method": "listtransactions",
  "params": ["APjD1exi6GrsQwMEz5LSbPj5f9KjXP9LdG",10],
  "id": 1
}
```
返回结果

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": [{
    "account": "zerowood",
    "address": "APjD1exi6GrsQwMEz5LSbPj5f9KjXP9LdG",
    "time": "1524642667",
    "timereceived": "1524643595",
    "height": 324868,
    "txid": "0xe0a86e2d39a1327f093f208bdde3034d8e659e5b1b3ac2acb770ee7a3756ed12",
    "confirmations": 29,
    "transactionfee": "0",
    "category": "receive",
    "amount": "55",
    "remoteaddress": "AG5nRuzxW2yjLb1K8c5UwQtrRnjQ6Wf24d"
  }, {
    "account": "zerowood",
    "address": "APjD1exi6GrsQwMEz5LSbPj5f9KjXP9LdG",
    "time": "1524642667",
    "timereceived": "1524643595",
    "height": 324868,
    "txid": "0xdd5498392081c4b260659d9c7cfe08acc878ce1bd84b0b655691bc64fbf1c427",
    "confirmations": 29,
    "transactionfee": "0",
    "category": "receive",
    "amount": "6",
    "remoteaddress": "AG5nRuzxW2yjLb1K8c5UwQtrRnjQ6Wf24d"
  }, {
    "account": "zerowood",
    "address": "APjD1exi6GrsQwMEz5LSbPj5f9KjXP9LdG",
    "time": "1524643269",
    "timereceived": "1524643595",
    "height": 324885,
    "txid": "0x5c53660a57906cb090726302dc00b77a5fc14fa13dd06e407b7d023c5a8e182a",
    "confirmations": 12,
    "transactionfee": "0",
    "category": "send",
    "amount": "12",
    "remoteaddress": "AG5nRuzxW2yjLb1K8c5UwQtrRnjQ6Wf24d"
  }, {
    "account": "zerowood",
    "address": "APjD1exi6GrsQwMEz5LSbPj5f9KjXP9LdG",
    "time": "1524643230",
    "timereceived": "1524643595",
    "height": 324883,
    "txid": "0x675de57e6f9c1dbe6a50ecb62df0bedc65372808fea58cce9f31da6661ba3b92",
    "confirmations": 14,
    "transactionfee": "0",
    "category": "send",
    "amount": "6",
    "remoteaddress": "AG5nRuzxW2yjLb1K8c5UwQtrRnjQ6Wf24d"
  }, {
    "account": "zerowood",
    "address": "APjD1exi6GrsQwMEz5LSbPj5f9KjXP9LdG",
    "time": "1524643019",
    "timereceived": "1524643595",
    "height": 324877,
    "txid": "0x36a0cf0266eb4dbdb98718e8ef06eaa00ea16dbde1c29e33f4597c6b57b28ad1",
    "confirmations": 20,
    "transactionfee": "0",
    "category": "receive",
    "amount": "12",
    "remoteaddress": "AG5nRuzxW2yjLb1K8c5UwQtrRnjQ6Wf24d"
  }]
}
```

### 1.6查询账户余额

请求参数

参数说明：

资产id：ceac4961fe81a783516519d263efe4b614777d427b2eccebd1bdb897b705edec

账户地址：APjD1exi6GrsQwMEz5LSbPj5f9KjXP9LdG

```json
{
  "jsonrpc": "2.0",
  "method": "getaccountbalance",
  "params": ["ceac4961fe81a783516519d263efe4b614777d427b2eccebd1bdb897b705edec","APjD1exi6GrsQwMEz5LSbPj5f9KjXP9LdG"],
  "id": 1
}
```
返回结果

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "balance": "55",
    "confirmed": "55"
  }
}
```

