# Gaussian Scene Studio

基于 Gausseous 的浏览器端 3D 高斯与网格场景编辑器。支持本地导入高斯 PLY、GLB、OBJ，摄影机关键帧、场景外观及图片／视频导出。

模型文件在浏览器中读取。部分脚本依赖公开 CDN，使用时需要网络；不同浏览器和设备对大模型、4K 输出与视频编码的支持可能不同。OBJ 的独立 MTL 与贴图目前不会自动加载。

## 来源与许可

- Gausseous 原项目：[quixbrics/gausseous](https://github.com/quixbrics/gausseous)，原始许可见 `LICENSE`。
- SuperSplat：包含在 `supersplat/`，版权和许可见 `supersplat/LICENSE`。
- 3dgs-weather 的雪效果：见 `vendor/3dgs-weather/README.md`、GPL-3.0 许可与第三方声明。原始源码和修改后的模块均位于该目录。

项目含有不同许可的组件，使用和再分发请同时遵守对应许可。
