<!-- # 使用 Blender 在 Aegisub 中进行运动追踪 -->

## 环境

1. Aegisub
2. [Aegisub-Motion](https://github.com/TypesettingTools/Aegisub-Motion)：Aegisub lua 插件，用于解析和应用运动追踪的数据
3. Blender
4. [AAE Export](https://github.com/Akatmks/Akatsumekusa-Aegisub-Scripts?tab=readme-ov-file#aae-export)：Blender python 插件，用于导出 Aegisub-Motion 可以解析的运动追踪数据

### 基本流程

Aegisub-Motion 和 AAE Export 的安装和基本使用参照各项目 wiki 不再赘述，下面主要介绍的是基本流程的操作

*下文中的截图以 blender 3.6.0 英文版为例*

1. 打开 blender，选择 `General`，左上角选择 `Movie Clip Editor`，顶部选择 `Open` 选择你想用来运动追踪的视频

![](https://nekomoe.pages.dev/images/docs/Aegisub-motion-tracking-using-Blender/01.png)
![](https://nekomoe.pages.dev/images/docs/Aegisub-motion-tracking-using-Blender/02.png)
![](https://nekomoe.pages.dev/images/docs/Aegisub-motion-tracking-using-Blender/03.png)

2. 为了正确的索引视频，需要先勾选右上角的 `Proxy/Timecode`，`Timecode Index` 选择 `Record Run`，然后点击 `Build Proxy / Timecode`，这样 blender 会建立一个源视频 25% 长宽的视频用于帧索引，这个过程的时间长短取决于机器配置，在底部会有一个 `Build Proxies` 的进度条。在构建结束后，源视频目录下会建立一个 `BL_proxy/源视频名` 的文件夹，其中包含的就是 timecode 文件和 proxy 视频

    - *虽然在建立索引后帧顺序正确，但因为 blender 视频起始帧号是 1 所以整体帧号会向后偏移 1 帧，在用 Aegisub 中视频的帧号定位视频时需要加 1*

![](https://nekomoe.pages.dev/images/docs/Aegisub-motion-tracking-using-Blender/04.png)
![](https://nekomoe.pages.dev/images/docs/Aegisub-motion-tracking-using-Blender/05.png)

3. 跳转到需要追踪起始的帧，并选择正确的区间，使用 `ctrl + 鼠标左键` 点击建立追踪点，详细的追踪方法可以查看 [blender 的文档](https://docs.blender.org/manual/zh-hans/3.6/movie_clip/tracking/index.html)

![](https://nekomoe.pages.dev/images/docs/Aegisub-motion-tracking-using-Blender/06.png)

4. 追踪结束后，使用 AAE Export 导出数据（AAE Export 的文档中也记录了一些追踪的诀窍），一般是 `Copy` 到剪贴板

![](https://nekomoe.pages.dev/images/docs/Aegisub-motion-tracking-using-Blender/07.png)

5. 在 Aegisub 中选择需要使用追踪数据的行，选择 `Automation - Aegisub-Motion - Apply`，在弹出的对话框中选择需要作用的标签（override tags）

6. 清理 ass 文件中 Aegisub-Motion 产生的无用数据，可以使用 `Ikkoku clean`