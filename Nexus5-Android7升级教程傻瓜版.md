
Nexus 5、Nexus 7大限已过将不会获得Android 7.0更新

今年6月，Google在Nexus装置的官方站点支持页面，详细列出了产品的End-of-Life（EOL）期限，EOL期限的作用就是让消费者和用户知道厂方对产品提供支持的终结日期。日前正式对外开放的Android 7.0 Nougat，很多Nexus 5手机和Nexus 7用户都期待系统更新，然而他们可能不知道装置已经分别在2015年7月和10月过了EOL期限。

由于Google官方停止了对Nexus5的升级支持，没有官方的升级包，所以我们这里只能采用的第三方的升级包


此次的升级方法是在windowns上进行操作

1、首先下载完整的刷机工具Fastboot，并解压
下载地址：
2、下载Android7的rom包，并解压
 http://forum.xda-developers.com/google-nexus-5/development/rom-fake-nexus-rom-nexus-5-t3466736

3、把解压后rom包中的文件，全部拷到fastboot目录下

4、升级前的准备工作
     1、把手机通过usb连接到电脑上
     2、关机
     3、在关机的情况下，同时按下音量下键及开机键，直到出现以下界面为止
     

5、通过cmd控制台进入到fastboot的根目录
E:\>cd E:\platform-tools

6、通过指令查看手机是否连接上电脑
E:\platform-tools>fastboot devices
02ef1dca08e6a7c6        fastboot
如果没有手机列表，则表示连接失败，看看是不是驱动没有装好，建议在刷机的过程中只插一个手机，避免造成一些未知的错误

7、擦除boot
E:\platform-tools>fastboot erase boot
erasing 'boot'...
OKAY [  0.150s]
finished. total time: 0.153s

8、擦除system
E:\platform-tools>fastboot erase system
erasing 'system'...
OKAY [  1.091s]
finished. total time: 1.092s

当然，在此时你也可以擦除userdata及recovery，但是你在擦除前你要确保，你的文件中有userdata.img、recovery.img镜像文件，如果没有这些文件，你擦除后就不能写入了，所以先要检查一下有没有这两个文件，再进行操作，大部分情况下是不需要更新这两个文件的，如果需要擦除，命令如下：
E:\platform-tools>fastboot erase userdata
erasing 'userdata'...
OKAY [  1.091s]
finished. total time: 1.092s

E:\platform-tools>fastboot erase recovery
erasing 'recovery'...
OKAY [  1.091s]
finished. total time: 1.092s


9、刷入root.img
E:\platform-tools>fastboot flash boot boot.img
sending 'boot' (9508 KB)...
OKAY [  0.407s]
writing 'boot'...
OKAY [  0.806s]
finished. total time: 1.219s

10、刷入system.img
E:\platform-tools>fastboot flash system system.img
sending 'system' (892541 KB)...
OKAY [ 28.080s]
writing 'system'...
OKAY [ 62.092s]
finished. total time: 90.177s

如果你在上面的不走中擦除了userdata及recovery，那么你也需要刷这两个数据包，命令如下：
E:\platform-tools>fastboot flash userdata userdata.img
sending 'userdata' (9508 KB)...
OKAY [  0.407s]
writing 'userdata'...
OKAY [  0.806s]
finished. total time: 1.219s


E:\platform-tools>fastboot flash recovery recovery.img
sending 'recovery' (892541 KB)...
OKAY [ 28.080s]
writing 'recovery'...
OKAY [ 62.092s]
finished. total time: 90.177s

11、操作完成后，点击开机按钮即可


如果在操作的过程中出现以下的错误
**FAILED (remote: not supported in locked device)**

可以通过改指令解决
fastboot oem unlock

然后通过音量键选择YES
而后需要重启

然后再从开始进行刷机


国内Android7下载链接：
牛轧7.0
20161011（给了高通时钟服务的平台权限）
链接：http://pan.baidu.com/s/1dF7LxGd 密码：oxaz
牛轧7.1
20161021（更新到NDE63P牛轧7.1；添加了Pixel的启动动画，声音和导航栏；最新版的Pixel Launcher并使用了圆形图标；但还没能使用google assistant）
链接：http://pan.baidu.com/s/1ch3Nsy 密码：n923
20161025（在设置中集成壁纸选择器、Google Backup＆Sync、Google存储空间管理器，在设置中添加手势菜单，在开发人员选项中启用色温设置，默认使用Ustwo壁纸，圆形图标，Google Assisant已经可以使用了）
链接：http://pan.baidu.com/s/1nvsCMQP 密码：lmd1
20161101（修复用户切换，删除旧的声音数据和添加铃声迁移，固定网络共享功能，修复dirtycow exploit）
链接：http://pan.baidu.com/s/1c2MbDpI 密码：8ni4
20161103（添加GmsCoreSetup、添加Google VR服务、在设置上添加help uri、使用Pixel的色调）
链接：http://pan.baidu.com/s/1jI6q3UQ 密码：z4rd


