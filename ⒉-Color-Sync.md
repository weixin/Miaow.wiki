> ### [WiKi Video here](http://wximg.gtimg.com/tmt/app/WeSketch/colorsync.mp4) for English users.

### 本功能用于团队约定一套颜色标准，并用于团队成员快速协同。

![color](https://raw.githubusercontent.com/weixin/WeSketch/gh-pages/docs/gif/color.gif)

## 快速开始

   新建一个 Sketch 画板，选择 WeSketch => 管理色板 => 同步色板，本插件为您提供了一个可使用的示例。

   选择 WeUI 点击确定，你所打开的画板，会下载已经在放在 http 服务器的色板并导入到你现在的画板。

   在你颜色设置的 Document Colors 面板可以看到已经同步的颜色标准库。

## 如何设置

   打开 WeSketch => 同步源设置。界面中出现如下界面。
   
   按照示例新增一个你已经制作好的并上传到网络的 UIKit 地址配置到界面中的输入框中。
   
   有些团队可能使用 DropBox 同步团队 UIKit 到本地，我们也提供了选择本地文件同步的能力。点击文件夹 logo 即可选择。
   
   ### 特别注意：若同时配置 UIKit 及颜色库地址到一个项目中，同步 UIKit 同时会同步你的颜色库内容。但单独同步颜色库不会同步 UIKit 库。

## 如何制作自己的颜色库

### 导出色板

   先将你需要制作的颜色添加到 Document Colors 中，然后点击导出色板，插件会将颜色内容导出成 JSON 文件，将此文件存放在 http 服务器或使用 DropBox 等工具进行同步即可。