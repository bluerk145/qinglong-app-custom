# 青龙 App 定制版（构建补丁）

青龙 App 的本地定制改动，包含：

- `pubspec.yaml`：版本与应用名改动（v3.0.9+309）
- `android_app_build.gradle`：Android 侧构建配置
- `lib_base_http_api.dart` / `lib_base_http_url.dart`：接口地址与请求层定制

用法：把上述文件按路径合并进 `qinglong_app` 工程（`android/app/build.gradle`、`lib/...`）后构建。

注意：构建产物 `ql309.apk` / `ql309.so` 未入库。
