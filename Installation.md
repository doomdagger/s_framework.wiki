###准备
s_framework需要[Apache Tomcat 7.0.53](http://tomcat.apache.org/download-70.cgi)和[Maven 3.2](http://apache.fayea.com/apache-mirror/maven/maven-3/3.2.1/binaries/apache-maven-3.2.1-bin.zip)，可点击链接直接下载。Tomcat需要依据系统信息选择下载版本，例如X32和X64，请勿下载错误版本。

###获得项目
运行`git clone https://github.com/doomdagger/s_framework.git`获取一份项目的拷贝，这不是强制性的，通过点击github提供的`download zip`或者在release面板中选择一个发行版本下载也是可以的。

###在Eclipse中配置maven
> 如果没有Eclipse，点击[这里](http://download.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/keplersr2)下载最新版本。Eclipse分为X32和X64版本，请勿下载错误版本。
1. 打开Eclipse，在菜单栏中，点击`Window -> Preferences`打开偏好设置面板。
2. 在面板的左侧的filter文本框中输入`maven`筛选列表，得到如下界面。