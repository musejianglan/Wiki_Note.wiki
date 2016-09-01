### 就可以让程序在初始化的时候窗口是透明的，初始化结束后程序主界面才会显示出来，从而也就完全看不到白屏界面了
```
<item name="android:windowIsTranslucent">true</item>
<item name="android:windowNoTitle">true</item>
```

### 取消actionbar
1. `parent="Theme.AppCompat.Light.NoActionBar"`
2. 
```
  <style name="AppTheme.NoActionBar">
        <item name="windowActionBar">false</item>
        <item name="windowNoTitle">true</item>
    </style>

```