### 配置组织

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

继续阅读[配置排序服务](https://github.com/aberic/fabric-net-server/wiki/OrdererConfig)文档。