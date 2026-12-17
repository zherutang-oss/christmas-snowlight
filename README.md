# Christmas Snowlight

[进入圣诞小屋](https://zherutang-oss.github.io/christmas-snowlight/) · [观看 74 秒演示](https://zherutang-oss.github.io/christmas-snowlight/demo.mp4)

[![极光下，粒子圣诞树在冰湖中央亮起，岸边是一座暖光小屋](preview.jpg)](https://zherutang-oss.github.io/christmas-snowlight/)

一颗星从湖面盘旋升起，越靠近树顶越慢。等五角星亮起来，点一下右侧窗户透着暖光的小屋。

- **圣诞树旁**　拆开礼盒，找找相机、香水和围巾小熊。收起礼物特写后，它会在盒子上方漂浮。
- **壁炉前**　拉一拉圣诞袜，摸摸戴圣诞帽的橘猫。靠近时能听见木柴燃烧的声音。
- **书桌上**　拨动水晶球、翻看相册、拆开信封。点唱片机可以开关音乐。

手机上建议横屏体验。浏览器如需手势启动声音，轻点播放按钮。电脑上可按 Esc 返回上一层。

## 本地运行

下载仓库后直接用支持 WebGL 2 的浏览器打开 `index.html`，也可以在仓库根目录运行 `python3 -m http.server 8000 --bind 127.0.0.1`，访问 [本机页面](http://127.0.0.1:8000/)。

`index.html` 内嵌场景、示例礼物、着色器和音效代码，无需安装依赖。搜索 `particleStar` 可找到五角星粒子的采样方式，搜索 `function lake(` 可调整螺旋上升曲线。公开版仅展示示例内容，不连接私人发布服务。

## 致谢

交互灵感来自 [christmas-parlour](https://github.com/xuxufei12/christmas-parlour)。使用 Three.js 与 Great Vibes 字体，许可声明保留在页面源码中。
