# 蚀翼 · Vesper

A silent screen saver for Windows and macOS. Webb’s portrait of a newborn star opens into two wings of silver and amber dust. The light moves with the particles as they turn in depth.

**[Download for Windows x64](https://github.com/reallamberry-hyun/vesper/releases/download/windows-v1.0.0/Vesper-1.0.0-Windows-x64.zip)**　·　**[Download for Mac](https://github.com/reallamberry-hyun/vesper/releases/download/v1.0.0/Vesper-1.0.0-macOS.zip)**　·　[中文安装说明](#中文安装说明)

![Two veils of silver and warm stardust unfold against a black background.](./vesper.jpg)

[Protostar L1527](https://esawebb.org/images/weic2219a/) — NASA, ESA, CSA, and STScI, J. DePasquale (STScI). [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Recoloured, mapped to a 3D point cloud and animated for Vesper.

## Choose your edition

| Version 1.0.0 | System | File | Verify |
| --- | --- | --- | --- |
| [Windows x64](https://github.com/reallamberry-hyun/vesper/releases/tag/windows-v1.0.0) | Windows 10 (1703+) or 11 · Intel / AMD x64 | `Vesper.scr` | [SHA-256](https://github.com/reallamberry-hyun/vesper/releases/download/windows-v1.0.0/Vesper-1.0.0-Windows-x64.zip.sha256) |
| [macOS Universal](https://github.com/reallamberry-hyun/vesper/releases/tag/v1.0.0) | macOS 12+ · Apple silicon / Intel | `蚀翼.saver` | [SHA-256](https://github.com/reallamberry-hyun/vesper/releases/download/v1.0.0/Vesper-1.0.0-macOS.zip.sha256) |

Both editions render the same 1,089,787-point scene locally. Windows uses Direct3D 11 and macOS uses Metal. Software mode and power-saving settings may reduce the sample count. The ZIPs include source code and build instructions.

### Windows

1. Verify the [Windows ZIP](https://github.com/reallamberry-hyun/vesper/releases/download/windows-v1.0.0/Vesper-1.0.0-Windows-x64.zip) against its checksum with `Get-FileHash .\Vesper-1.0.0-Windows-x64.zip` in PowerShell. Extract it to a local folder you plan to keep.
2. Double-click **Vesper.scr** to preview. Move the mouse or press a key to exit. Right-click the file and select **Install**. On Windows 11, look under **Show more options** if needed.
3. Select **Vesper**, choose a wait time and click **Apply**. To remove it, choose another [screen saver](https://support.microsoft.com/en-us/windows/experience/configure-a-screen-saver-in-windows) or **None** before deleting the file.

A `.scr` file is executable. This build is unsigned. Check its origin and keep system protections enabled. If a policy blocks installation, stop there.

[Windows verification](https://github.com/reallamberry-hyun/vesper/actions/runs/52568818712) covered the distributed binary and a Microsoft C++ rebuild on Windows Server 2025. It checked the preview window, key exit, shader compilation and image agreement between Direct3D WARP and the CPU renderer. Physical GPUs and multi-monitor setups remain untested.

### macOS

1. Save the [Mac ZIP](https://github.com/reallamberry-hyun/vesper/releases/download/v1.0.0/Vesper-1.0.0-macOS.zip) with its checksum and run `shasum -a 256 -c Vesper-1.0.0-macOS.zip.sha256` in that folder. Unzip and open **蚀翼.saver**. Follow the installation prompt for your user account.
2. In macOS 26, open **System Settings → Wallpaper → Screen Saver → Custom → Other → Show All**. Choose **蚀翼**. The location varies on earlier versions of macOS.
3. To remove it, select another screen saver, then remove `蚀翼.saver` from `~/Library/Screen Savers/`.

This build is ad hoc signed. It has no Developer ID signature or Apple notarization, so macOS may block it. Review [Apple’s guidance](https://support.apple.com/102445). Keep system protections enabled. Stop if macOS reports damage or malware. Loading and software rendering were tested on Apple silicon running macOS 26.4. Intel hardware has not been tested.

### Build locally

- **Windows** · Keep `Vesper.scr` beside `Source`. In an x64 Native Tools Command Prompt for Visual Studio with the Desktop development with C++ workload and Windows SDK, run `Source\build.cmd`. It extracts the point cloud as data, checks its SHA-256 and writes `Source\build\Vesper.scr`.
- **Mac** · With Xcode and the Metal toolchain installed, run `bash Source/build.sh` in the extracted folder. It uses the included point cloud and thumbnails to create `LocalBuild/蚀翼.saver`.

## 中文安装说明

《蚀翼》将韦布空间望远镜拍摄的原恒星 L1527 化为约 109 万个粒子。银蓝色和暖金色的尘埃随着双翼的舒展聚拢、散开。两个版本均在本机实时绘制，无声，无需联网。原图署名与许可见预览图下方。

**[下载 Windows x64 版](https://github.com/reallamberry-hyun/vesper/releases/download/windows-v1.0.0/Vesper-1.0.0-Windows-x64.zip)**　·　适用于 Windows 10（1703 及以上）和 Windows 11 的 64 位 Intel 或 AMD 电脑。

1. 核对来源和校验值，完整解压到一个准备长期保留的文件夹。双击 **Vesper.scr** 预览，移动鼠标或按键即可退出。
2. 右键单击 **Vesper.scr → 安装**。Windows 11 中可能需要先点“显示更多选项”。选中 **Vesper**，设置等待时间，点“应用”。
3. 之后可在 **设置 → 个性化 → 锁屏界面 → 屏幕保护程序** 中调整。卸载时先选择其他屏保或“无”，应用后再删除文件。[微软设置指南](https://support.microsoft.com/zh-cn/windows/experience/configure-a-screen-saver-in-windows)

Windows 版为未签名的可执行文件。已通过 Windows Server 2025 上的自动测试，使用 Direct3D WARP 验证画面与动画，独立显卡和多屏组合尚未实机测试。

**[下载 macOS 通用版](https://github.com/reallamberry-hyun/vesper/releases/download/v1.0.0/Vesper-1.0.0-macOS.zip)**　·　面向 macOS 12 及以上版本，包含 Apple 芯片和 Intel 两种架构。

1. 解压后双击 **蚀翼.saver**，根据提示为当前用户安装。
2. 在 macOS 26 中打开 **系统设置 → 墙纸 → 屏幕保护程序 → 自定义 → 其他 → 全部显示**，选择 **蚀翼**。旧版系统的入口可能不同。

Mac 版使用本地临时签名，未经 Apple 公证。已在 Apple 芯片的 macOS 26.4 上测试加载和软件绘制，尚未在 Intel 实机测试。[Apple 安全说明](https://support.apple.com/zh-cn/102445)

请保留系统安全防护和恢复时的登录要求。如遇恶意软件警告或设备策略拦截，请停止安装。两个压缩包内都附有源码和本地构建说明。
