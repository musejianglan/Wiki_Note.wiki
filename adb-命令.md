从设备data应用数据库到电脑：adb pull data/data/com.egintra.wfcx/databases/zzjf.db D://

从电脑到设备sdcard根目录：adb push C:\Users\Administrator.PC-20160324QMUO\Desktop\after\Wfcx_1.0.apk sdcard/

获取WiFi mac地址:adb shell cat /sys/class/net/wlan0/address 