蜻蜓线上最新版apk v5.0.1反编译源码教程

apk不会造假的,google签名的,造假得破解google签名
# 反编译代码

## 第一步

首先我们直接用一个解压apk(开发过android应该知道apk其实就是个压缩文件),解压之后拷贝出里面classes.dex文件待用。

## 第二步

*下载dex2jar工具,最新版下载链接dex2jar下载:[dex2jar](http://sourceforge.net/projects/dex2jar/)

*解压之后,打开cmd,进入解压目录,运行命令:

d2j-dex2jar.bat classes.dex(上一步解压的) jarpath(反编译dex后的文件目录)

example:

d2j-dex2jar.bat c:\user\qting\classes.dex c:\user\qting\ 

*反编译之后,会得到一个classes-dex2jar.jar文件,待用。

## 第三步

*下载JD-GUI(反编译jar神器),最新版下载链接JD-GUI下载 [JD-GUI](http://www.softpedia.com/get/Programming/Debuggers-Decompilers-Dissasemblers/JD-GUI.shtml)
*解压之后,双击打开,直接把上一步得到的的classes-dex2jar.jar文件直接拖入JD-GUI里面,你就可以随意查看蜻蜓的源码了。  


# 反编译资源  
[apktool](http://ibotpeaches.github.io/Apktool/install/)  
我们需要的就是apktool.bat和apktool.jar这两个文件。目前apktool.jar的最新版本是2.0.3，这里我就下载最新的了，然后将apktool_2.0.3.jar重命名成apktool.jar，并将它们放到同一个文件夹下就可以了，如下图所示：   
## 步骤  
apktool d Demo.apk  
* -f 如果目标文件夹已存在，则强制删除现有文件夹（默认如果目标文件夹已存在，则解码失败） 。
* -o 指定解码目标文件夹的名称（默认使用APK文件的名字来命名目标文件夹）。
* -s 不反编译dex文件，也就是说classes.dex文件会被保留（默认会将dex文件解码成smali文件）。
* -r 不反编译资源文件，也就是说resources.arsc文件会被保留（默认会将resources.arsc解码成具体的资源文件）。  
## 错误  
出现这个错误的原因很有可能是你之前使用过apktool的老版本进行过反编译操作，然后apktool就会在你系统的C:\Users\Administrator\apktool\framework这个目录下生成一个名字为1.apk的缓存文件，将这个缓存文件删除掉，然后再重新执行反编译命令应该就可以成功了。 


[反编译](http://blog.csdn.net/guolin_blog/article/details/49738023)  