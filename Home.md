### 欢迎使用 F.N.S 项目

------

本篇文档将详细讲述FNS相关内容，帮助开发人员快速安装部署FNS，并利用FNS与一个已存在的HyperLedger Fabric网络进行交互，包括但不限于安装链码、实例化链码、升级链码以及对链码发起交易和查询等功能。<br><br>
FNS将使用Docker来实现便捷的部署方式，其功能是根据对Fabric的理解总结出所需要的更便捷更高效的可视化后台管理方案，并提供Fabric网络访问交互的REST API，极大的降低了SDK应用层方面的开发门槛，让开发人员更加专注于业务层面的实现。<br>

------
**F.N.S** 是一个个人维护项目，提供了如下使用方式：

* [基本概念](https://github.com/aberic/fabric-net-server/wiki/Concept)
* [安装部署](https://github.com/aberic/fabric-net-server/wiki/Install)
* [HyperLedger Fabric网络交互](https://github.com/aberic/fabric-net-server/wiki/HyperLedger-Fabric%E7%BD%91%E7%BB%9C%E4%BA%A4%E4%BA%92)
    *  [配置联盟](https://github.com/aberic/fabric-net-server/wiki/HyperLedger-Fabric%E7%BD%91%E7%BB%9C%E4%BA%A4%E4%BA%92#%E9%85%8D%E7%BD%AE%E8%81%94%E7%9B%9F)
    *  [配置组织](https://github.com/aberic/fabric-net-server/wiki/HyperLedger-Fabric%E7%BD%91%E7%BB%9C%E4%BA%A4%E4%BA%92#%E9%85%8D%E7%BD%AE%E7%BB%84%E7%BB%87)
    *  [配置排序服务](https://github.com/aberic/fabric-net-server/wiki/HyperLedger-Fabric%E7%BD%91%E7%BB%9C%E4%BA%A4%E4%BA%92#%E9%85%8D%E7%BD%AE%E6%8E%92%E5%BA%8F%E6%9C%8D%E5%8A%A1)
    *  [配置节点服务](https://github.com/aberic/fabric-net-server/wiki/HyperLedger-Fabric%E7%BD%91%E7%BB%9C%E4%BA%A4%E4%BA%92#%E9%85%8D%E7%BD%AE%E8%8A%82%E7%82%B9%E6%9C%8D%E5%8A%A1)
    *  [配置CA](https://github.com/aberic/fabric-net-server/wiki/HyperLedger-Fabric%E7%BD%91%E7%BB%9C%E4%BA%A4%E4%BA%92#%E9%85%8D%E7%BD%AEca)
    *  [配置通道](https://github.com/aberic/fabric-net-server/wiki/HyperLedger-Fabric%E7%BD%91%E7%BB%9C%E4%BA%A4%E4%BA%92#%E9%85%8D%E7%BD%AE%E9%80%9A%E9%81%93)
    *  [配置链码](https://github.com/aberic/fabric-net-server/wiki/HyperLedger-Fabric%E7%BD%91%E7%BB%9C%E4%BA%A4%E4%BA%92#%E9%85%8D%E7%BD%AE%E9%93%BE%E7%A0%81)
    *  [配置对应链码访问的应用](https://github.com/aberic/fabric-net-server/wiki/HyperLedger-Fabric%E7%BD%91%E7%BB%9C%E4%BA%A4%E4%BA%92#%E9%85%8D%E7%BD%AE%E5%AF%B9%E5%BA%94%E9%93%BE%E7%A0%81%E8%AE%BF%E9%97%AE%E7%9A%84%E5%BA%94%E7%94%A8)
* [F.N.S API接口](https://github.com/aberic/fabric-net-server/wiki/api)
    *  [链码](https://github.com/aberic/fabric-net-server/wiki/api#%E9%93%BE%E7%A0%81%E6%8E%A5%E5%8F%A3%E7%94%A8%E4%BE%8B)
    *  [溯源](https://github.com/aberic/fabric-net-server/wiki/api#%E6%BA%AF%E6%BA%90%E6%8E%A5%E5%8F%A3%E7%94%A8%E4%BE%8B)
* [进阶使用](https://github.com/aberic/fabric-net-server/wiki/Advanced)
    * [应用](https://github.com/aberic/fabric-net-server/wiki/App)
    * [链码](https://github.com/aberic/fabric-net-server/wiki/chaincode)
        * [安装](https://github.com/aberic/fabric-net-server/wiki/chaincode#%E5%AE%89%E8%A3%85%E9%93%BE%E7%A0%81)
        * [实例化](https://github.com/aberic/fabric-net-server/wiki/chaincode#%E5%AE%9E%E4%BE%8B%E5%8C%96%E9%93%BE%E7%A0%81)
        * [升级](https://github.com/aberic/fabric-net-server/wiki/chaincode#%E5%8D%87%E7%BA%A7%E9%93%BE%E7%A0%81)
* [版本发行](https://github.com/aberic/fabric-net-server/wiki/Releases)

------

#### 问题反馈
在使用中有任何问题，欢迎反馈给我，可以用以下联系方式跟我交流
> * 通过关注微信订阅号`HLFStudy`并回复`fns`即可进入本项目交流群
> * 邮件：aberic@qq.com
> * 博客：http://www.cnblogs.com/aberic/



### 项目建议和分享

在使用/体验 F.N.S 管理Fabric网络时，希望它能成为您有力的工具，也希望您可以就平常的使用提出更多的开发建议和功能需求。在力所能及的条件下帮助宣传推广该项目，将会使得我有更加强大的开发动力来进一步完善项目及提高代码质量。<br><br>
再一次感谢您花费时间阅读这份文档，希望F.N.S能给您的项目带来帮助！

2018 年 07月 03日