# 广告雷达 · 更新分发

这个仓库只放安装包和版本清单，不放源码。

## 下载

最新版永远是这个地址（自动跳到最新安装包）：

```
https://github.com/zfk6/adradar/releases/latest
```

## 客户端怎么知道有新版本

装好的软件里 `guard.json` 任选一种（也可两个都填，按顺序试，第一个成功就生效）：

- `"github_repo": "zfk6/adradar"` —— 直接读 GitHub Releases，发版即生效，不用维护额外文件
- `"update_url": "https://cdn.jsdelivr.net/gh/zfk6/adradar@main/update.json"` —— 读本仓库的 update.json，jsDelivr 加速，国内快

## 发版

本地双击 `一键发版.bat`，自动完成：版本号 +1 → 编译 → 建 Release → 上传 exe → 更新 update.json。
