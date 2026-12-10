# Zhihao Chen · CZH17-gif

I work on embodied AI, multimodal perception, and reproducible model evaluation. I'm interested in the gap between a result that looks good in a demo and one that someone else can reproduce.

## Research interests

- **Embodied AI:** robot data collection and replay, simulation, and policy evaluation.
- **Large and multimodal models:** reproducible inference and evaluation, especially for video and sensor inputs.
- **Autonomous driving:** perception and algorithm evaluation.

## Selected work

- **LeRobot SO-101 3D replay:** In a synthetic browser check, trimming a recording made the viewer pass 286.48° instead of 5° to the 3D model for the same frame. An explicit unit setting restored 5° in both clips while preserving Auto as the default and leaving the gripper unchanged. [Upstream PR #229](https://github.com/huggingface/lerobot-dataset-visualizer/pull/229) · [Regression tests](https://github.com/CZH17-gif/lerobot-dataset-visualizer/blob/fab4dde351701f157feb00b004235be2aa6d8f7a/src/lib/__tests__/replay-angle-unit.test.ts). AI-assisted; no physical robot test.

- **Local RAG on Windows (Jan 2026):** Deployment notes for Xinference and LangChain-Chatchat on an RTX 3060 with 6 GB of VRAM, covering dependency isolation, model storage, and port conflicts. [Deployment notes (中文)](https://czh17-gif.github.io/2026/01/20/%E6%9C%AC%E5%9C%B0%E9%83%A8%E7%BD%B21/) · [Environment isolation (中文)](https://czh17-gif.github.io/2026/01/28/%E6%9C%AC%E5%9C%B0%E9%83%A8%E7%BD%B22/)

## Links

- [Personal site](https://czh17-gif.github.io/)
- [Public repositories](https://github.com/CZH17-gif?tab=repositories)

---

目前关注具身智能、多模态感知和自动驾驶算法。希望把项目的运行方法、评测边界和可公开复现的结果讲清楚。
