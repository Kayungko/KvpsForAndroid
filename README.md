# SubKvps Android Client

基于 [Clash.Meta](https://github.com/MetaCubeX/Clash.Meta) 的 Android 代理客户端，集成 SubKvps 订阅管理系统。

## 功能特性

- ✅ 基于 Clash.Meta 内核的稳定代理功能
- ✅ 集成 SubKvps 用户认证系统
- ✅ 自动订阅管理和更新
- ✅ 流量统计和监控
- ✅ 多服务器节点支持
- ✅ 规则配置管理

## 系统要求

- Android 5.0+ (最低要求)
- Android 7.0+ (推荐)
- 支持架构: `armeabi-v7a`, `arm64-v8a`, `x86`, `x86_64`

## 构建说明

### 1. 更新子模块

```bash
git submodule update --init --recursive
```

### 2. 安装依赖

- **OpenJDK 11**
- **Android SDK**
- **CMake**
- **Golang 1.20+**

### 3. 配置环境

创建 `local.properties` 文件：

```properties
sdk.dir=/path/to/android-sdk
```

创建 `signing.properties` 文件（可选）：

```properties
keystore.path=/path/to/keystore/file
keystore.password=<key store password>
key.alias=<key alias>
key.password=<key password>
```

### 4. 构建应用

```bash
./gradlew app:assembleMeta-AlphaRelease
```

## 应用信息

- **包名**: `com.subkvps.android.client`
- **版本**: 1.0.0
- **版本代码**: 10000

## 外部控制

### 切换代理状态

```java
Intent intent = new Intent();
intent.setComponent(new ComponentName("com.subkvps.android.client", 
    "com.subkvps.android.client.ExternalControlActivity"));
intent.setAction("com.subkvps.android.client.action.TOGGLE_CLASH");
startActivity(intent);
```

### 启动代理服务

```java
Intent intent = new Intent();
intent.setComponent(new ComponentName("com.subkvps.android.client", 
    "com.subkvps.android.client.ExternalControlActivity"));
intent.setAction("com.subkvps.android.client.action.START_CLASH");
startActivity(intent);
```

### 停止代理服务

```java
Intent intent = new Intent();
intent.setComponent(new ComponentName("com.subkvps.android.client", 
    "com.subkvps.android.client.ExternalControlActivity"));
intent.setAction("com.subkvps.android.client.action.STOP_CLASH");
startActivity(intent);
```

### 导入配置文件

- URL Scheme: `subkvps://install-config?url=<encoded URI>`
- 或: `clash://install-config?url=<encoded URI>`

## 开发说明

### 项目结构

```
SubKvps-Android-Client/
├── app/                    # 主应用模块
├── core/                   # 核心功能模块
├── service/                # 后台服务
├── design/                 # UI 设计组件
├── common/                 # 公共工具
└── hideapi/               # 隐藏 API
```

### 核心依赖

- **Clash.Meta 内核**: 来自 `MetaCubeX/mihomo` 仓库的 Alpha 分支
- **Android 架构**: 基于现代 Android 开发最佳实践
- **SubKvps 集成**: 自定义的订阅管理系统集成

## 许可证

本项目基于 GPL-3.0 许可证开源。

## 致谢

- [Clash.Meta](https://github.com/MetaCubeX/Clash.Meta) - 代理内核
- [MetaCubeX/ClashMetaForAndroid](https://github.com/MetaCubeX/ClashMetaForAndroid) - 原始 Android 客户端
- [SubKvps](https://github.com/Kayungko/subKvps-web) - 订阅管理系统