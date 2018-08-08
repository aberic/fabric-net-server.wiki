## 版本历史
<br>

| version                                                                  | Description                                                                                |
| :--                                                                      | :--                                                                                        | 
| [v0.1](https://github.com/aberic/fabric-net-server/tree/0.1)             | 无数据库版，适合轻量级的Fabric平台应用。                                                        | 
| [v0.2](https://github.com/aberic/fabric-net-server/tree/0.2)             | 含关系型数据库版，适合单服务管理多Fabric网络。                                                   |
| [v1.0-alpha](https://github.com/aberic/fabric-net-server/tree/1.0-alpha) | 提供Docker容器服务，方便SDK快速部署。<br>此版本为单排序服务及单节点服务配置，符合绝大部分需求。            |
| [v1.0-beta](https://github.com/aberic/fabric-net-server/tree/1.0-beta)   | 新增支持多服务节点。                                                                           | 
| [v1.0-beta2](https://github.com/aberic/fabric-net-server/tree/1.0-beta2) | 修复重新新增组织、排序服务和节点服务的bug；<br>提供更新组织、排序服务和节点服务的接口；<br>新增Swagger2文档支持。|
| [v1.0-beta3](https://github.com/aberic/fabric-net-server/tree/1.0-beta3) | 删除docker-sdk.yaml环境变量配置；<br>取消hash标识；<br>细化Fabric网络及数据库结构，简化启动脚本。|
| [v1.0-RC1](https://github.com/aberic/fabric-net-server/tree/1.0-RC1)     | 提供后台视图服务，结构解耦度高，相对灵活，需部署多镜像                                              |
| [v1.0-RC2](https://github.com/aberic/fabric-net-server/tree/1.0-RC2)     | 新增链码安装、实例化功能，结构增加耦合，部署难度降低                                               |
| [v1.0-RC3](https://github.com/aberic/fabric-net-server/tree/1.0-RC3)     | 新增链码升级功能；<br>新增简版用户登录管理；<br>更换视图为开源模板，优化界面内说明部分                         |
| [v1.0-RC4](https://github.com/aberic/fabric-net-server/tree/1.0-RC4)     | 新增链码请求权限控制；<br>修复升级链码会导致删除链码的bug                         |
| [v1.0-RC5](https://github.com/aberic/fabric-net-server/tree/1.0-RC5)     | 新增联盟版本管理，临时兼容1.2请求访问；<br>修复链码接口中获取组织对象错误bug；<br>修复区块高度小于10导致为负的bug；<br>修复请求数据字段不对应bug |
| [v1.0-RC6](https://github.com/aberic/fabric-net-server/tree/1.0-RC6) | 组织配置上传简化，精准定位；<br>新增自定义CA管理；<br>修复接口外部无法调用的bug；<br>移除非必须参数如组织名称等；<br>通道支持同步区块消息及回调；<br>链码支持事件管理及回调；<br>首页交易记录更替为全局区块记录；<br>首页模块新增CA及应用；<br>修订部分文字描述。 |

<br>

## 版本说明
1、如有源码需求的，可以参阅[v0.1](https://github.com/abericyang/fabric-net-server/tree/0.1)或含MySQL数据库的[v0.2](https://github.com/abericyang/fabric-net-server/tree/0.2)版本。
<br>
2、从[v1.0-RC](https://github.com/aberic/fabric-net-server/tree/1.0-RC1)开始提供后台视图服务，之前的beta版仅提供接口方案。
<br>
3、如有二次开发需求，建议以[v0.1](https://github.com/abericyang/fabric-net-server/tree/0.1)为蓝本。