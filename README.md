[![EX001 双臂折巾仿真，四个时刻的布面网格与角点。点击查看回放。](./assets/fold.svg)](https://czh17-gif.github.io/portfolio/#d4-replay)

**[双臂折巾，误差在哪一步放大？](https://czh17-gif.github.io/portfolio/#d4-replay)**

我在 Isaac Sim 里记录了方巾上 225 个节点的位置。第二次对折后，四角的最大间距只有 4.14 mm。试提时，间距在 0.12 秒内从 14.07 mm 增至 27.75 mm。[逐帧查看这 0.12 秒 →](https://czh17-gif.github.io/portfolio/#d4-replay/26.24)

[技术博客](https://czh17-gif.github.io/)　·　[五项仿真回放](https://czh17-gif.github.io/portfolio/)　·　[公开仓库](https://github.com/CZH17-gif?tab=repositories)　·　[上游贡献](https://github.com/search?q=is%3Apr+is%3Apublic+author%3ACZH17-gif+-user%3ACZH17-gif&type=pullrequests)

## 机器人与数据

**[Genie Sim · 视频与动作对齐](https://czh17-gif.github.io/genie-sim-frame-audit/)**　[复现脚本](https://github.com/CZH17-gif/genie-sim-frame-audit) · [修复 PR #213](https://github.com/AgibotTech/genie_sim/pull/213)<br>
同一段 300 帧合成视频，原转换器从第 16 行开始错帧。逐帧解码核对后，修复版的错帧记录从 284 行降至 0 行。

**[BRIGHT · 双臂操作](https://github.com/CZH17-gif/Bright-xr)**　[仿真演示](https://czh17-gif.github.io/portfolio/#d1) · [实机观察器](https://github.com/CZH17-gif/Bright-xr/tree/main/d4_harness) · [控制与轨迹](https://github.com/CZH17-gif/wall-x/tree/main/examples/isaac_sim)<br>
团队用 WALL-X 驱动双臂分拣积木、折叠方巾，获具亮计划黑客松[深圳场三等奖](https://robot.gkzhan.com/news/197998.html)。我在 RTX 5090 上跑了五项 EX001 辅助控制仿真，保留了 3,832 步动作记录。

**[LeRobot · 关节回放](https://github.com/huggingface/lerobot-dataset-visualizer/pull/229)**<br>
为 SO-100 和 SO-101 增加关节单位选项，避免把 5° 的转动渲染成 5 弧度。

**[水下捕捞与检测机器人](https://www.cmit.cn/html/zhinengyingjian/show-231-3254-1.html)**<br>
大连海事大学团队作品，获 2023 全国大学生数字媒体科技作品及创意竞赛国赛一等奖。

## 技术笔记

[在 6 GB 显存上部署本地知识库](https://czh17-gif.github.io/2026/01/20/%E6%9C%AC%E5%9C%B0%E9%83%A8%E7%BD%B21/)　·　[用两个 Conda 环境隔离推理与应用依赖](https://czh17-gif.github.io/2026/01/28/%E6%9C%AC%E5%9C%B0%E9%83%A8%E7%BD%B22/)
