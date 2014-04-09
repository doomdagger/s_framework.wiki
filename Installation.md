准备
=====
s_framework需要[Apache Tomcat 7.0.53](http://tomcat.apache.org/download-70.cgi)和[Maven 3.2](http://apache.fayea.com/apache-mirror/maven/maven-3/3.2.1/binaries/apache-maven-3.2.1-bin.zip)，可点击链接直接下载。Tomcat需要依据系统信息选择下载版本，例如X32和X64，请勿下载错误版本。下载完成后解压，依据喜好放在系统的任意路径。
***
获得项目
=======
运行`git clone https://github.com/doomdagger/s_framework.git`获取一份项目的拷贝，这不是强制性的，通过点击github提供的`download zip`或者在release面板中选择一个发行版本下载也是可以的。
***
在Eclipse中配置maven
===================
> 如果没有Eclipse，点击[这里](http://download.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/keplersr2)下载最新版本。Eclipse分为X32和X64版本，请勿下载错误版本。

1. 打开Eclipse，在菜单栏中，点击`Window -> Preferences`打开偏好设置面板。
2. 在面板的左侧的filter文本框中输入`maven`筛选列表，找到`Maven -> Installations`得到如下界面。
![maven 配置面板](http://git.oschina.net/uploads/images/2014/0409/085830_8850ef1c_72755.jpeg)
3. 点击右侧的`Add`，弹出一个对话框，找到`maven`的根目录，点击`确定`，如下。
![我的maven跟目录路径](http://git.oschina.net/uploads/images/2014/0409/090339_fb737c98_72755.jpeg)
4. 配置好`maven installation`后，点击左侧`Maven -> User Settings`，点击`Browse`。
![browse](http://git.oschina.net/uploads/images/2014/0409/090744_a30fdaca_72755.jpeg)
5. 仍然是一个文件对话框，找到`maven`根目录下的`conf`文件夹中的`settings.xml`,点击打开。
![maven配置](http://git.oschina.net/uploads/images/2014/0409/090957_ca1e997c_72755.jpeg)
6. 此时配置文件路径已经更新，点击`open file`。
![open file](http://git.oschina.net/uploads/images/2014/0409/091121_7f540f36_72755.jpeg)
7. 点击`ok`退出`Preferences`面板，此时Eclipse已经为你打开了`settings.xml`，请点击下载我为你提供的[se
ttings.xml](http://git.oschina.net/jetinbrain/erp/attach_files/download?i=1718&u=http%3A%2F%2Ffiles.git.oschina.net%2Fgroup1%2FM00%2F00%2F12%2FcHwGbFNEoHeADWU4AAAtJJBj7eE654.xml%3Ftoken%3D2c356ae0f1b423a39b05bb33939c61b0%26ts%3D1397006469%26filename%3Dsettings.xml)，将其中的内容全部覆盖Eclipse中打开的`settings.xml`，并保存。
8. 回到`Preferences`面板中的`Maven -> User Settings`，点击右侧的`Update Settings`按钮。
![update settings](http://git.oschina.net/uploads/images/2014/0409/091756_9fd11f9b_72755.jpeg)
9. maven配置完成。

***
###配置Tomcat

1. 打开`Preferences`面板，在filter文本框中输入`server`，找到`Server -> Runtime Environment`，点击后，得到如下的界面。
![server](http://git.oschina.net/uploads/images/2014/0409/092658_cc8351d1_72755.jpeg)
2. 点击右侧的`Add`，弹出如下对话框，选择`Apache -> Apache Tomcat 7.0`，并勾选`create local server`，点击下一步。
![tomcat](http://git.oschina.net/uploads/images/2014/0409/093029_27720419_72755.jpeg)
3. 点击browse找到tomcat根目录后确定，其他字段无需改动，完成后的界面如下。
![tomcat directory](http://git.oschina.net/uploads/images/2014/0409/093231_48126caa_72755.jpeg)
4. 点击finish后，回到偏好设置面板，点击`ok`退出面板，tomcat已经添加到Eclipse中。如果没有`server`面板，可以切换到`Java EE`视图，切换方式：`Window -> Open Perspective -> Other`,找到`Java EE`后点击`ok`即可。
![tomcat server](http://git.oschina.net/uploads/images/2014/0409/093532_e6d30c55_72755.jpeg)
5. 此时，在右侧的`Project Explorer`面板也应当出现了`Servers`这个配置文件夹，展开后，如下：
![server config](http://git.oschina.net/uploads/images/2014/0409/093909_ea73b768_72755.jpeg)
6. 打开`server.xml`,在最下方的`<Host></Host>`标签中，添加上此行：
```
<Context docBase="D:\\Developer\\extjs" path="/extjs" reloadable="true"/>
```
其中`docBase`的路径值是你的电脑中`extjs`的根目录，可能与我的电脑不同，请作修改，改好的`server.xml`应为下图：
![server.xml](http://git.oschina.net/uploads/images/2014/0409/094222_06d8e789_72755.jpeg)
7. 保存`server.xml`,tomcat至此配置完成。

***

###导入项目

1. `File -> Import`，找到`Maven -> Existing Maven Projects`，通过browse找到项目路径，点击ok，此时应保证电脑联网，耐心等待maven准备项目，完成后，界面应为下图：
![project](http://git.oschina.net/uploads/images/2014/0409/094814_02d1ba00_72755.jpeg)
2. 点击`finish`后，项目已经导入到Eclipse中，但是maven需要下载依赖，请耐心等待，如果想要查看maven下载进度，需要打开`Progress view`, 打开方法: `Window -> Show View -> Other`, 找到`General -> Progress`后，点击OK。
![show view](http://git.oschina.net/uploads/images/2014/0409/095059_3be8e4f2_72755.jpeg)
3. 待maven下载依赖完成后，项目导入已经完成。

***

###配置项目

只需下载我为你提供的[project-custom.properties](http://files.git.oschina.net/group1/M00/00/12/cHwGbFNEqGmAfWS1AAABet1Eyxc.proper?token=41bb81bba952e04354f6ebd5962ba0fd&ts=1397008489&filename=project-custom.properties)，并放在`src/main/resources`的根目录下即可。
![config project](http://git.oschina.net/uploads/images/2014/0409/095348_425f4116_72755.jpeg)



