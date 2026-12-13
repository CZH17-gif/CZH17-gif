<p align="center">
  <picture><img src="./assets/alpine.svg" width="100%" alt="Zhihao Chen · 陈志浩，机器人操作与感知"></picture>
</p>

<p align="center">
  <strong>陈志浩</strong> · 机器人操作、多模态感知与模型评测
</p>

<p align="center">
  <a href="https://czh17-gif.github.io/">技术博客</a> &nbsp; / &nbsp;
  <a href="https://github.com/CZH17-gif?tab=repositories">公开仓库</a> &nbsp; / &nbsp;
  <a href="https://github.com/search?q=is%3Apr+is%3Apublic+author%3ACZH17-gif+-user%3ACZH17-gif&amp;type=pullrequests">上游 PR</a>
</p>

## 代表项目<picture><img align="right" src="./assets/ridge-projects.svg" width="50%" height="28" alt=""></picture>

<picture><img align="left" src="./assets/frames.svg" alt=""></picture> **Genie Sim · 视频错帧复现** <picture><img src="./assets/replay.svg" align="absmiddle" alt="合成数据"></picture>　[逐帧对照](https://czh17-gif.github.io/genie-sim-frame-audit/) · [复现脚本](https://github.com/CZH17-gif/genie-sim-frame-audit)<br>用同一段 300 帧视频测试 LeRobot 转换器，修复前有 **284 行** 数据与画面错位，修复后为 **0 行**。

<picture><img align="left" src="./assets/bright.svg" alt=""></picture> **BRIGHT · 双臂机器人** [<picture><img src="./assets/hackathon.svg" align="absmiddle" alt="具亮计划全球具身智能黑客松深圳场三等奖"></picture>](https://robot.gkzhan.com/news/197998.html "具亮计划全球具身智能黑客松 · 深圳场三等奖")　[实机演示](https://github.com/Doribelove/Bright-xr#实机演示) · [实机源码](https://github.com/CZH17-gif/Bright-xr) · [仿真源码](https://github.com/CZH17-gif/wall-x/tree/main/examples/isaac_sim)<br>在具亮计划黑客松上，团队用 WALL-X 驱动双臂折叠方巾、按颜色分拣积木。

<picture><img align="left" src="./assets/subsea.svg" alt=""></picture> **水下捕捞与检测机器人** <picture><img src="./assets/national.svg" align="absmiddle" alt="国赛一等奖"></picture>　[组委会记录](https://www.cmit.cn/html/zhinengyingjian/show-231-3254-1.html "多功能水下捕捞检测机器人 · 组委会获奖记录")<br>大连海事大学团队作品，获 2023 全国大学生数字媒体科技作品及创意竞赛一等奖。

## 开源贡献<picture><img align="right" src="./assets/ridge-code.svg" width="50%" height="28" alt=""></picture>

**AgiBot · Genie Sim**　[PR #213](https://github.com/AgibotTech/genie_sim/pull/213)<br>修正视频帧率与数据表时间轴不一致的问题，补充 15、30 和 29.97 fps 的回归测试。

**LeRobot Dataset Visualizer**　[PR #229](https://github.com/huggingface/lerobot-dataset-visualizer/pull/229)<br>为 SO-100 / SO-101 增加关节单位选项，避免回放时把 5° 误读成 5 弧度。默认仍为自动判断。

## 技术笔记<picture><img align="right" src="./assets/ridge-notes.svg" width="50%" height="28" alt=""></picture>

`部署` [RTX 3060 6 GB 本地 RAG 部署](https://czh17-gif.github.io/2026/01/20/%E6%9C%AC%E5%9C%B0%E9%83%A8%E7%BD%B21/)<br>`排错` [依赖环境隔离和排错](https://czh17-gif.github.io/2026/01/28/%E6%9C%AC%E5%9C%B0%E9%83%A8%E7%BD%B22/)
