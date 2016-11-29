## Android 版 SDK 新手入门
Android版AppStore SDK是将AppStore集成到Android应用的最简便方法。

## Android Studio接入方式
1. 复制以下aar到项目的libs目录下

        gomo_appstore.aar

2. 修改module下的build.gradle文件

        apply plugin: 'com.android.application'
        
        android {
            ...
        }

        // 需要添加以下代码
        repositories {
            flatDir {
                dirs 'libs'
            }
        }

        dependencies {
            ...
            // 需要添加以下代码
            compile(name:'gomo_appstore', ext:'aar')
        }

3. 点击Sync Now完成同步

## Eclipse接入方式
1. 复制以下jar到项目的libs目录下

        gomo_appstore.jar

2. 修改AndroidManifest.xml文件

* 添加SDK所需的相关权限

        <uses-permission android:name="android.permission.INTERNET" />
        <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
        <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
        <uses-permission android:name="android.permission.READ_PHONE_STATE" />

* 添加Activity、BroadcastReceiver等组件

        <!--************************ Gomo AppStore BEGIN ************************-->
        <activity
            android:name="com.gomo.commerce.appstore.module.main.AppStoreMainActivity"
            android:launchMode="singleTask"
            android:screenOrientation="portrait" />
        <activity
            android:name="com.gomo.commerce.appstore.module.utils.url.AdUrlPreParseLoadingActivity"
            android:screenOrientation="portrait"
            android:theme="@android:style/Theme.Translucent.NoTitleBar" />
        <activity
            android:name="com.gomo.commerce.appstore.module.main.h5game.H5GamePlayActivity"
            android:theme="@android:style/Theme.NoTitleBar.Fullscreen" />
        <receiver android:name="com.gomo.commerce.appstore.module.statistics.AppBroadcastReceiver">
            <intent-filter>
                <action android:name="android.intent.action.PACKAGE_ADDED" />
                <action android:name="android.intent.action.PACKAGE_REPLACED" />
                <action android:name="android.intent.action.PACKAGE_REMOVED" />
                <data android:scheme="package" />
            </intent-filter>
        </receiver>
        <provider
            android:name="com.gau.go.gostaticsdk.StaticDataContentProvider"
            android:authorities="命名规则：包名.gomo" />
        <!--************************* Gomo AppStore END *************************-->

3. 拷贝res资源到对应的目录下

## 第三方平台接入
#### Facebook SDK

SDK支持Facebook广告，建议开发者接入，丰富广告样式，提高收益。

Facebook SDK下载地址：https://developers.facebook.com/docs/android?locale=zh_CN

## SDK初始化
建议开发者在Application中初始化SDK，实例如下：
        
        // ProductKey和AccessKey请从后台中获取
        GomoAppStoreParams params = new GomoAppStoreParams("YOUR_PRODUCT_KEY", "YOUR_ACCESS_KEY");
        GomoAppStoreAPI.initSDK(getApplicationContext(), params);

## 数据提前加载
数据提前加载是为了让用户进入AppStore即能快速看见有效的广告数据，减少用户等待的时间，这样能有效提高用户体验。

建议开发者在app启动时、AppStore的入口页面都进行数据的提前加载。

        GomoAppStoreAPI.preloadData(this);

## 进入AppStore
调用以下代码即能跳转至AppStore主页面，但注意必须先初始化SDK，否则不会执行跳转动作。

        GomoAppStoreAPI.openAppStore(this);

## 混淆

        -keep class com.gomo.commerce.appstore.** { *; }

## 重要的类和接口
#### GomoAppStoreAPI
1. initSDK()      初始化SDK
2. preloadData()  加载页面数据
3. openAppStore() 打开应用商店

## 注意事项
1. 您只需要在第一次启动App的时候进行初始化，所以建议您在Application中调用初始化接口
2. 因为国内的广告Offer较少，所以建议在VPN环境下进行测试；
3. 为了丰富广告样式，提高收益，建议开发者接入Facebook SDK；

## 接入完成