# GillarSDK-TGA

GillarSDK是公司内部技术团队封装的数据分析SDK，集成了TGA（ThinkingGameAnalysis）、Firebase和Facebook三家数据SDK。

* TGA
  目前游戏内埋点上报使用的SDK，官方文档API地址：https://www.thinkingdata.cn/manual/api.html
  目前开放的数据接口：公共属性、用户属性和自定义事件上报
  游戏内关联的代码模块拆分为两个目录：Assets/Editor/GillarSDK和Assets/thirdParty/GillarSDK
  业务逻辑中针对数据上报的API，请查看GilarSDK(Magicalletters项目中进行了扩展，相关文件：ReportComponent,DataReportUtil)



* SDK配置文件
  版本依赖配置文件为GillarSDKDependencies.xml，其中IOS集成了facebook，tga和firebase，Android版本目前没有添加firebase的支持
  IOS平台配置信息，请点击访问Unity菜单下GillarSDK/Setting进行配置，具体参数需根据项目向相关负责人申请

![img](gillar_sdk_setting.png)

* Android平台信息配置，请打开Assets/Plugins/Android/AndroidManifest.xml文件，

```xml
    <!-- production -->
    <meta-data android:name="tga_app_id" android:value="XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX" />
    <meta-data android:name="tga_server_url" android:value="http://tad.gillar.com" />
    <receiver android:name="com.adjust.sdk.AdjustReferrerReceiver" android:permission="android.permission.INSTALL_PACKAGES" android:exported="true">
      <intent-filter>
        <action android:name="com.android.vending.INSTALL_REFERRER" />
      </intent-filter>
    </receiver>
```

