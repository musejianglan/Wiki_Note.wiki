### 获取屏幕密度
```
float xdpi = getResources().getDisplayMetrics().xdpi;
float ydpi = getResources().getDisplayMetrics().ydpi;
```

> 其中xdpi代表屏幕宽度的dpi值，ydpi代表屏幕高度的dpi值，通常这两个值都是近乎相等或者极其接近的，在我的手机上这两个值都约等于403。那么403又代表着什么意思呢？我们直接参考下面这个表格就知道了：

|dpi范围	        |       密度|
|---|---|
|0dpi ~ 120dpi	|       ldpi|
|120dpi ~ 160dpi|	mdpi|
|160dpi ~ 240dpi|	hdpi|
|240dpi ~ 320dpi|	xhdpi|
|320dpi ~ 480dpi|	xxhdpi|
|480dpi ~ 640dpi|	xxxhdpi|

### 主流分辨率（2016-06）
> 1280*720 xhdpi

> 1920*1080 xxhdpi

> 854*480 hdpi

> 960*540 hdpi

> 800*480 hdpi

> 1184*720 xhdpi

> 1776*1080 xxhdpi

> 1280*800 xhdpi

> 2560*1440 xxxdhpi  

### url
[最清晰的Android多屏幕适配方案](http://www.cnblogs.com/soaringEveryday/p/4835839.html)  
[4种必须知道的Android屏幕自适应解决方案](http://blog.csdn.net/xiahao86/article/details/19921443/)  
[ Android屏幕适配全攻略(最权威的官方适配指导)](http://blog.csdn.net/zhaokaiqiang1992/article/details/45419023)  
[Android 屏幕适配方案](http://blog.csdn.net/lmj623565791/article/details/45460089)

