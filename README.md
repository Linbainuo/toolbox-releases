# 林白糯工具箱

林白糯工具箱的官方版本发布与更新下载仓库。

## 下载

[下载工具箱 Build 58（Windows）](https://github.com/Linbainuo/toolbox-releases/releases/download/v0.0.3-r7/LinBainuoToolbox.exe) · [查看此版本与校验文件](https://github.com/Linbainuo/toolbox-releases/releases/tag/v0.0.3-r7) · [所有版本](https://github.com/Linbainuo/toolbox-releases/releases)

## 从独立插件迁移

从 Build 58 起，Illustrator Live Link 和 Painter 图层轮盘统一通过林白糯工具箱更新。已经安装工具箱的用户可先在「设置 → 工具箱更新」检查新版。未安装工具箱的用户可从上方下载。请保留原插件和个人设置，保存正在编辑的项目后再升级。

- **Illustrator Live Link**　分别进入 Blender 和 Illustrator 页面，选择目标软件版本并更新 Live Link。两端都升级到 1.2.4 后重新启动。若已安装更高版本，请使用与之匹配的新版工具箱。
- **Painter 图层轮盘**　关闭 Painter，在工具箱的 Painter 页面更新「轮盘工具」至 1.1.1。工具箱会备份原插件并保留轮盘、组合和快捷键配置。

升级工具箱后，还需要在各软件页面更新已安装的插件。新版插件的设置页提供本页入口。若旧独立版检查更新失败，请直接从工具箱升级。无需单独下载热修 DLL。

本仓库仅用于发布成品、版本信息与更新说明，不上传工具箱界面的项目源码。

## 更新

接入更新功能的工具箱会在启动后检查已发布的版本。也可以打开 **设置 → 工具箱更新 → 检查更新**。

发现新版后，点击 **下载新版** 并选择保存位置。下载完成且校验通过后，退出旧版，再运行新版工具箱。

测试版使用递增的构建号识别更新，界面显示的版本名可能保持不变。

## 运行环境

Windows 10 / 11，.NET Framework 4.8。

工具箱与各插件的版本分别维护；具体软件兼容性以工具箱中的插件说明为准。


## 轮盘插件许可

原版 Radial Layer Tools 的 MIT 许可与第三方声明仅适用于该插件的相应内容。

<details>
<summary>Radial Layer Tools · License and third-party notices</summary>

MIT License

Copyright (c) 2026 Linbainuo

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

### Third-Party Notices

Radial Layer Tools is an independent community project for Adobe Substance 3D Painter. It is not affiliated with, sponsored by, or endorsed by Adobe.

Adobe, Substance 3D Painter, and related product names and marks are trademarks or registered trademarks of Adobe and their respective owners.

The MIT License for Radial Layer Tools applies to the original project code. Any icon or visual compatibility resource that originates from, is derived from, or reproduces the appearance of third-party application UI is not relicensed under MIT; rights in those materials remain with their respective owners.

The repository intentionally excludes archived prototypes and third-party reference implementations used during local design research.

The GitHub mark shown in the update settings is sourced from [Primer Octicons](https://github.com/primer/octicons), copyright GitHub, Inc., and distributed under the MIT license. Its fill color is adapted for visibility in Painter's dark interface. Use of the GitHub logo is also subject to the [GitHub logo guidelines](https://github.com/logos).

</details>
