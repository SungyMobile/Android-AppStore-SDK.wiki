## Android 版 SDK 新手入门
Android版AppStore SDK是将AppStore集成到Android应用的最简便方法。

## Android Studio接入方式
### 接入方式一
1. 导入以下aar到项目libs中

        gomo_app_store.aar

2. 修改module下的build.gradle文件

        apply plugin: 'com.android.application'
        android {
            ...
        }
        dependencies {
            ...
        }
