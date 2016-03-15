[Android签名相关知识整理](http://www.codeceo.com/article/android-signature.html)  
## 从APK文件中获取签名信息  
### 使用方法  
`keytool -list -printcert -jarfile your_apk_file`  
### 输出信息  
签名Owner,Issuer等信息  
签名的fingerprints,如md5及sha1等值  
签名有效期等信息  
## 从签名文件中获取签名信息  
### 使用方法  
keytool -list -v -keystore your_kestore_file
注意，上述命令执行后，会提示输入密码，其实输入错误也没有关系，不影响结果。  
### 输出信息  
## Gradle build生成签名APK  
`android {

    signingConfigs {
        release {
            storeFile file("myrelease.keystore")
            storePassword "********"
            keyAlias "******"
            keyPassword "******"
        }
    }
    buildTypes {
        release {
            signingConfig signingConfigs.release
        }
    }
}`  
## 重新签名APK  
在没有源码情况下，我们就能对apk进行更换签名。  
### 脚本   
[signapk.sh](https://apk-resigner.googlecode.com/svn/trunk/signapk.sh)  
[备用地址](http://7jpqsg.com1.z0.glb.clouddn.com/signapk.sh)  
## 使用方法  
`bash signapk.sh your_apk_file your_keystore_file keystore_pass keystore_alias`  
#### 示例效果
`16:57 $ bash signapk.sh weixin6313android740.apk ~/Documents/baidu_disk/百度云同步盘/droidapp/mykiki 123456 droidyue.com
param1 weixin6313android740.apk  

param2 /Users/androidyue/Documents/droidapp/mykiki  

param3 123456  

param4 droidyue.com  

deleting: META-INF/MANIFEST.MF
deleting: META-INF/DROIDYUE.SF
deleting: META-INF/DROIDYUE.RSA
   adding: META-INF/MANIFEST.MF
   adding: META-INF/DROIDYUE.SF
   adding: META-INF/DROIDYUE.RSA
......
Verification succesful`  
生成的文件会放在当前目录，其文件名相对输入文件，增加了signed_前缀，比如对weixin6313android740.apk进行上述操作得到的输出文件是signed_weixin6313android740.apk