# MathLab · 数析实验室

工科数学分析数智实践大作业 A2：知识点交互网页。

## 使用

在电脑上解压，双击 `index.html` 即可在现代浏览器打开。整个网站的 CSS 和 JavaScript 都包含在该 HTML 文件中，完全离线，不需要 Node.js、Python、服务器或 API 密钥。手机建议使用部署后的公网网页。

## 十个实验

| 章节 | 实验 | 交互参数 |
|---|---|---|
| 极限与连续 | ε-N | 数列、ε、N |
| 极限与连续 | ε-δ | 函数、x₀、ε、δ |
| 极限与连续 | 无穷小阶数 | 模型、距离、方向 |
| 极限与连续 | 间断点与连续性 | 模型、左右参数、点值 |
| 导数与中值定理 | 导数几何意义 | 函数、切点、步长、方向 |
| 导数与中值定理 | 连续与可导 | 模型、斜率或幂指数、点值、步长 |
| 导数与中值定理 | 罗尔与拉格朗日 | 函数模式、区间参数 |
| 导数应用 | 泰勒逼近 | 函数、阶数、中心、检测点 |
| 导数应用 | 单调性与极值、凹凸性 | 系数、探测位置、图层 |
| 导数应用 | 牛顿迭代 | S、正初值、次数 |

每个实验有可实时更新的图像、数值、数学公式、条件辨析和一题小测。有限图像采样不构成数学证明。牛顿迭代只讨论平方根的正初值模型；中值定理仅计算预设解析函数；泰勒函数限定为 sin、cos、exp；凹凸性用曲线形状表达以避免不同教材术语差异。

## GitHub Pages 发布（无需命令行）

1. 登录 https://github.com/new ，新建公共仓库 `mathlab`。
2. 将本项目解压后的 `index.html` 和 `README.md` 上传至仓库根目录（可同时上传 `TESTING.md` 与 `.nojekyll`，后者不是必需的）。不要直接上传 ZIP，也不要将外层文件夹整体作为子目录上传。
3. 点击 Commit changes 提交文件；确认仓库主分支名称为 `main`（若不同则使用实际分支）。
4. 打开仓库 Settings → Pages → Build and deployment → Source，选择 Deploy from a branch。
5. Branch 选 `main`，目录选 `/ (root)`，点击 Save。
6. 查看 Actions 或 Pages 的发布状态。发布成功后 Settings → Pages 会显示实际网址，通常为 `https://你的GitHub用户名.github.io/mathlab/`。
7. 在无痕窗口和手机网络打开实际链接，逐一测试实验。中国大陆网络访问可能不稳定，请保留离线 HTML 作为备份。

官方文档：https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## 源码结构

`index.html` 是完整且可编辑的源文件：开头是样式，中间是页面结构，后面的 JavaScript 分成数学计算、SVG 绘图、十个模块配置、交互界面、内置自检五个部分。使用 VS Code 即可编辑。无外部依赖或远程请求。实验入口支持 URL hash，例如 `#taylor`。

## AI 与数学核验

网站初版由 ChatGPT 辅助编写。项目组应自行核验公式、测试真实浏览器与公网部署、记录真实错误与修正、准备答辩。不要将内置自检结果当成完整数学证明，也不要虚构 AI 纠错记录。公开仓库中不应包含学号、联系方式、签字等个人信息。
