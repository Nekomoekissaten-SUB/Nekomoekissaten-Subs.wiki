<!-- # Recommendations to follow for ASS production -->

## ASS 文件相关

### `Script Info` 部分
    
- `ScriptType` 使用 `v4.00+`

- `ScaledBorderAndShadow` 保持为 `yes`

- `YCbCr Matrix` 使用与视频相同的 YCbCr（YUV）色彩空间，或者 `None`
    - 现代 SDR 日本动画通常为 TV.709（tv-range BT.709），HDR 使用 `None`
    - HDR 相关讨论可以以 https://github.com/libass/libass/pull/746 为基础去查看

- `Title` 值为不带后缀名的文件名
    
    - 比如 `[Nekomoe kissaten] Boku no Kokoro no Yabai Yatsu [01][Web].JPSC.ass` 的 `Title` 应为 `[Nekomoe kissaten] Boku no Kokoro no Yabai Yatsu [01][Web].JPSC`

- 一般情况下不保留 `;` 起始的注释行，如需保留，请把 `;` 改为 `!:`

- 正确设置 `LayoutResX / Y` 与 `PlayResX / Y`，且在一部作品内统一使用不要随意更改

    1. 下文中，制作字幕时使用视频的分辨率略称为视频分辨率（不讨论 PAR 不为 1:1 的视频），讨论的 libass 版本 >= 0.15.0
    
    2. 一般情况下使用与视频分辨率相同的值，如使用 `1920x1080` 的视频，则二者均设置为 `1920x1080`
    
    3. 如果 `PlayResX / Y` 与视频分辨率不同，如视频为 `1920x1080`，PlayRes 为 `1280x720`，则需要先判断 Aegisub 是否包含 [Fix rendering with libass to match xy-VSFilter](https://github.com/wangqr/Aegisub/pull/134) 的 bugfix（因为版本混乱，可以粗暴界定 2022.05 之后的 build 都修复了此 bug）

        - 如果未修复
            
            - 制作使用的字幕滤镜是 VSFilter 系列，LayoutRes = 视频分辨率
            - 制作使用的字幕滤镜是 libass 系列，LayoutRes = PlayRes
        
        - 如果已修复
            
            - 制作使用的字幕滤镜是 VSFilter 系列，LayoutRes = 视频分辨率
            - 制作使用的字幕滤镜是 libass，LayoutRes = 视频分辨率
            - 制作使用的字幕滤镜是 assrender_ob，LayoutRes = PlayRes

### `Styles` 部分

- 一定要定义 `Default` 样式

- 尽量不改动 `Spacing`（字符间距）

- `Encoding` 必须为 1

- `Fontname`（字体名称）尽量选用多语言多平台可以识别的 English Familyname (GDI style)  *待扩展*

### `Events` 部分

- 不要使用未在 `Styles` 中定义的样式

- 对话、歌词、屏幕字等采用不同的样式，同时注意调整层级，防止屏幕字覆盖对话字幕

- 双语字幕对日文和中文使用不同的 Layer（层级）

- 不同语言使用相应地区语言字体，西文可以看情况使用主体语言字体

    - 如日文部分使用日文字体。不要使用中文字体

- 不要使用仅在 VSFilterMod 支持的标签

- 尽量不要使用 `\h`，需要连续空格或需要在行首使用空格时，可以使用全宽空格配合 `\fscx` 标签进行调整

### 其余部分

- 不要使用 ASS 内嵌字体、图片等二进制编码文件

- 成品文件中去除无意义的非常规 Section，如 `Aegisub Project Garbage`、`Aegisub Extradata` 等


## 时间轴相关

- 一般在上一集的成品 `.ass` 字幕上进行修改，注意不要改动既定的脚本分辨率

- 根据场景切换判断是否调整轴的开始与结束

    - *Aegisub* 中可以借助非平均时间生成的 *keyframe* 进行辅助判断
    
    - 建议单句轴的结束或开始时间距离最近有效场景切换帧小于 200 毫秒内时直接对齐该关键帧，但应根据实际观感确定，不可机械对齐

- 对于连续两句轴应根据具体情况做适度调整

    - 上句轴的结束时间和下句轴的开始时间的时间差小于 200 毫秒时，建议两句轴紧贴，避免出现闪动影响观感
    
    - 上句轴的结束时间和下句轴的开始时间重叠时，应根据具体情况，选择以下几种处理之一：
        - 一句在上，一句在下，通常是逻辑上更为重要的那句在下
        - 一句在左，一句在右，多适用于非背景音的多人（同时）说话
        - 两句平分时间，后一句的开始时间一般略提前一些，多适用于后一句突然打断上一句

- 轴的开始和结束一般不需要紧贴音频，前后可以留出 100 毫秒左右的间隙，前间隙一般略长
