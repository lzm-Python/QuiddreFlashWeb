# Quiddre Flash Web

iOS 与 Samsung 设备识别，浏览器版。单文件静态页，无后端、无依赖、无上报，推上 GitHub 就自动部署成免费网页。

在线地址：https://lzm-python.github.io/QuiddreFlashWeb/

## 它能做什么

- 通过 WebUSB 枚举 Apple（05AC）与 Samsung（04E8）设备，读出 VID/PID、产品名、序列号
- 用与桌面版 `device.cpp` 完全相同的 PID 表判定模式：正常 / DFU / 恢复 / Download
- 粘一段设备管理器实例路径或 `lsusb` 输出，也能离线判定模式
- 内置 iPhone DFU、iPhone 恢复、三星 Download 三种进入方式的按键时序
- 全量本地运行，页面不发送任何请求

## 它做不到什么

WebUSB 在 Windows 上只认 WinUSB 驱动的设备。原厂驱动（Apple Mobile Device、三星 MTP/Odin）在占用设备时，浏览器拿不到句柄，`requestDevice` 会直接报 `SecurityError`。

想真正读到设备，需要先用 Zadig 把对应接口换成 WinUSB：Options → List All Devices → 选中设备 → Replace Driver。代价是 iTunes / Odin 将不再识别该设备，可在设备管理器中回滚。macOS 与 Linux 同样受系统驱动占用限制。

因此网页版的定位是：识别逻辑、模式库、操作流程随处可用；真刷机走桌面原生版。

## 红线（与桌面版一致）

不碰激活锁、不改 IMEI、不写入未签名固件。页面只读 USB 描述符，不做任何写入。

## 部署

`main` 分支任意推送触发 `.github/workflows/pages.yml`，构建产物发布到 GitHub Pages。首次运行由 `configure-pages` 自动开启 Pages（`enablement: true`）。

本地预览：直接双击 `index.html`。注意 WebUSB 需要安全上下文，`file://` 下可以打开页面但读不到设备，请用 `https://` 或 `http://localhost`。

## 目录

```
index.html                     整站，CSS 与 JS 全部内联
.github/workflows/pages.yml    自动部署到 GitHub Pages
```

## 相关

- 桌面原生版：https://github.com/lzm-Python/QuiddreFlashNative
- 旧 Python 版：https://github.com/lzm-Python/QuiddreFlash
