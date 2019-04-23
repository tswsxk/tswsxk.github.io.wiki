# 色域与色彩深度

## 简介
色域决定了哪些颜色可以被表示，色彩深度决定了色彩之间的过度和变化有多么细腻。

色域包括：

* sRGB
* AdobeRGB
* ProPhotoRGB

色彩深度包括：

* 8位/通道
* 16位/通道
* 32位/通道

对画质要求高的工作空间设为 `ProPhotoRGB - 16位/通道`；最后输出的时候，建议生成 `sRGB - 8位/通道`；一般照片（只是发票圈那种）的工作空间也可以设置 `sRGB - 8位/通道`。

## 查看与设置

### 查看
在PS中查看当前照片的色域与色彩深度:
* 色彩深度：`图像 > 模式`

### 设置

### 导出
如果工作空间是 `ProPhotoRGB - 16位/通道` 的照片，导出时需要注意导出方式，如果以 `文件 > 存储为 > *.jpeg` 转为JPEG文件，会导致极为严重的[色偏问题](https://github.com/tswsxk/tswsxk.github.io/wiki/Photography#%E4%BF%AE%E5%AE%8C%E5%9B%BE%E5%AF%BC%E5%87%BA%E7%9A%84%E7%85%A7%E7%89%87%E8%89%B2%E5%BD%A9%E8%89%B2%E5%81%8F%E6%9E%81%E4%B8%BA%E4%B8%A5%E9%87%8D)。正确的导出姿势是 `文件 > 导出 > 存储为 Web 所用格式（旧版）...`（快捷键 Alt+Shift+Ctrl+S）。

#### 注意事项
##### 配置
记得勾选下列两个复选框：
* 嵌入颜色配置文件
* 转换为sRGB

##### 照片大小设置
一般网络分享照片的 `max(W, H)` 设置在 `1600~3000` 即可，建议 1600。

# 照片格式

一般会遇到的：

* JPEG
* TIFF
* RAW：不同家的相机出来的RAW格式后缀各不同，比如 索尼，尼康，奥林巴斯

# 后期流程

考虑三种常用格式：

* JPEG(J)
* TIFF(T)
* RAW(R)

总的来说，包括以下七个方面：

* 前期矫正：镜头、透视、污点、裁剪
* 全局定调：相机预设、基本面板
* 调色：HSL，曲线，原色，分离色调
* 局部强化：画笔，径向滤镜，渐变滤镜
* 特效：暗角，去雾，颗粒
* 锐化降噪
* 照片输出

根据是否可以设为通用设定，分为 General Setting 和 Individual Setting：
其中 General Setting 包括：
* 前期矫正：镜头、透视
  * 镜头: 镜头矫正选项卡内勾选 `删除色差` 和 `启用配置文件矫正` 即可。
  * 透视：变换工具（Shift+T）使用`自动`(那个A)。
* 全局定调：相机预设

Individual Setting 包括：

## General Setting


## Individual Setting
## 前期矫正：镜头、透视、污点、裁剪

# 调色：

## 全局定调：

# Q & A
## 修完图导出的照片色彩色偏极为严重
答：应该是修图时的色域是 ProPhotoRGB 或者 AdobeRGB，导出时直接`文件 > 存储为 > *.jpeg`导致的，可以参考[这里](https://github.com/tswsxk/tswsxk.github.io/wiki/Photography#%E5%AF%BC%E5%87%BA)解决。


