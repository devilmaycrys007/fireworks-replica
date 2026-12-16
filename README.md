# 画一朵烟花 · 烟花模拟器

一个无需安装依赖、可直接在现代浏览器中运行的烟花绘画与模拟页面。

## 使用方式

直接用浏览器打开 `index.html` 即可。也可以在项目目录启动任意静态文件服务器后访问该页面。

## 项目文件

- `index.html`：页面结构、样式和交互逻辑。

## 更新记录

- **烟花渲染性能优化**：以预渲染发光粒子贴图缓存替代每帧 `shadowBlur` 实时模糊；按颜色合批绘制拖尾；缓存静态夜空背景；消除发射与绽放中段的同步 `toDataURL` 阻塞；优化移动与图形拖拽时的画布重绘性能。
- **烟花位置自适应**：按图案实际边界自动居中并限制缩放比例，避开顶部栏与底部地平线区域，解决画布顶端图案超出屏幕上方的问题。
- **照片导入与编辑**：上传照片自动逐级降采样至适合画布的分辨率并覆盖当前画布（支持撤销），可直接在照片基础上继续绘画编辑。
- **色彩还原优化**：改用 `source-over` 真实色彩叠加与自适应 2D 均匀采样，修复颜色量化溢出导致的色偏问题，使烟花颜色与上传图片尽量一致。
- **作品集与界面精简**：作品集新增单个删除（`✕`）与「清空全部」功能；移除顶部冗余照片按钮及「发射烟花」旁的纯装饰图标。

## 参考来源

- 页面设计与玩法参考：[Doodle Fireworks Simulator](https://fireworkssimulator.kosukuma.com/)。
- 项目实现源文件：本仓库的 [`index.html`](./index.html)。
- 画布绘制与动画：MDN [Canvas API](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API) 和 [CanvasRenderingContext2D](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D)。
- 鼠标与触控绘图输入：MDN [Pointer events](https://developer.mozilla.org/en-US/docs/Web/API/Pointer_events)。
- 本地作品集存储：MDN [Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API)。

本项目没有引入第三方 JavaScript 库、外部图片或其他外部资源。
