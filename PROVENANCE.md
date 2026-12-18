# 来源与使用说明

## 12 月研究材料

- [Wuji2 六种侧握](projects/wuji-starts.md)与 [Sharpa 换指](projects/sharpa-rotation.md) 采用研究过程中生成的仿真录像。仅保留视频流，去除原始容器元数据。相同工况的慢放和原速对比不计为额外实验。预览截取时刻、尺寸变换和 SHA-256 见[媒体清单](catalog/december_assets.json)。
- [Wuji2 单条示范](projects/wuji-one-demo.md) 的图按每个方向的 144 个配对场景计算。差值用未舍入的计数计算。区间和校正检验来自原统计报告。实验在开发阶段比较了模型生成与数值生成的候选动作，未发布候选程序、权重或逐场景轨迹。
- [NERO 响应辨识](projects/nero-response.md) 只使用同日遥操回合的汇总误差。没有公开腕部画面、逐回合预测或示范数据。
- [分拣流程动画](demos/december/sorting-flow.html) 为可离线打开的脚本演示，内嵌 Three.js 并保留其 MIT 许可声明。复扫动图另取自 MuJoCo 工位相机的六张仿真图，转换为每秒一帧的循环 GIF，播放间隔不代表实际抓取耗时。
- 分拣仿真的机器人参考 [Leju Kuavo 5W](https://github.com/LejuRobotics/kuavo-ros-opensource/tree/db6b33ee00ca3d717997292d8a21fcf2d50a6609/src/kuavo_assets/models/biped_s200062)，夹爪参考 [Toyota YUBI](https://github.com/Toyota/yubi-hw/tree/dd8bd13d2fd8e5003057243576f88be333d95fc5)。夹爪装配和接触参数为仿真假设。未分发 CAD、网格、实景扫描和制造文件。

机器人名称用于标识实验平台。各项结果均取自既有研究记录。文档整理使用了 AI 辅助，图表可对照对应 JSON 核查。没有对第三方资产重新授权。

## 11 月研究材料

本仓库重新撰写项目总结，并提取有限的历史评测字段，不整体复制第三方源码、实验照片、权重或 SDK。

- B2 视频来源：B2_sim2real 的 reproduced_results/policy-smoke-20260812-141818；为本机实验渲染录像。机器人外观模型与策略来源属于原项目及上游，不据此声明模型、机器人或方法原创。每段发布文件的 SHA-256 见 catalog/published_demos.json。
- B2 sim2sim 上游：https://github.com/StevenLiudw/B2_sim2real
- ATEC 本机工作副本上游：https://github.com/StevenLiudw/Clear_ATEC2026_Simulation_Challenge
- PiPER 抓取本机工作副本上游：https://github.com/JizhuoChen/real_piper
- GraspGenX 上游：https://github.com/NVlabs/GraspGenX
- VGGT/BEV 本机工作副本上游：https://github.com/cicaburnwood-crypto/VggtBev
- 账号已有公开作品链接见 README。UMI 筛选数字只引用已公开的聚合值，不发布受限 AIRoA 数据、逐 episode 资料、模型或样本选择清单。

工作副本所在机器与 Git remote 并不能证明个人独立贡献；各项目贡献归属应以原始提交历史及合作方说明为准。本仓库没有替上游代码、资产、模型或数据重新授予许可。使用其依赖时遵循各自许可和获取条件。

公开集合排除：密钥、访问令牌、SSH 配置、设备序列号、服务器地址、GPS 轨迹、私有网络/机器人配置、聊天记录、受限数据、原始实验图像、未经审核的屏幕/实机录像、全部 checkpoint 和大型交付归档。
