无埋点 SDK 具备自动采集基本的用户行为事件，比如点击和页面浏览等行为数据。
***
**Gradle编译环境：Android Studio**  
**适配最低Android系统版本：Android 4.2**
***
## 1. 添加依赖
在project级别的`build.gradle`文件中添加`autotracker-gradle-plugin`依赖和maven仓库。
```groovy
buildscript {
    repositories {
        jcenter()
        google()
        mavenCentral()
        //如果你的版本为 xxx-SNAPSHOT 版本，则需要加入该仓库。
        maven { url "https://s01.oss.sonatype.org/content/repositories/snapshots/" }
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:x.x.x'
        //GrowingIO 无埋点 SDK plugin
        classpath 'com.growingio.android:autotracker-gradle-plugin:3.2.1-06292-SNAPSHOT'
    }
}

allprojects {
    repositories {
        jcenter()
        mavenCentral()
        //如果你的版本为 xxx-SNAPSHOT 版本，则需要加入该仓库。
        maven { url "https://s01.oss.sonatype.org/content/repositories/snapshots/" }
    }
}
```
在 module 级别的 `build.gradle` 文件中添加`com.growingio.android.autotracker`插件、`autotracker`依赖。
```groovy
apply plugin: 'com.android.application'
//添加 GrowingIO 插件
apply plugin: 'com.growingio.android.autotracker'

...

dependencies {
    ...

    //GrowingIO 无埋点 SDK
    implementation 'com.growingio.android:autotracker-cdp:3.2.1-06292-SNAPSHOT'

    //如果不是AndroidX项目，请添加下面依赖
    compileOnly 'androidx.appcompat:appcompat:1.2.0'

    //如果你之前集成的是3.0.0版本之前的SDK，请还需要集成upgrade，方便最小程度的迁移
    implementation 'com.growingio.android.sdk.upgrade:autotracker-upgrade-2to3-cdp:1.0.0'
}
```
如果需要支持5.0(API21)以下版本并且使用了mutidex, 需要在app的build.gradle中添加如下配置将sdk中contentprovider添加到主dex中
具体配置方式可以参考 [multiDexKeepFile 属性](https://developer.android.google.cn/studio/build/multidex?hl=zh_cn#multidexkeepfile-property)
```groovy
android {
    buildTypes {
        release {
            multiDexKeepFile file('multidex-config.txt')
            ...
        }
    }
}
```
并在multidex-config.txt中增加如下类
```text
com/growingio/android/sdk/track/middleware/EventsContentProvider.class
com/growingio/android/sdk/track/middleware/EventsInfoTable.class
com/growingio/android/sdk/track/middleware/EventsSQLiteOpenHelper.class
```

## 2. 添加 URL Scheme
URL Scheme 是您在 GrowingIO 平台创建应用时生成的该应用的唯一标识。把 URL Scheme 添加到您的项目，以便使用圈选等功能时唤醒您的应用。  
将应用的 URLScheme 和应用权限添加到你的 AndroidManifest.xml 中的 LAUNCHER Activity 下。  
代码示例：
```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.growingio.testdemo">
​
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
​
    <!--请注意<application/>标签中的name属性值（这里为android:name=".MyApplication"）必须为您的Application类-->
    <application
        android:name=".MyApplication"
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/AppTheme">
        <activity android:name=".MainActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
            <!--请添加这里的整个 intent-filter 区块，并确保其中只有一个 data 字段-->
            <intent-filter>
                <data android:scheme="growing.您的URL Scheme" />
                <action android:name="android.intent.action.VIEW" />
                <category android:name="android.intent.category.DEFAULT" />
                <category android:name="android.intent.category.BROWSABLE" />
            </intent-filter>
            <!--请添加这里的整个 intent-filter 区块，并确保其中只有一个 data 字段-->
        </activity>
    </application>
</manifest>
```

## 3. SDK初始化配置
请将以下 `GrowingAutotracker.startWithConfiguration`加在您的`Application` 的 `onCreate` 方法中  
代码示例
```java
public class MyApplication extends Application {
    @Override
    public void onCreate() {
        super.onCreate();
        //如果你之前集成的是3.0.0版本之前的SDK，请还需要初始化upgrade，将进行本地数据的迁移。
        GrowingIO.getInstance().upgrade(this);

        //初始化无埋点SDK
        GrowingAutotracker.startWithConfiguration(this,
                new CdpAutotrackConfiguration("exampleProjectId", "exampleUrlScheme")
                        .setDataCollectionServerHost("http://myhost.com/")
                        .setDataSourceId("exampleSourceId")
                        .setChannel("XXX应用商店")
                        .setDebugEnabled(BuildConfig.DEBUG)
        );
    }
}
```

## 4. SDK 初始化配置项
| API                       | 参数类型 | 是否必填 | 默认值 | 说明 |
| :-------------------------   | :------   | :----:  |:------  |:------|
| `projectId`                  | `String`  | 是      | `null`   | 官网的中您的项目ID |
| `urlScheme`                  | `String`  | 是      | `null`   | 官网的中您的相应APP的UrlScheme |
| `setDataSourceId`            | `String`  | 是      | `null`   | 官网的中您的相应APP的DataSourceId |
| `setDataCollectionServerHost`| `String`  | 是      | `null`   | 您部署服务的后端Host |
| `setChannel`                 | `String`  | 否      | `null`   | APP的分发渠道 |
| `setDebugEnabled`            | `boolean` | 否      | `false`  | 调试模式，会打印SDK log，抛出错误异常，在线上环境务必关闭 |
| `setCellularDataLimit`       | `int`     | 否      | `10`     | 每天发送数据的流量限制，单位MB |
| `setDataUploadInterval`      | `int`     | 否      | `15`     | 数据发送的间隔，单位秒 |
| `setSessionInterval`         | `int`     | 否      | `30`     | 每次访问会话的最大时长，单位秒 |
| `setDataCollectionEnabled`   | `boolean` | 否      | `true`   | 是否采集数据 |
| `setOaidEnabled`             | `boolean` | 否      | `false`  | 是否采集Android OAID，如果设置为采集的话，受OAID获取时间的限制，事件采集可能会延迟 |
| `setUploadExceptionEnabled`  | `boolean` | 否      | `true`   | 收集SDK内部异常上报服务端 |
| `setImpressionScale`         | `float`   | 否      | `0`      | 元素曝光事件中的比例因子,范围 [0-1] |
| `setExcludeEvent`            | `int`     | 否      | `0`      | 需要过滤的事件类型计算的掩码值 |
| `setIgnoreField`             | `int`     | 否      | `0`      | 事件中需要过滤的属性计算的掩码值 |

### 1 设置需要过滤的事件类型 `setFilterEvent`
设置需要过滤的事件类型，设置的事件类型将不会再发送
#### 参数说明
| 参数     | 参数类型 | 说明 |
| :-------  | :------   | :---|
| `filterEventFlag` | `int` | 需要过滤的事件类型计算得到的掩码值 |
#### 示例
```java
//初始化无埋点SDK时，调用方法进行设置
GrowingAutotracker.startWithConfiguration(this,
    new CdpAutotrackConfiguration("exampleProjectId", "exampleUrlScheme")
        ...
        .setExcludeEvent(EventExcludeFilter.of(EventExcludeFilter.EVENT_MASK_TRIGGER)
);

// 设置事件类型时，需要统一通过 EventExcludeFilter.of() 方法进行设置，用于对掩码值进行计算

// 当前支持设置的事件类型定义在 EventExcludeFilter 类中，包括VISIT,CUSTOM,VISITOR_ATTRIBUTES,LOGIN_USER_ATTRIBUTES,CONVERSION_VARIABLES,APP_CLOSED,PAGE,PAGE_ATTRIBUTES,VIEW_CLICK,VIEW_CHANGE,FORM_SUBMIT,REENGAGE 

//1、设置单个事件类型进行过滤
setExcludeEvent(EventExcludeFilter.of(EventExcludeFilter.VIEW_CLICK))
//2、设置多个事件类型的组合进行过滤
setExcludeEvent(EventExcludeFilter.of(EventExcludeFilter.VIEW_CLICK, EventExcludeFilter.VIEW_CHANGE, EventExcludeFilter.FORM_SUBMIT))
//3、此外，常量 EVENT_MASK_TRIGGER 专用于过滤 VIEW_CLICK,VIEW_CHANGE,FORM_SUBMIT 这三种事件，等效于设置这三种事件的组合进行过滤
setExcludeEvent(EventExcludeFilter.of(EventExcludeFilter.EVENT_MASK_TRIGGER)
```

### 2 设置事件中需要忽略的属性 `setIgnoreField`
设置事件中需要忽略的属性，发送的事件中将不再包含这些属性
#### 参数说明
| 参数     | 参数类型 | 说明 |
| :-------  | :------   | :---|
| `ignoreFieldFlag` | `int` | 需要忽略的属性名称计算得到的掩码值 |
#### 示例
```java
//初始化无埋点SDK时，调用方法进行设置
GrowingAutotracker.startWithConfiguration(this,
    new CdpAutotrackConfiguration("exampleProjectId", "exampleUrlScheme")
        ...
        .setIgnoreField(FieldIgnoreFilter.of(FieldIgnoreFilter.FIELD_IGNORE_ALL))
);

// 设置属性名称时，需要统一通过 FieldIgnoreFilter.of 方法进行设置，用于对掩码值进行计算

// 当前支持设置的属性定义在 FieldIgnoreFilter 类中，包括 NETWORK_STATE,SCREEN_HEIGHT,SCREEN_WIDTH,DEVICE_BRAND,DEVICE_MODEL,DEVICE_TYPE

//1、设置单个属性进行忽略
setIgnoreField(FieldIgnoreFilter.of(FieldIgnoreFilter.NETWORK_STATE))
//2、设置属性的组合进行忽略
setIgnoreField(FieldIgnoreFilter.of(FieldIgnoreFilter.NETWORK_STATE, FieldIgnoreFilter.SCREEN_HEIGHT, FieldIgnoreFilter.SCREEN_WIDTH))
//3、此外，常量 IGNORE_ALL_FIELDS 专用于过滤当前支持忽略的所有属性，等效于设置当前支持忽略的所有属性的组合
setIgnoreField(FieldIgnoreFilter.of(FieldIgnoreFilter.FIELD_IGNORE_ALL))
```

## 5. 数据采集API

### 1. 数据采集开关 `setDataCollectionEnabled`
打开或关闭数据采集
#### 参数说明
| 参数     | 参数类型 | 说明 |
| :-------  | :------   | :---|
| `enabled` | `boolean` | `true`打开数据采集，`false`关闭数据采集 |
#### 示例
```java
GrowingAutotracker.get().setDataCollectionEnabled(true);
```

### 2. 设置登录用户ID `setLoginUserId`
当用户登录之后调用`setLoginUserId` API，设置登录用户ID
#### 参数说明
| 参数     | 参数类型 | 说明 |
| :-------  | :------   | :---|
| `userId` | `String` | 长度限制大于0且小于等于1000，如果大于长度1000将只截取前1000长度 |
#### 示例
```java
GrowingAutotracker.get().setLoginUserId("zhangsan");
```

### 3. 清除登录用户ID  `cleanLoginUserId`
当用户登出之后调用`cleanLoginUserId`，清除已经设置的登录用户ID。
#### 示例
```java
GrowingAutotracker.get().cleanLoginUserId();
```

### 4. 设置用户的地理位置 `setLocation`
设置用户当前的地理位置，基于WGS-84坐标
#### 参数说明
| 参数     | 参数类型 | 说明 |
| :-------  | :------   | :---|
| `latitude` | `double` | 地理坐标点纬度 |
| `longitude` | `double` | 地理坐标点经度 |
#### 示例
```java
GrowingAutotracker.get().setLocation(39.9, 116.3);
```

### 5. 清除用户的地理位置 `cleanLocation`
清除用户当前的地理位置
#### 示例
```java
GrowingAutotracker.get().cleanLocation();
```

### 6. 设置自定义事件 `trackCustomEvent`
发送一个自定义事件。在添加所需要发送的事件代码之前，需要在事件管理用户界面配置事件以及事件级变量。
#### 参数说明
| 参数     | 参数类型 | 说明 |
| :-------  | :------   | :---|
| `eventName` | `String` | 事件名，事件标识符 |
| `attributes` | `Map<String, String>` | 事件发生时所伴随的维度信息 |
| `itemKey` | `String` | 事件发生关联的物品模型Key |
| `itemId` | `String` | 事件发生关联的物品模型ID |
#### 示例
```java
GrowingAutotracker.get().trackCustomEvent("registerSuccess");

Map<String, String> map = new HashMap<>();
map.put("name", "June");
map.put("age", "12");
GrowingAutotracker.get().trackCustomEvent("registerSuccess", map);
```

### 7. 设置登录用户变量 `setLoginUserAttributes`
以登录用户的身份定义用户属性变量，用于用户信息相关分析。
#### 参数说明
| 参数     | 参数类型 | 说明 |
| :-------  | :------   | :---|
| `attributes` | `Map<String, String>` | 用户属性信息 |
#### 示例
```java
Map<String, String> map = new HashMap<>();
map.put("gender", "male");
map.put("age", "12");
GrowingAutotracker.get().setLoginUserAttributes(map);
```

### 8. 获取设备ID `getDeviceId`
获取设备id，又称为匿名用户id，SDK 自动生成用来定义唯一设备。
如果没有初始化SDK 或者关闭采集开关可能返回值为null，且可能有IO操作。
#### 示例
```java
GrowingTracker.get().getDeviceId();
```

### 9. 设置页面别名 `setPageAlias`
给页面设置一个别名，建议设置为汉字、字母、数字和下划线的组合。为查看数据方便，请尽量对 iOS 和安卓的同功能页面取不同的名称。
#### 参数说明
| 参数     | 参数类型 | 说明 |
| :-------  | :------   | :---|
| `page` | `Activity / Fragment` | 需要设置别名的页面对象，必须在`onCreate`生命周期中调用 |
| `alias` | `String` | 页面别名 |
#### 示例
```java
GrowingAutotracker.get().setPageAlias(mActivity, "home");
```

### 10. 设置忽略的页面 `ignorePage`
被设置忽略的页面，不再触发无埋点的page事件。
#### 参数说明
| 参数     | 参数类型 | 说明 |
| :-------  | :------   | :---|
| `page` | `Activity / Fragment` | 需要忽略的页面对象，建议在`onCreate`生命周期中调用 |
| `policy` | `IgnorePolicy` | 1. `IGNORE_SELF` 只忽略自己<br> 2. `IGNORE_CHILD` 只忽略该页面的子页面<br> 3. `IGNORE_ALL` 忽略所有，包括自己和该页面的子页面 |
#### 示例
```java
GrowingAutotracker.get().ignorePage(mActivity, IgnorePolicy.IGNORE_ALL);
```

### 11. 设置忽略的View `ignoreView`
被设置忽略的VIew，不再触发点击、曝光等任何事件，被忽略的WebView也不会采集Hybrid的事件。
#### 参数说明
| 参数     | 参数类型 | 说明 |
| :-------  | :------   | :---|
| `view` | `View` | 需要忽略的View对象 |
| `policy` | `IgnorePolicy` | 1. `IGNORE_SELF` 只忽略自己<br> 2. `IGNORE_CHILD` 只忽略该View的子View<br> 3. `IGNORE_ALL` 忽略所有，包括自己和该View的子View |
#### 示例
```java
GrowingAutotracker.get().ignoreView(view, IgnorePolicy.IGNORE_SELF);
```

### 12 设置采集View的曝光事件 `trackViewImpression`
当被设置的View出现在屏幕内时将触发曝光事件
#### 参数说明
| 参数     | 参数类型 | 说明 |
| :-------  | :------   | :---|
| `view` | `View` | 需要采集曝光事件的View对象 |
| `impressionEventName` | `String` | 曝光的事件名 |
| `attributes` | `Map<String, String>` | 曝光的事件属性 |
#### 示例
```java
GrowingAutotracker.get().trackViewImpression(view, "buttonShowed");

Map<String, String> map = new HashMap<>();
map.put("color", "red");
map.put("name", "home");
GrowingAutotracker.get().trackViewImpression(view, "buttonShowed", map);
```

### 13 停止采集View的曝光事件 `stopTrackViewImpression`
停止采集View的曝光事件
#### 参数说明
| 参数     | 参数类型 | 说明 |
| :-------  | :------   | :---|
| `trackedView` | `View` | 需要停止采集曝光事件的View对象 |
#### 示例
```java
GrowingAutotracker.get().stopTrackViewImpression(trackedView);
```

### 14 设置View唯一Tag `setUniqueTag`
给View设置唯一的Tag，方便点击等事件确定唯一的View，一般用于动态布局的场景
#### 参数说明
| 参数     | 参数类型 | 说明 |
| :-------  | :------   | :---|
| `view` | `View` | 需要设置唯一Tag的View对象 |
| `tag` | `String` | 需要设置的Tag |
#### 示例
```java
GrowingAutotracker.get().setUniqueTag(button, "homeTabButton");
```

## 6.常见问题
### 1.`autotracker-gradle-plugin`默认依赖了`com.android.tools.build:gradle:3.3.0`, 如果不希望gradle版本升级可以使用如下代码依赖插件
```groovy
// 在配置插件依赖时, 通过如下方式引入
classpath("com.growingio.android:autotracker-gradle-plugin:3.0.0") {
    transitive false
} 
```

### 2.如果出现在使用了`implementation 'com.growingio.android:autotracker-cdp:x.x.x'`依旧提示找不到依赖的问题, 可以通过如下代码暂时关闭插件环境检测
```groovy
// 在使用apply plugin: 'com.growingio.android.autotracker'的build.gradle中配置
growingAutotracker {
    development true
}
```

### 3.如果希望在debug时不使用插件相关功能, 避免影响编译期速度, 可以使用如下代码配置插件
```groovy
if (gradle.startParameter.taskNames.any {!it.contains("Debug")} ) {
    apply plugin: 'com.growingio.android.autotracker'
    growingAutotracker {
        development true
    }
}
```

### 4.如果希望在传输过程中加密数据, 可以使用加密模块(默认由https保证通信安全), cdp需要13.6.1版本才能支持该模块
```groovy
dependencies {
    ...
    // 在依赖无埋点的配置文件增加 加密模块依赖
    implementation 'com.growingio.android:encoder:3.2.0-SNAPSHOT'
}
```
初始化时启用加密模块
```java
//初始化无埋点SDK
GrowingAutotracker.startWithConfiguration(this,
        new CdpAutotrackConfiguration("exampleProjectId", "exampleUrlScheme")
                .setDataCollectionServerHost("http://myhost.com/")
                .setDataSourceId("exampleSourceId")
                .setChannel("XXX应用商店")
                .setDebugEnabled(BuildConfig.DEBUG)
);
GrowingAutotracker.get().registerComponent(new EncoderLibraryGioModule());
```
