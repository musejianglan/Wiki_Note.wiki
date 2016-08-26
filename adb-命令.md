从设备data应用数据库到电脑：adb pull data/data/com.egintra.wfcx/databases/zzjf.db D://

从电脑到设备sdcard根目录：adb push C:\Users\Administrator.PC-20160324QMUO\Desktop\after\Wfcx_1.0.apk sdcard/

获取WiFi mac地址:adb shell cat /sys/class/net/wlan0/address 


back退出不应存在内存泄露，简单的检查办法是在退出应用后，用命令`adb shell dumpsys meminfo 应用包名`查看 `Activities Views` 是否为零;  

onTrimMemory回调

1）应用响应此回调释放非必须内存；

2）验证可通过命令`adb shell dumpsys gfxinfo 应用包名-cmd trim 5`后，再）用命令`adb shell dumpsys meminfo 应用包名`查看内存大小。