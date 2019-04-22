# 写在前面的话
关于写一个代码覆盖率系统的想法从很早以前就萌生了，大概在14年左右就开始探索研究，后来由于种种原因一直搁浅，直到去年参加MTSC大会，看见大家已经把代码覆盖率广泛的应用在了日常的测试中，而且功能做的非常完善（可惜不开源），于是决定利用一些业余时间把以前的想法重新实现一下，也算圆自己一个多年前的小梦。
# 假如
假如你负责测试的是一个非常非常重要的系统,假如你写了很多很多条测试用例,假如你认认真真的一丝不苟的，执行了很多遍很多遍，那么我问你你敢拍着胸脯说，上吧！放心的上吧!功能我都已经测全了，肯定不会回滚。即使你说了也会是心虚的吧！。那么有什么数据可以证明这些用例，这么多遍一丝不苟的执行，是否测全了核心功能，还有哪些功能是遗漏的呢！mangosteen会告诉你。

# mangosteen系统
mangosteen系统是基于jacoco的on the fly 进行的开发，当你在页面上进行了一些操作时，就会在系统上清晰的看到，这些操作都执行过了哪些行代码，还有哪些行代码没有被执行。这时你就敢真的拍着胸脯说，老大，你看这些代码都被执行过了，放心上线吧！关于原理和报告怎么看，报告颜色代表什么意义。我也不多介绍了，度娘有很多详细的篇幅说明，下面我就介绍一些mangosteen的简单功能。
## mangosteen登陆
![login](https://github.com/guochangxie/mangosteen/blob/master/src/main/resources/static/images/icon/login.png)
## mangosteen项目管理
![](https://github.com/guochangxie/mangosteen/blob/master/src/main/resources/static/images/icon/project1.png)
## mangosteen项目构建
![](https://github.com/guochangxie/mangosteen/blob/master/src/main/resources/static/images/icon/build.png)
## mangosteen覆盖率重置
![](https://github.com/guochangxie/mangosteen/blob/master/src/main/resources/static/images/icon/reset.png)
## mangosteen覆盖率查看
![](https://github.com/guochangxie/mangosteen/blob/master/src/main/resources/static/images/icon/report.png)
## mangosteen环境搭建
mangosteen 使用springboot开发，只需clean package -Dmaven.test.skip打成jar包，nohup执行即可

被监测tomcat配置：下载jacocoAgent.jar 放到tomcat lib目录，修改catalina.sh 文件加入JAVA_OPTS='-javaagent:$CATALINA_HOME/lib/jacocoagent.jar=output=tcpserver,address=*,port=8888,includes=com.pay.*'

# 使用
1.请修改SvnManager和GitRepositoryImpl中的用户名密码;

2.mangosteen.js中WebSocket的地址，此地址是为了查看构建时日志，需改为服务器部署的真实IP

# 联系我
感兴趣的朋友可以加Q290984567交流