## 配置链码服务

------

与配置联盟类似，进入通道列表界面并单击录入开始配置节点服务，结果如下图所示：<br><br>
![config](https://raw.githubusercontent.com/aberic/fabric-net-server/master/img/input_chaincode.png "配置")<br><br>
在通道列表中选择一个该链码已经加入的通道，并根据[HyperLedger Fabric网络交互](https://github.com/aberic/fabric-net-server/wiki/FabricNet)中的`对象新建字段部分释义`配置填写对应的值到待提交表单中。<br><br>
单击提交后即可在通道列表中看到刚才配置的链码，如下图所示。<br><br>
![config](https://raw.githubusercontent.com/aberic/fabric-net-server/master/img/chaincodes.png "配置")<br><br>
且首页模块图中也会显示出对应的链码数量，同时FNS会自动请求所有已添加链码的服务状态并显示出来，如下所示：<br><br>
![config](https://raw.githubusercontent.com/aberic/fabric-net-server/master/img/index_full.png "配置")<br><br>

继续阅读[F.N.S API接口](https://github.com/aberic/fabric-net-server/wiki/api)文档。