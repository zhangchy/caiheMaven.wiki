# 1.下载nexus 
   http://www.sonatype.org/nexus/go 
#2.安装
   解压即可：D:\software\nexus-2.8.1-01-bundle
            nexus-2.8.1-01
            sonatype-work
#3.配置环境变量
    NEXUS_HOME=D:\software\nexus-2.8.1-01-bundle\nexus-2.8.1-01
    系统 PATH 中 添加 %NEXUS_HOME%\bin\jsw\windows-x86-64
#4.运行
     nexus start | stop
#5.操作
      进入Nexus管理界面
      http://localhost:8081/nexus 
      管理员 
          账号:admin 
          密码:admin123 

       部署用户： 
           deployment 
           deployment123 

       匿名用户：
#6.Nexus主要仓库说明
      仓库类型：
          group组：将几个仓库组织在一起
          hosted:宿主；（即包是自己的）
          proxy：代理（本地服务器中存储的是别人的包）
          virtual:虚拟（？？）
      仓库划分：
          3rd party:无法从公共仓库获得的第三方发布版本的构建仓库
          Central:用来代理maven中央仓库发布版本构建的仓库
          ........  
#7.apache maven配置
        