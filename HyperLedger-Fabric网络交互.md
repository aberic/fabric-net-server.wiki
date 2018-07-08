## 对象字段部分释义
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

------
## 配置联盟
------

顶部导航中选择组件，如下图：<br><br>
![choose league](https://raw.githubusercontent.com/aberic/fabric-net-server/master/img/enter_league.png "选择联盟")<br><br>
单击联盟进入联盟列表界面<br><br>
![league list](https://raw.githubusercontent.com/aberic/fabric-net-server/master/img/leagues.png "联盟列表")<br><br>
单击右侧录入，进入联盟配置界面，并键入联盟名称，如：`league`，单击提交配置联盟，如下图所示：<br><br>
![league config](https://raw.githubusercontent.com/aberic/fabric-net-server/master/img/input_league.png "联盟配置")<br><br>
最终在联盟列表及首页可以看到已经成功配置了一个联盟进入FNS后台，如下2图所示：<br><br>
![league list](https://raw.githubusercontent.com/aberic/fabric-net-server/master/img/leagues2.png "联盟列表")<br><br>
![index](https://raw.githubusercontent.com/aberic/fabric-net-server/master/img/index_league.png "首页")<br><br>

------
## 配置组织
------

与配置联盟类似，进入组织列表界面并单击录入开始配置组织，结果如下图所示：<br><br>
![config](https://raw.githubusercontent.com/aberic/fabric-net-server/master/img/input_org.png "配置")<br><br>
在联盟列表中选择一个该组织已经加入的联盟，并根据[HyperLedger Fabric网络交互](https://github.com/aberic/fabric-net-server/wiki/FabricNet)中的`对象新建字段部分释义`配置填写对应的值到待提交表单中。<br><br>
TLS请根据自身搭建的Fabric网络实际情况来选择是否启用。<br><br>
组织加密配置是指创建Fabric网络时生成的一个名为crypto-config目录，其目录树状图如下：<br><br>
![crypto-config](https://raw.githubusercontent.com/aberic/fabric-net-server/master/img/crypto_config.png "配置")<br><br>
将crypto-config目录压缩至crypto-config.zip压缩包内，随后将crypto-config.zip上传至组织加密配置中，如下图所示：<br><br>
![crypto-config](https://raw.githubusercontent.com/aberic/fabric-net-server/master/img/org_input_zip.png "配置")<br><br>
单击提交后即可在组织列表中看到刚才新建的组织，且首页模块图中也会显示出对应的组织数量。<br><br>

------
## 配置排序服务
------

与配置联盟类似，进入排序服务列表界面并单击录入开始配置排序服务，结果如下图所示：<br><br>
![config](https://raw.githubusercontent.com/aberic/fabric-net-server/master/img/input_orderer.png "配置")<br><br>
在联盟列表中选择一个该排序服务已经加入的组织，并根据[HyperLedger Fabric网络交互](https://github.com/aberic/fabric-net-server/wiki/FabricNet)中的`对象新建字段部分释义`配置填写对应的值到待提交表单中。<br><br>
单击提交后即可在排序服务列表中看到刚才配置的排序服务，如下图所示。且首页模块图中也会显示出对应的排序服务数量。<br><br>
![config](https://raw.githubusercontent.com/aberic/fabric-net-server/master/img/orderers.png "配置")<br><br>

------
## 配置节点服务
------

与配置联盟类似，进入节点服务列表界面并单击录入开始配置节点服务，结果如下图所示：<br><br>
![config](https://raw.githubusercontent.com/aberic/fabric-net-server/master/img/input_peer.png "配置")<br><br>
在联盟列表中选择一个该节点已经加入的组织，并根据[HyperLedger Fabric网络交互](https://github.com/aberic/fabric-net-server/wiki/FabricNet)中的`对象新建字段部分释义`配置填写对应的值到待提交表单中。<br><br>
单击提交后即可在节点列表中看到刚才配置的节点，如下图所示。且首页模块图中也会显示出对应的节点数量。<br><br>
![config](https://raw.githubusercontent.com/aberic/fabric-net-server/master/img/peers.png "配置")<br><br>

------
## 配置通道
------

与配置联盟类似，进入通道列表界面并单击录入开始配置节点服务，结果如下图所示：<br><br>
![config](https://raw.githubusercontent.com/aberic/fabric-net-server/master/img/input_channel.png "配置")<br><br>
在联盟列表中选择一个该通道已经加入的节点，并根据[HyperLedger Fabric网络交互](https://github.com/aberic/fabric-net-server/wiki/FabricNet)中的`对象新建字段部分释义`配置填写对应的值到待提交表单中。<br><br>
单击提交后即可在通道列表中看到刚才配置的通道，如下图所示。且首页模块图中也会显示出对应的节点数量。<br><br>
![config](https://raw.githubusercontent.com/aberic/fabric-net-server/master/img/channels.png "配置")<br><br>

------
## 配置链码
------

与配置联盟类似，进入链码列表界面并单击录入开始配置节点服务，结果如下图所示：<br><br>
![config](https://raw.githubusercontent.com/aberic/fabric-net-server/master/img/input_chaincode.jpg "配置")<br><br>
在通道列表中选择一个该链码已经加入的通道，并根据[HyperLedger Fabric网络交互](https://github.com/aberic/fabric-net-server/wiki/FabricNet)中的`对象新建字段部分释义`配置填写对应的值到待提交表单中。<br><br>
当选择`允许任意网络访问`时，即请求参数无需配置`key`，测试时可以启用此选项。当拒绝任意网络访问时，则必须在当前链码下新建应用，并且在访问链码的请求中必须持有该应用的`key`才能访问通过。<br><br>
单击提交后即可在通道列表中看到刚才配置的链码，如下图所示。<br><br>
![config](https://raw.githubusercontent.com/aberic/fabric-net-server/master/img/chaincodes.png "配置")<br><br>
且首页模块图中也会显示出对应的链码数量，同时FNS会自动请求所有已添加链码的服务状态并显示出来，如下所示：<br><br>
![config](https://raw.githubusercontent.com/aberic/fabric-net-server/master/img/index_full.png "配置")<br><br>

继续阅读[F.N.S API接口](https://github.com/aberic/fabric-net-server/wiki/api)文档。