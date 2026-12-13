<div align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/robotics-motion-still.svg">
    <img src="./assets/robotics-motion.svg" width="100%" alt="Zhihao Chen · Robotics / Embodied AI，深色背景上的动态机械臂">
  </picture>
</div>

**陈志浩 · 机器人、具身智能与多模态感知**

关注机器人操作、数据回放与模型评测。这里放能看、能跑、能核对的工作。

[技术博客](https://czh17-gif.github.io/) · [公开仓库](https://github.com/CZH17-gif?tab=repositories)

## 01 / 代表项目

### BRIGHT · 双臂机器人操作
**团队作品 · 具亮计划全球具身智能黑客松深圳场三等奖**

团队使用 WALL-X 做双臂方巾折叠入框、积木按颜色分拣；仿真代码包含 Isaac Sim 中的双臂任务。两个仓库均保留原始来源和提交记录。

[实机演示](https://github.com/Doribelove/Bright-xr#实机演示) · [实机源码](https://github.com/CZH17-gif/Bright-xr) · [仿真源码](https://github.com/CZH17-gif/wall-x/tree/main/examples/isaac_sim) · [赛事结果](https://robot.gkzhan.com/news/197998.html)

### Genie Sim → LeRobot · 视频错帧复现
**交互工具 · 合成测试数据**

让同一段 300 帧输入跑两版转换器。拖动同一个滑块，能看到旧版最后一行对到第 289 帧，修复版对到第 299 帧。画面来自实际解码，不是真机录像。

[打开交互对照](https://czh17-gif.github.io/genie-sim-frame-audit/) · [复现脚本与逐行证据](https://github.com/CZH17-gif/genie-sim-frame-audit)

### 多功能水下捕捞检测机器人
**大连海事大学团队作品 · 2023 全国大学生数字媒体科技作品及创意竞赛国赛一等奖**

用于水下观察、检测与捕捞。组委会页面可核查作品、团队名单及奖项。

[组委会记录](https://www.cmit.cn/html/zhinengyingjian/show-231-3254-1.html)

## 02 / 上游开源贡献

- [AgiBot Genie Sim #213](https://github.com/AgibotTech/genie_sim/pull/213)：修复视频编码帧率与数据表时间轴不一致，补了 15、30、29.97 fps 回归测试。**待评审**。
- [LeRobot Dataset Visualizer #229](https://github.com/huggingface/lerobot-dataset-visualizer/pull/229)：为已知关节单位的 SO-100 / SO-101 录制增加显式选项，保留 Auto 默认与夹爪映射。**待评审**。

## 03 / 技术笔记

[RTX 3060 6 GB 本地 RAG 部署](https://czh17-gif.github.io/2026/01/20/%E6%9C%AC%E5%9C%B0%E9%83%A8%E7%BD%B21/) · [依赖环境隔离和排错](https://czh17-gif.github.io/2026/01/28/%E6%9C%AC%E5%9C%B0%E9%83%A8%E7%BD%B22/)
