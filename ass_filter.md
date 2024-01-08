以下均优先考虑最新 release；  
无论何时，需保证`制作-压制-播放`使用字幕滤镜的版本的一致性

# libass 系

## ASS 制作

一切以 libass 0.15.0+ 作为字幕渲染核心的字幕制作软件，包括且不限于[Aegisub wangqr fork](https://github.com/wangqr/Aegisub) v3.3.2+、[Aegisub TypesettingTools](https://github.com/TypesettingTools/Aegisub)，二者均可从各自的 Actions 中获取最新的测试版编译。

## ASS 压制

Avisynth:
 - [AssRender](https://github.com/pinterf/assrender)

Vapoursynth:
 - [AssRender-Vapoursynth](https://github.com/AmusementClub/assrender/releases)
 - ~~使用 libass 0.16.0 作为依赖编译的 Subtext：https://github.com/Masaiki/subtext/releases/tag/R3.1~~

## ASS 播放

- [mpv](https://mpv.io/installation/) 配置 `sub-ass-vsfilter-blur-compat=no`
- ~~[VLC](https://www.videolan.org/)（未做测试）~~
- MPC 系播放器使用 [pinterf/xy-VSFilter](https://github.com/pinterf/xy-VSFilter)、[XySubFilter_with_libass](https://github.com/Masaiki/xy-VSFilter)

# VSFilter 系

- Aegisub 替换 csri 目录下的 xy-vsfilter-aegisub32.dll / VSFilter.dll 为使用 [pf-xy-vsfilter](https://github.com/pinterf/xy-VSFilter) (>= 3.2.0.809)
- Aegisub 使用 r5.2.4 及其之后的 [VSFilterMod](https://github.com/sorayuki/VSFilterMod)

上述为 ASS 制作，压制、播放基本相同
