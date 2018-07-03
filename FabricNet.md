#### 对象新建字段部分释义
league、org、orderer、peer、channel及chaincode中后台创建所需的字段有如下表中释义：
<br>

| Params                       | Description                  | Map                                                                                                                                                                                               |
| :--                          | :--                          | :--                                                                                                                                                                                               |
| ORG_NAME                     | 节点所属组织名称               | 参见[crypto-config](https://github.com/aberic/fabric-sdk-container/blob/master/yaml_config_from/crypto-config.yaml)文件中 -> PeerOrgs-Name                                                          |
| ORG_TLS                      | 节点是否开启TLS                | 根据自身创建网络情况选择true或false                                                                                                                                                                   |
| ORG_USERNAME                 | 节点所属组织用户名称            | 参见[crypto-config](https://github.com/aberic/fabric-sdk-container/tree/master/crypto-config/peerOrganizations/org1.example.com/users)目录下的两个用户，默认配置中选择的Admin                           |
| ORG_CRYPTO_CONFIG_DIR        | 映射到容器中的crypto-config目录 | 即[crypto-config](https://github.com/aberic/fabric-sdk-container/tree/master/crypto-config/peerOrganizations/org1.example.com/users)目录                                                           |
| ORG_MSP_ID                   | 节点所属组织ID                 | 参见[configtx](https://github.com/aberic/fabric-sdk-container/blob/master/yaml_config_from/configtx.yaml)文件中 -> Organizations-&Org1-Name                                                         |
| ORG_DOMAIN_NAME              | 节点所属组织域名名称            | 参见[crypto-config](https://github.com/aberic/fabric-sdk-container/blob/master/yaml_config_from/crypto-config.yaml)文件中 -> PeerOrgs-Domain                                                        |
| ORG_ORDERER_DOMAIN_NAME      | 节点所属排序服务域名名称         | 参见[crypto-config](https://github.com/aberic/fabric-sdk-container/blob/master/yaml_config_from/crypto-config.yaml)文件中 -> OrdererOrgs-Domain                                                     |
| ORDERER_NAME                 | 排序服务名称                   | 参见[configtx](https://github.com/aberic/fabric-sdk-container/blob/master/yaml_config_from/configtx.yaml)文件中 -> Orderer-Addresses                                                                 |
| ORDERER_LOCATION             | 排序服务访问路径                | 根据自身设置实际情况修改，一般为`grpc://host:port`的格式                                                                                                                                                |
| PEER_NAME                    | 节点服务域名名称                | 参见[crypto-config](https://github.com/aberic/fabric-sdk-container/tree/master/crypto-config/peerOrganizations/org1.example.com/peers)目录下的节点域名列表                                            |
| PEER_EVENT_HUB_NAME          | 节点服务事件域名名称            | 同上                                                                                                                                                                                                |
| PEER_LOCATION                | 节点服务路径                   | 根据自身设置实际情况修改，一般为`grpc://host:port`的格式                                                                                                                                                |
| PEER_EVENT_HUB_LOCATION      | 节点服务事件路径                | 根据自身设置实际情况修改，一般为`grpc://host:port`的格式                                                                                                                                                |
| PEER_IS_EVENT_LISTENER       | 节点所属组织名称                | 根据自身需求选择是否监听回调服务                                                                                                                                                                       |
| CHANNEL_NAME                 | 自行创建的通道名称              | 如：`peer channel create -o orderer.example.com:7050 -c mychannel -t 50 -f ./channel-artifacts/mychannel.tx` 命令所创建的mychannel                                                                   |
| CHAINCODE_NAME               | 智能合约名称                   | 如：`peer chaincode install -n testcc -p github.com/hyperledger/fabric/aberic/chaincode/go/chaincode_example02 -v 1.0 `命令所创建的testcc                                                            |
| CHAINCODE_PATH               | 智能合约路径                   | 如：`peer chaincode install -n testcc -p github.com/hyperledger/fabric/aberic/chaincode/go/chaincode_example02 -v 1.0 `命令中的github.com/hyperledger/fabric/aberic/chaincode/go/chaincode_example02 |
| CHAINCODE_VERSION            | 智能合约版本                   | 如：`peer chaincode install -n testcc -p github.com/hyperledger/fabric/aberic/chaincode/go/chaincode_example02 -v 1.0 `命令中的1.0                                                                   |
| CHAINCODE_PROPOSAL_WAIT_TIME | 单个提案请求超时时间以毫秒为单位  | 默认90000                                                                                                                                                                                           |
| CHAINCODE_INVOKE_WAIT_TIME   | 事务等待时间以秒为单位           | 默认120                                                                                                                                                                                            |

<br>

**API参考**

| Method | REST API             | Description                 |
| :--:   | :--                  | :--                         |
| POST   | /state/invoke        | 执行智能合约                  |
| POST   | /state/query         | 查询智能合约                  |
| POST   | /trace/hash          | 根据交易hash查询区块           |
| POST   | /trace/number        | 根据交易区块高度查询区块        |
| POST   | /trace/txid          | 根据交易ID查询区块             |
| GET    | /trace/info/{id}     | 根据当前智能合约id查询当前链信息 |

如果有SaaS/BaaS服务的紧急需求，可以自行参考[v0.1](https://github.com/abericyang/fabric-net-server/tree/0.1)中的方案来解决。
<br>