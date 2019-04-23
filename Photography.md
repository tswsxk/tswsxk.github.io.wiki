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

一般网络分享照片的 `max(W, H)` 设置在 `1600~3000` 即可，建议 1600。

# 照片格式

一般会遇到的：

* JPEG
* TIFF
* RAW：不同家的相机出来的RAW格式后缀各不同，比如 索尼，尼康，奥林巴斯

# Q & A
## 修完图导出的照片色彩色偏极为严重
答：应该是修图时的色域是 ProPhotoRGB 或者 AdobeRGB，导出时直接`文件 > 存储为 > *.jpeg`导致的，可以参考[这里](https://github.com/tswsxk/tswsxk.github.io/wiki/Photography#%E5%AF%BC%E5%87%BA)解决。


