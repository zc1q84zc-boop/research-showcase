# 机器人研究与演示

灵巧手操作、遥操作数据、移动分拣和四足控制。这里收录 **20 个项目**，包含方法说明、实验边界、可下载演示和汇总数据。最近更新于 2026 年 12 月 18 日。

[项目目录](catalog/projects.json) · [9 段仿真视频](catalog/published_demos.json) · [本期媒体与校验值](catalog/december_assets.json) · [证据范围](SCOPE.md) · [来源与使用说明](PROVENANCE.md)

## 12 月演示精选

| [Sharpa · 中指如何把力交给无名指？](projects/sharpa-rotation.md) | [Wuji2 · 侧握高度差 8 mm 会怎样？](projects/wuji-starts.md) |
| --- | --- |
| [![Sharpa 软瓶转动仿真，绿色力矩条显示无名指开始接力](demos/december/sharpa-handoff.gif)](demos/december/sharpa-handoff.mp4) | [![Wuji2 从六种侧握起点出发，同步比较转角与倾角](demos/december/wuji-starts.jpg)](demos/december/wuji-starts.mp4) |
| [0.25 倍速慢放](demos/december/sharpa-handoff.mp4) · [原速策略对比](demos/december/sharpa-compare.mp4) | [六路同步回放 · 4 倍速](demos/december/wuji-starts.mp4) |
| 换指时看右侧力矩条，再看瓶身能否保持在手中。两分钟仿真的 18 组留出工况中，两版都只有 1 组持续转动且保持居中。 | 六条仿真轨迹中，五条转够两圈。加入全程倾角和接触条件后，只有两条通过。每种起点只运行一次。 |

### [Kuavo 5W × YUBI 双臂搬箱与 RGB-D 复扫](projects/kuavo-rgbd.md)

<img align="right" width="215" alt="固定工位的六次仿真扫描，橙色十字标记下一抓，最终确认空箱" src="demos/december/bin-rescan.gif">

双臂把箱子从 A 台搬到 B 台。左臂每取走一件物料，就收回并重新扫描，直到相机确认空箱。右图展示同一次仿真的六张扫描帧。

连续运行与独立重置两组各完成 **10 箱**，共分拣 **102 件**。测试采用固定工位和理想深度。搬运路线预先设定，视觉负责 B 台的箱内定位。

[下载离线流程演示](https://github.com/zc1q84zc-boop/research-showcase/raw/refs/heads/main/demos/december/sorting-flow.html) · [查看流程文件](demos/december/sorting-flow.html) · [仿真指标](evidence/kuavo-rgbd.json)

将 HTML 保存后用浏览器打开，可切换视角、观察空抓重试。它是独立的脚本动画，计分来自另行记录的 MuJoCo 测试。

<br clear="right">

## 一条示范能帮到哪些动作？

[![在 576 个配对仿真场景中，一条示范平均提高 10.07 个百分点，正向斜移下降 4.86 个百分点](demos/december/wuji-directions.png)](projects/wuji-one-demo.md)

| 研究问题 | 结果 | 证据 |
| --- | --- | --- |
| [Wuji2 接触控制如何利用一条示范？](projects/wuji-one-demo.md) | 固定腕双轴夹具仿真中，允许一条标称示范后，成功数从 256/576 变为 314/576。对新增动作程序的独立收益尚无充分证据。 | [配对计数与区间](evidence/wuji-one-demo.json) |
| [NERO 指令与实际运动相差多少？](projects/nero-response.md) | 70 条遥操记录中，用一条支持轨迹拟合延迟和一阶响应，留出轨迹的指尖平均距离误差从 5.16 mm 降至 2.06 mm。只衡量离线重建精度。 | [五种支持集大小](evidence/nero-response.json) |

两项研究使用不同平台和数据。Wuji2 的示范来自仿真，NERO 的误差来自已记录的遥操反馈。页面中的手部视频均为仿真回放，实机观察单列在 [Sharpa 项目页](projects/sharpa-rotation.md#实机观察)。

## 既有项目索引

| 项目 | 方向 | 现有证据 |
| --- | --- | --- |
| [OdinEye P1A：几何条件 BEV 感知](projects/odineye-p1a.md) | 视觉与空间感知 | 源码与技术说明已存档；本次未复跑训练 |
| [OdinEye P2B：双专家与尺度 Token](projects/odineye-p2b.md) | 视觉与空间感知 | 实验实现已存档；效果待核验 |
| [VGGT Method II：观测区域 BEV 与模拟器对照](projects/vggt-method2.md) | 视觉与空间感知 | 训练与推理框架已存档；本机权重未核实 |
| [B2 MuJoCo 策略验证与地形 Demo](projects/b2-sim2sim.md) | 四足运动控制 | 已有录像与六场景仿真结果 |
| [B2 Control Center：统一控制与诊断台](projects/b2-control-center.md) | 四足运动控制 | 仿真录像与硬件诊断日志已存档 |
| [B2 + PiPER 运动策略训练与可迁移交付包](projects/b2-piper-training.md) | 强化学习与移动操作 | 已形成训练交付；楼梯增强目标未验收 |
| [ATEC Task D：B2PiPER 推箱与越障提交](projects/atec-task-d.md) | 竞赛仿真 | 多个提交方案已存档；成绩未独立核实 |
| [ATEC Task E：PiPER 桌面操作流水线](projects/atec-task-e.md) | 竞赛仿真 | 多种 baseline 与在线提交接口已存档 |
| [四类垃圾实例分割与部署导出](projects/garbage-segmentation.md) | 视觉感知 | v4 有正式训练报告与独立测试集指标 |
| [PiPER + D405 ChArUco 手眼标定](projects/d405-hand-eye.md) | 机器人标定 | 已有数学质量报告；物理工作区尚待验证 |
| [PiPER RGB-D 抓取与 Pink 规划流水线](projects/piper-grasp.md) | 机器人操作 | 已有抓取计划与多次 episode 输出；成功率未汇总 |
| [PiPER Desk 与 VLA Rollout 采集控制台](projects/piper-desk.md) | 科研工程与数据采集 | 本机源码与可迁移打包材料已存档 |
| [B2 / GNSS 与标点导航网页工具](projects/b2-gnss-console.md) | 移动机器人与导航 | 控制台交付与离线回归记录已存档 |
| [UMI Arena 杯子任务数据筛选与模型实验](projects/umi-cup-screening.md) | 具身学习与数据质量 | 已有公开方法仓库与聚合结果 |
| [双 Franka + YUBI Isaac Sim 环境](projects/dual-franka-yubi.md) | 双臂操作与仿真 | 已有公开环境与策略/录像接口 |

## B2 六场景仿真录像

下列均为 2026-08-12 的 B2 MuJoCo 仿真录像；每个场景仅一个 center replicate。已检查录像可解码与预览帧，未重新运行策略评测。视频已去除音轨和原容器元数据。

| 场景 | 预览 / 视频 | 评测摘要 |
| --- | --- | --- |
| 平地保持 | [预览](demos/flat_hold.png) · [MP4](demos/flat_hold.mp4) | [结果](evidence/flat_hold.json) |
| 平地前进 0.5 m/s | [预览](demos/flat_forward_050.png) · [MP4](demos/flat_forward_050.mp4) | [结果](evidence/flat_forward_050.json) |
| 左转 90° | [预览](demos/flat_turn_left_90.png) · [MP4](demos/flat_turn_left_90.mp4) | [结果](evidence/flat_turn_left_90.json) |
| 10° 上坡 | [预览](demos/slope_up_10.png) · [MP4](demos/slope_up_10.mp4) | [结果](evidence/slope_up_10.json) |
| 12 cm 楼梯 | [预览](demos/stairs_up_12.png) · [MP4](demos/stairs_up_12.mp4) | [结果](evidence/stairs_up_12.json) |
| 中等粗糙地形 | [预览](demos/rough_medium.png) · [MP4](demos/rough_medium.mp4) | [结果](evidence/rough_medium.json) |

![B2 楼梯仿真预览](demos/stairs_up_12.png)

六场景初测记录为 **6/6 暂定通过、0 跌倒**。通过条件允许部分场景未越过终点，实机表现仍需单独验证。平地 0.5 m/s 试验在 8 s 计分窗口前进约 3.35 m，速度 RMSE 约 0.081 m/s。

## 早期项目的量化结果

| 产物 | 记录值 | 解释边界 |
| --- | --- | --- |
| 四类分割 v4，215 张独立测试图 | mask mAP50 0.914；mAP50–95 0.792 | session 隔离内部测试；不套用其他模型版本 |
| D405 ChArUco 手眼标定 | 平移 RMS 6.5509 mm；旋转 RMS 1.2771° | 数学残差；工作区物理验证未完成 |
| UMI 杯子任务筛选 | 3975 → 3423 保留 / 552 隔离 | 来自已有公开聚合结果；不是机器人可行性认证 |

## 已有公开代码入口

- [B2 Control Center](https://github.com/zc1q84zc-boop/b2-control-center)
- [双 Franka + YUBI Isaac Sim](https://github.com/zc1q84zc-boop/dual-franka-yubi-isaac-sim)
- [UMI Arena 筛选与实验方法](https://github.com/zc1q84zc-boop/umi-arena-cup-screening-methods)

## 阅读与复现

本仓库是成果汇总和精选媒体集。各项目的完整代码、运行依赖、模型与数据按项目页指引获取；未重新分发原始数据、权重、私有骨干、第三方 SDK/资产或本机控制配置。原项目链接表示来源，不构成独立作者身份或全部原创的声明。

[历史量化数据](evidence/reported_metrics.json) · [2026 年 11 月媒体索引](catalog/local_media_index.json)
