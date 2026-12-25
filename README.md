# 蚀翼 · Vesper

A silent macOS screen saver that turns Webb’s portrait of a newborn star into a pair of slowly unfolding wings. All 1,089,787 particles move together in three dimensions. The animation runs locally with Metal and has a software fallback.

[**Download for Mac · 1.0.0**](https://github.com/reallamberry-hyun/vesper/releases/download/v1.0.0/Vesper-1.0.0-macOS.zip)　·　[SHA-256](https://github.com/reallamberry-hyun/vesper/releases/download/v1.0.0/Vesper-1.0.0-macOS.zip.sha256)　·　[中文安装说明](#中文安装说明)

![Two veils of silver and warm stardust unfold against a black background.](./vesper.jpg)

[Protostar L1527](https://esawebb.org/images/weic2219a/) — NASA, ESA, CSA, and STScI, J. DePasquale (STScI). [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Recoloured, mapped to a 3D point cloud and animated for Vesper.

## Install

The universal binary targets macOS 12 or later on Apple silicon and Intel. Loading and software rendering were tested on Apple silicon running macOS 26.4. Intel hardware has not been tested.

1. Download and unzip **Vesper-1.0.0-macOS.zip**. The folder includes the screen saver, buildable source and a short guide.
2. Open **蚀翼.saver** and follow the installation prompt for your user account.
3. In macOS 26, open **System Settings → Wallpaper → Screen Saver → Custom → Other → Show All**. Choose **蚀翼**. The location varies on earlier versions of macOS.

For automatic playback, set the screen saver to start before the display goes to sleep. Leave your password requirements in place.

**Signing** · This build is ad hoc signed. It has no Developer ID signature or Apple notarization, so macOS may block it. Check the download and review [Apple’s guidance](https://support.apple.com/102445). Keep system protections enabled. Stop if macOS reports damage or malware.

**Verify** · Save the ZIP and its checksum file in the same folder. From that folder, run `shasum -a 256 -c Vesper-1.0.0-macOS.zip.sha256`.

**Build locally** · With Xcode and the Metal toolchain installed, run `bash Source/build.sh` in the extracted folder. The script uses the included point cloud and thumbnails to create `LocalBuild/蚀翼.saver`. It does not install anything.

**Uninstall** · Select another screen saver, then remove `蚀翼.saver` from `~/Library/Screen Savers/`.

## 中文安装说明

《蚀翼》将韦布空间望远镜拍摄的原恒星 L1527 转成 109 万个粒子。冷银色的薄雾逐渐舒展，聚成亮边，再散回黑暗。屏保在本机实时绘制，无声、无需联网。

1. [下载通用版安装包](https://github.com/reallamberry-hyun/vesper/releases/download/v1.0.0/Vesper-1.0.0-macOS.zip)，解压后双击 **蚀翼.saver**，根据提示为当前用户安装。
2. 在 macOS 26 中打开 **系统设置 → 墙纸 → 屏幕保护程序 → 自定义 → 其他 → 全部显示**，选择 **蚀翼**。旧版系统的入口可能不同。
3. 如需自动播放，请让屏保先于显示器休眠启动，保留原有的密码要求。

安装包面向 macOS 12 及以上版本，包含 Apple 芯片和 Intel 两种架构。已在 Apple 芯片的 macOS 26.4 上测试加载和软件绘制，尚未在 Intel 实机测试。

这是本地临时签名版，没有开发者 ID 签名或 Apple 公证。macOS 可能会拦截安装。请先核对下载来源与校验值，再参考 [Apple 的安全说明](https://support.apple.com/zh-cn/102445)。请勿关闭系统安全防护。如遇文件损坏或恶意软件警告，请停止安装。

压缩包内附源代码、本地构建脚本和卸载说明。原图署名与许可见上方预览图下方。
