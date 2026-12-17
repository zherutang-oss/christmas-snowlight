# Christmas Snowlight

**[下载可编辑项目 ZIP](https://github.com/zherutang-oss/christmas-snowlight/archive/refs/heads/main.zip)**　·　[在线编辑](https://zherutang-oss.github.io/christmas-snowlight/editor.html)　·　[体验小屋](https://zherutang-oss.github.io/christmas-snowlight/)　·　[演示视频](https://zherutang-oss.github.io/christmas-snowlight/demo.mp4)

## 做一间自己的圣诞小屋

1. 在电脑上下载上方 ZIP，解压后用 Chrome 或 Edge 打开 **`editor.html`**，即可开始编辑。无需安装或登录。
2. 在「礼盒」选择位置，上传照片或实物图片，填写可选祝福，点「预览拆盒」。第 4、6、8 个礼盒预置了相机、香水和小熊，都可以替换。
3. 在「圣诞袜」「相册」「信笺」「音乐与声音」里设置其他内容。相册支持 24 张照片，开场和小屋音乐可以分开设置。
4. 点「保存到本机」并体验效果。回到湖边或屋内，点铅笔或按 **M** 可以继续编辑。
5. 点「导出赠送版」下载 `Merry-Christmas-Gift.html`，对方可在电脑浏览器中打开观看。赠送版包含你选的素材，文件未加密，请只交给预期收件人。

只需要编辑器？打开 [在线编辑](https://zherutang-oss.github.io/christmas-snowlight/editor.html)，点右上方「下载离线编辑版」，即可单独下载约 25 MB 的 `editor.html`。也可以从 [GitHub 文件页](https://github.com/zherutang-oss/christmas-snowlight/blob/main/editor.html) 点击 **Download raw file**。

> 草稿仅保存在当前浏览器的本地存储中。请用同一个浏览器和同一路径继续编辑。在线版和离线版的草稿相互独立，清除浏览器数据可能丢失草稿。编辑器不会把个人素材上传到仓库。导出的文件供观看，不能作为可编辑草稿重新导入。

## 探索小屋

[![极光下，粒子圣诞树在冰湖中央亮起，岸边是一座暖光小屋](preview.jpg)](https://zherutang-oss.github.io/christmas-snowlight/)

一颗星从湖面盘旋升起，越靠近树顶越慢。等五角星亮起来，点一下右侧窗户透着暖光的小屋。

- **圣诞树旁**　拆开礼盒，找找相机、香水和围巾小熊。收起礼物特写后，它会在盒子上方漂浮。
- **壁炉前**　拉一拉圣诞袜，摸摸戴圣诞帽的橘猫。靠近时能听见木柴燃烧的声音。
- **书桌上**　拨动水晶球、翻看相册、拆开信封。点唱片机可以开关音乐。

手机上建议横屏体验。浏览器如需手势启动声音，轻点播放按钮。电脑上可按 Esc 返回上一层。

## 本地运行

下载仓库后直接用支持 WebGL 2 的浏览器打开 `index.html`，也可以在仓库根目录运行 `python3 -m http.server 8000 --bind 127.0.0.1`，访问 [本机页面](http://127.0.0.1:8000/)。

`index.html` 内嵌场景、示例礼物、着色器和音效代码，无需安装依赖。搜索 `particleStar` 可找到五角星粒子的采样方式，搜索 `function lake(` 可调整螺旋上升曲线。体验页仅展示示例内容。编辑器和体验页都不连接私人发布服务。

## 致谢

交互灵感来自 [christmas-parlour](https://github.com/xuxufei12/christmas-parlour)。使用 Three.js 与 Great Vibes 字体，许可声明保留在页面源码中。

编辑器的本地自动抠图使用 ONNX Runtime Web 和 U²-Net 轻量模型。相关许可证与来源保留在 `editor.html` 中。
