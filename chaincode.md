## 链码
本文档中对链码的基本操作有安装、实例化及升级。<br>

------
## 安装链码
------

与配置联盟类似，进入链码列表界面并单击安装开始配置节点服务，结果如下图所示：<br><br>
![chaincode](https://raw.githubusercontent.com/aberic/fabric-net-server/master/img/chaincode_install.png "配置")<br><br>
在通道列表中选择一个该链码已经加入的通道，写入一个在当前通道中并未安装过的链码名称，如：testcc6。版本号自定义即可。<br><br>
上传一份由链码文件及背书策略文件一起打包的zip压缩文件，如下图示意：<br><br>
![chaincode](https://raw.githubusercontent.com/aberic/fabric-net-server/master/img/chaincode_install_zip.png "配置")<br><br>
最终上传的是将chaincode_example02-6整个目录压缩后的chaincode_example02-6.zip文件。<br><br>
在chaincode_example02-6目录中包含有一个以`.go`结尾的链码文件和一个**固定名称**为`policy`的背书YAML。<br><br>
链码学习可自行参考官网教程，关于`policy.yaml`背书文件，其基本格式如下：<br>
```yaml
# 背书策略demo
identities:  # 列出要在策略中使用的角色
    user1: {"role": {"name": "member", "mspId": "Org1MSP"}} # 在组织mspId为Org1MSP中为member的角色
    user2: {"role": {"name": "member", "mspId": "Org2MSP"}}
    admin1: {"role": {"name": "admin", "mspId": "Org1MSP"}} # 为admin的角色
    admin2: {"role": {"name": "admin", "mspId": "Org2MSP"}}

policy: # 以分组形式显示一个扁平化背书策略
    1-of: # 任意一组背书签名均为<n>-of这样的格式，其中<n>可以为2、3、4等任意数字，最终如2-of、3-of等
      - 1-of:
        - signed-by: "user1" # 参考上述对identities的定义
        - signed-by: "admin1"
      - 1-of:
        - signed-by: "user2"
        - signed-by: "admin2"
```
在`policy.yaml`中定义好参与背书的角色，随后在下面策略中指定每一次链码执行需要的背书角色，`<n>`表示其中任意之n个角色背书即可写入区块。<br><br>
如果该链码在该通道下已经被实例化过了，则不需要勾选实例化操作，直接单击提交执行安装即可。或者在本步中不执行实例化操作，等待后面的步骤中再额外进入实例化操作。<br><br>
实例化接口参数如文本框中占位符的隐语所示，当实例化链码时，链码需要传入一个字符串数组作为参数，这个数组可以为空。所以在实例化接口参数中可以输入一个以半角逗号分隔的字符串数组，如：`a,1500,b,5100`。上图中已经给出案例。<br><br>
点击提交，需要等待大约两分钟左右，待安装成功后会自动跳转到下图所示链码列表中：<br><br>
![chaincodes](https://raw.githubusercontent.com/aberic/fabric-net-server/master/img/chaincode_installed.png "链码列表")<br><br>
可以看到一个名为`testcc6`的链码已经被成功安装且实例化，接下来可以对该链码进行测试，检查是否安装成功。<br><br>
选择验证，进入测试界面，如下图所示：<br><br>
![chaincode test](https://raw.githubusercontent.com/aberic/fabric-net-server/master/img/app_chaincode_test.jpg "链码测试")<br><br>
在接口参数中输入`query,a`查询刚才安装并实例化的链码中a的参数是否正确，单击提交，最终执行结果如下图所示：<br><br>
![chaincode tested](https://raw.githubusercontent.com/aberic/fabric-net-server/master/img/app_chaincode_test_result.png "链码测试")<br><br>

------
## 实例化链码
------

实例化链码一般情况下无需用到，即在安装链码的时候勾选同时执行实例化操作并写入初始化参数即可，没有必要先安装后实例化。<br><br>
但鉴于一些特殊的情况，比如在编写安装内容的时候，暂时无法确定具体的实例化参数，此时，可以选择先行安装链码，待最终确定好计划实例化的参数值后再进入实例化界面进行实例化链码操作，具体如下图所示：<br><br>
![instantiate](https://raw.githubusercontent.com/aberic/fabric-net-server/master/img/chaincode_instantiate.png "实例化链码")<br><br>
后续测试操作可参考上一步安装链码中最后说明里的进行。<br><br>

------
## 升级链码
------

升级链码算是一个比较常用的操作，进入链码列表界面并单击链码列表中指定链码后的升级按钮开始配置节点服务，结果如下图所示：<br><br>
![upgrade](https://raw.githubusercontent.com/aberic/fabric-net-server/master/img/chaincode_upgrade.png "升级链码")<br><br>
升级需要等待大约两分钟左右，待升级成功后会自动跳转到链码列表中，后续测试操作可参考安装链码中最后说明里的进行。