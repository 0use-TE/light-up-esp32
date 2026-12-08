# 点亮 ESP32 · light-up-esp32

ESP32 DevKit V1 开发板的 3D 动画：爆炸拆解、逐个组装并讲解每个模块，然后演示插 USB 供电、进入下载模式、烧录 flash、复位启动，最后点亮 GPIO2 上的蓝色 LED。

基于 three.js，单页面，无需构建。

## 本地运行

浏览器不允许以 `file://` 加载 ES 模块，需要起一个本地服务器：

```bash
python3 -m http.server 8765
```

然后打开 <http://localhost:8765/>。页面从 jsDelivr 加载 three.js，需要联网。

## 操作

- 空格：播放 / 暂停；← →：快退 / 快进 5 秒
- 拖动底部时间轴跳到任意章节
- “自由视角”：用鼠标旋转、缩放模型

## 部署

推送到 `main` 分支后，`.github/workflows/pages.yml` 会自动发布到 GitHub Pages。

## 致谢

`js/` 目录下的 3D 开发板建模代码来自 [Robotics Lab](https://robotics-lab-app.vercel.app/)。
