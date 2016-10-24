## Android 版 SDK 新手入门
Android版AppStore SDK是将AppStore集成到Android应用的最简便方法。

## Android Studio接入方式
### 接入方式一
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
