## 链码接口用例
------
### 执行智能合约
<br>该智能合约以[chaincode_example02.go](https://github.com/aberic/fabric-sdk-container/blob/master/chaincode_example02/chaincode_example02.go)为例。<br>
请求方式：POST<br>
请求接口：http://ip:port/state/invoke<br>
请求参数：
```json
{
   "id": "1",
   "strArray": ["invoke", "a", "b", "1"]
}

```
请求结果：
```json
{
	"code": 200,
	"txid": "49eb3c9556029951e9a58414b8a752cf3720663b0252f21d2b3c34f439a93d15"
}
```
------
### 查询智能合约
<br>该智能合约以[chaincode_example02.go](https://github.com/aberic/fabric-sdk-container/blob/master/chaincode_example02/chaincode_example02.go)为例。<br>
请求方式：POST<br>
请求接口：http://ip:port/state/query<br>
请求参数：
```json
{
   "id": "1",
   "strArray": ["query", "a"]
}
```
请求结果：
```json
{
	"code": 200,
	"data": "-1",
	"txid": "88741ad952662e4b13361ea68196fb346dbd53dea8e27f4862f5eb8518975b09"
}
```
<br><br>
继续阅读[溯源](https://github.com/aberic/fabric-net-server/wiki/trace)文档。