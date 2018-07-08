## 配置应用
------

进入链码列表界面并单击链码列别中`应用`开始配置应用服务，结果如下图所示：<br><br>
![config](https://raw.githubusercontent.com/aberic/fabric-net-server/master/img/apps.png "配置")<br><br>
单击右上角新建应用来新增一个可提供网络访问权限的应用，应用名称自定义，是否启用该应用是指该应用对当前链码访问的准入状态。类下图所示：<br><br>
![config](https://raw.githubusercontent.com/aberic/fabric-net-server/master/img/input_app.png "配置")<br><br>
新增应用完成后，可以在当前链码应用列表查看到新增的应用，并可进行编辑、刷新及删除等操作。当执行刷新后，该链码会重新分配给当前应用一个新的`key`，当`key`没有外泄时，无需执行此操作，以免引发不必要的麻烦，新列表页视图如下：<br><br>
![config](https://raw.githubusercontent.com/aberic/fabric-net-server/master/img/app_refresh.png "配置")<br><br>
此时可以对链码进行测试，测试过程请参考[链码安装](https://github.com/aberic/fabric-net-server/wiki/chaincode#%E5%AE%89%E8%A3%85%E9%93%BE%E7%A0%81)。<br><br>
有所不同的地方是，当对链码或溯源进行请时，根据当前链码入网准入选项以及当前应用的启用情况进行判断是否需要加入`key`参数以完成整个网络的访问。<br><br>

继续阅读[链码](https://github.com/aberic/fabric-net-server/wiki/chaincode)文档。