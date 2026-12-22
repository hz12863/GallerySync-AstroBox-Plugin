# 手环相册同步（AstroBox 插件）

把手机/电脑上的照片压缩后，通过蓝牙发送到小米手环上的「相册」快应用（com.hz12863.gallery）。

## 功能

- 支持 JPG / PNG / WebP / HEIC；在 iPhone 上选择 HEIC 照片时会自动转换成 JPG，并自动纠正竖拍方向
- 可选清晰度/压缩档位，发送前显示预览与文件大小
- 配对手环上的「相册」快应用，发送进度实时显示
- 支持一次选择多张照片依次发送

## 用法

1. 在 AstroBox 资源商店安装手环快应用「手环相册」（支持手环 9 / 9 Pro / 10 / 10 Pro / 11）。
2. 在 AstroBox 插件商店安装本插件「手环相册同步」，并按提示授予权限。
3. 在手环上打开「相册」并停留在接收页面，然后在插件里选择照片发送。

## 目录

- `index.txt` 指向 `release/`
- `release/manifest.json`、`release/icon.png`、`release/gallery_sync.wasm`（Rust 编写，WASI 2 / 插件 API Level 3）
