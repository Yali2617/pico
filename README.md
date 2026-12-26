# Pickoo 手机端更新源

这个仓库只用来托管 Android 收藏入口的在线更新文件。

- `latest.json`：版本清单（包名、versionCode、APK 地址、SHA-256、大小、更新说明）
- `Pickoo-收藏入口-<版本>.apk`：对应安装包

手机端在「设置 → 更新地址」填写：

```
https://yali2617.github.io/pico/latest.json
```

发布新版本：先上传 APK，确认可下载，再更新 `latest.json`。APK 必须保持同一包名 `com.chenlin.pickoo`、同一签名、更高的 versionCode。
