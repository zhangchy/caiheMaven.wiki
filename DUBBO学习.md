#Dubbo:
	开源的框架。
Dubbo是一种分布式的服务框架，致力于提供高性能和透明化的RPC远程服务调用方案。（RPC的主要功能目标是让构建分布式计算（应用）更容易，在提供强大的远程调用能力的同时不损失本地调用的语义简洁性）。
Dubbo提供了很多协议，Dubbo协议、RMI协议、Hessian协议。
#Zookeeper：
	作为dubbo服务的注册中心。
Dubbo、zookeeper、spring mvc
	<!—消费方应用名，用于计算依赖关系，不是 -->
	<dubbo:application name="qf-product-provider" owner="indra" organization="qianfan"/>
<!-- zookeeper注册服务地址-->
	<dubbo:registry address="${service.registry.url}" timeout="10000"/>
	<!-- 扫描注解包路径，多个包用逗号分隔，不填pacakge表示扫描当前ApplicationContext中所有的类 -->
	<dubbo:annotation package="com.qf.product.service" />
	<dubbo:protocol name="dubbo" serialization="hessian2" />
	<dubbo:monitor protocol="registry"/>
	<dubbo:service interface="com.qf.product.api.RuleApi" ref="RuleService"  protocol="dubbo" timeout="50000" connections="2"/>
