# 复变函数可视化

两个可交互的单文件网页，用动画和可拖动参数讲清《复变函数与积分变换》里最重要的两个工具：

- **傅立叶变换**：把信号拆成一圈一圈的旋转
- **拉普拉斯变换**：把微分方程变成代数运算

页面全部由 HTML / CSS / JavaScript 与 Canvas 实时计算，无框架、无 CDN、无需联网。每个页面都是一个独立的 HTML 文件，双击即可打开。

## 在线预览

- [傅立叶变换](https://hubyuan30.github.io/complex-analysis-visualization/fourier/)
- [拉普拉斯变换](https://hubyuan30.github.io/complex-analysis-visualization/laplace/)

## 预览

### 傅立叶变换：把世界拆成一圈一圈的旋转

![傅立叶变换预览](screenshots/fourier.png)

9 个交互实验：旋转与投影、圆链叠加、缠绕机、时频对偶、滤波、采样与混叠、STFT、DFT、声音合成。从复指数出发，把频谱、采样、时频分析和 Web Audio 串成一条线。

### 拉普拉斯变换：把微分方程，变成代数运算

![拉普拉斯变换预览](screenshots/laplace.png)

8 个交互实验：复指数探针、s 平面、极点与稳定性、微分方程、收敛域、常见变换对、概率论中的拉普拉斯。重点回答「极点为什么决定命运」和「微分为什么变成乘法」。

## 页面

| 页面 | 文件 | 关键词 |
| --- | --- | --- |
| 傅立叶变换 | `fourier/index.html` | 旋转投影、傅里叶级数、频谱、采样、STFT、DFT |
| 拉普拉斯变换 | `laplace/index.html` | s 平面、极点、收敛域、传递函数、概率论 |

## 打开方式

**方式一：直接双击**

- `fourier/index.html`
- `laplace/index.html`

**方式二：本地服务器**

```bash
python -m http.server 8000
```

然后访问 `http://localhost:8000/fourier/` 或 `http://localhost:8000/laplace/`。

> 声音章节需要先点击页面里的播放按钮；浏览器要求用户手势后才允许出声。

## 目录结构

```text
.
├── fourier/
│   └── index.html   # 傅立叶变换可视化
├── laplace/
│   └── index.html   # 拉普拉斯变换可视化
├── screenshots/
│   ├── fourier.png
│   └── laplace.png
└── README.md
```

## 技术说明

- 单文件：CSS 与 JavaScript 已内联，复制任意一个 HTML 即可离线运行。
- 绘图：Canvas 2D 实时计算，无图片素材。
- 声音：Web Audio API 实时合成，不加载音频文件。
- 依赖：零外部依赖，无构建步骤。

## 说明

内容用于课程学习与演示。页面中的公式与数值均由浏览器实时计算。
