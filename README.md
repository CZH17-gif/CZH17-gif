<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/data-trace-still.svg">
  <img src="./assets/data-trace.svg" width="100%" alt="Zhihao Chen · 陈志浩">
</picture>

**陈志浩** · 机器人操作、多模态感知与模型评测  
[技术博客](https://czh17-gif.github.io/) · [公开仓库](https://github.com/CZH17-gif?tab=repositories)

## 01 / 代表项目

**Genie Sim → LeRobot · 视频错帧复现**　[打开交互对照](https://czh17-gif.github.io/genie-sim-frame-audit/)  
<img src="./assets/tag-synthetic.svg" alt="合成数据" align="absmiddle"> 同一段 300 帧输入，旧版末行对应第 289 帧，修复版对应第 299 帧。拖动滑块可逐帧核对解码画面。[复现脚本与逐行证据](https://github.com/CZH17-gif/genie-sim-frame-audit)

**BRIGHT · 双臂机器人操作**　[实机演示](https://github.com/Doribelove/Bright-xr#实机演示)  
<img src="./assets/tag-team.svg" alt="团队作品" align="absmiddle"> 具亮计划全球具身智能黑客松深圳场三等奖。团队用 WALL-X 完成方巾折叠入框和积木按色分拣。[实机源码](https://github.com/CZH17-gif/Bright-xr) · [仿真源码](https://github.com/CZH17-gif/wall-x/tree/main/examples/isaac_sim)（Isaac Sim） · [赛事结果](https://robot.gkzhan.com/news/197998.html)

**多功能水下捕捞检测机器人**　[组委会记录](https://www.cmit.cn/html/zhinengyingjian/show-231-3254-1.html)  
<img src="./assets/tag-team.svg" alt="团队作品" align="absmiddle"> 大连海事大学团队研制，用于水下观察、检测与捕捞，获 2023 全国大学生数字媒体科技作品及创意竞赛国赛一等奖。

## 02 / 上游开源贡献

[AgiBot Genie Sim #213](https://github.com/AgibotTech/genie_sim/pull/213)　<img src="./assets/tag-review.svg" alt="待评审" align="absmiddle">  
修正视频编码帧率与数据表时间轴不一致的问题，补充 15、30 和 29.97 fps 回归测试。

[LeRobot Dataset Visualizer #229](https://github.com/huggingface/lerobot-dataset-visualizer/pull/229)　<img src="./assets/tag-review.svg" alt="待评审" align="absmiddle">  
为已知关节单位的 SO-100 / SO-101 录制增加显式选项，保留 Auto 默认行为和夹爪映射。

## 03 / 技术笔记

`部署` [RTX 3060 6 GB 本地 RAG 部署](https://czh17-gif.github.io/2026/01/20/%E6%9C%AC%E5%9C%B0%E9%83%A8%E7%BD%B21/)  
`排错` [依赖环境隔离和排错](https://czh17-gif.github.io/2026/01/28/%E6%9C%AC%E5%9C%B0%E9%83%A8%E7%BD%B22/)
