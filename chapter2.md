# 第2章：数据采集与治理：从 Recipe 到可信赖的训练集

## 开篇段落

如果说算法是引擎，那么数据就是驱动现代导航系统飞驰的燃料。数据的质量、多样性和规模，共同构筑了模型性能的无形天花板。本章我们将彻底告别“有什么用什么”的被动数据收集模式，转向一种**“配方驱动（Recipe-Driven）”**的主动式、系统化的数据工程哲学。这是一种将最终场景需求逆向分解为精确、可量化、可执行的数据采集指令的方法论。学完本章，您将掌握设计一套工业级数据采集、处理、清洗、增强与版本管理的全链路管线。我们将深入探讨自采硬件的毫秒级同步案、开源与网络数据的自动化清洗策略，以及如何利用合成数据填补真实世界的“长尾”空白，为构建百亿参数级别的导航模型奠定坚不可摧的数据基石。

## 2.1 数据需求矩阵：导航任务 vs 数据模态映射表

在投入任何工程资源之前，一份清晰的数据需求矩阵是战略的起点。它不仅是技术文档，更是算法、数据和产品团队之间的“契约”。该矩阵将复杂的导航能力解构为子任务，并为其匹配必要和可选的数据模态，明确优先级。

| **导航子任务 (Navigation Sub-task)** | **RGB(多摄)** | **Depth** | **IMU** | **LiDAR** | **Audio** | **文本指令** | **备注/核心挑战** |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---|
| **自定位 (Localization)** | **P0** | P1 | **P0** | P1 | P2 | - | **视觉-惯性里程计(VIO)是基础**。IMU提供高频运动估计，解决视觉退化（纯白墙、运动模糊）问题。 |
| **静态避障 (Static Obstacle)** | **P0** | **P0** | - | **P0** | - | - | 依赖几何信息的精确重建。多摄像头Stereo或ToF/结构光Depth是关键，LiDAR提供稀疏但精确的几何约束。 |
| **动态避障 (Dynamic Obstacle)** | **P0** | P1 | P1 | P1 | - | - | 核心是**时序建模与运动预测**。高帧率视频流和精确的自身运动(Ego-motion)估计是前提。 |
| **人形跟踪 (Human Following)** | **P0** | P1 | - | P2 | - | P1 | 需要鲁棒的**行人重识别(Re-ID)**能力和轨迹预测。指令（如"跟着那个穿蓝衣服的人"）引入了视觉接地的挑战。 |
| **人脸注册与导航 (Face Recognition)** | **P0** | P2 | - | - | P1 | **P0** | 挑战在于**远距离、多角度**的人脸识别。音频可用于语音唤醒和身份确认，指令（"带我去找张三"）是任务入口。 |
| **语义导航 (Semantic Navigation)** | **P0** | P2 | - | P2 | P1 | **P0** | **视觉-语言模型(VLM)的核心应用场景**。需要大量带有物体、房间标签的图像和自然语言指令的对数据。 |
| **社交合规性 (Social Compliance)** | **P0** | P1 | - | P1 | - | - | 极具挑战性。需要理解**个人空间、群体交互意图**，这要求对多人的骨骼姿态、朝向和速度进行联合建模。 |

**优先级定义**:
*   **P0 (Must-Have)**: 系统的核心功能依赖，没有该数据模态，任务无法完成。
*   **P1 (High-Impact)**: 显著提升任务的鲁棒性、精度或泛化能力。
*   **P2 (Nice-to-Have)**: 用于支持更高级、更细致的功能或在特定场景下提供冗余。

> **Rule-of-Thumb**: 启动新项目时，**多摄像头阵列 + 高精度IMU** 是黄金组合。务必将 **90% 的初始硬件预算和调试精力**投入到确保这对数据的**亚毫秒级时间同步**和**亚毫米级空间标定**上。这是所有上层算法能够正常工作的基础。

## 2.2 Recipe 设计方法论：从场景空间到数据采集卡片

“数据配方”是将抽象需求转化为具体工程实践的桥梁。它强迫我们思考数据的“质”而非仅仅是“量”。一个好的 Recipe 集合应该像一个均衡的投资组合，覆盖高频核心场景、中频挑战场景和低频但至关重要的长尾场景。

一张详尽的数据采集卡片 (Data Collection Card) 模板如下：

```yaml
# Data Collection Card: RECIPE-OFFICE-032
---
meta:
  id: "RECIPE-OFFICE-032"
  author: "Data Engineering Team"
  version: 1.1
  creation_date: "2023-10-26"

scene:
  type: "Indoor Office"
  subtype: "Open-plan Workspace"
  description: "一个包含30个工位的开放式办公区，有玻璃会议室和茶水间。"

task:
  primary: "Human Following"
  secondary: ["Dynamic Obstacle Avoidance", "Social Compliance"]
  description: "跟随指定目标员工从其工位到茶水间取咖啡，途中需避开走动的同事和被移动的办公椅。"

environment:
  lighting: "Mixed (Overhead fluorescent + side window natural light)"
  time_of_day: "15:00-17:00" # 光线角度变化
  clutter_level: "Medium (desks have monitors, keyboards, personal items)"

dynamics:
  - type: "Human"
    count: 5-8
    behavior: "Walking randomly, some stopping to chat, one person pulling a chair."
  - type: "Object"
    count: 1-2
    behavior: "Office chair being rolled, a cart being pushed."

robot_motion:
  path_shape: "S-curve followed by a narrow corridor passage"
  speed_profile: "0.3 m/s average, with acceleration/deceleration phases"
  ego_motion_noise: "Simulate humanoid gait sway (-5 to +5 deg pitch/roll)"

data_requirements:
  sensors: ["fisheye_cam_x4", "depth_cam_x1", "imu_x1"]
  duration_seconds: 120
  frequency_hz: { "fisheye_cam": 30, "depth_cam": 15, "imu": 200 }

labeling_instructions:
  - type: "6D_Pose_Trajectory"
    source: "SLAM_Optimized + Manual_Correction"
    precision: "ATE < 3cm"
  - type: "BoundingBox_3D"
    class: "Human"
    attributes: ["target", "bystander"]
  - type: "Semantic_Segmentation"
    classes: ["floor", "wall", "desk", "chair", "human"]

acceptance_criteria:
  - "IMU packet loss < 0.05%"
  - "Inter-camera frame drop sync < 1 frame over duration"
  - "Manual review pass rate > 98%"
```

> **Rule-of-Thumb**: 维护一个 Recipe 的“看板”（如 Trello 或 Jira），跟踪每个 Recipe 的采集状态（待采集、采集中、待标注、已完成）。定期评审看板，确保数据采集的多样性，避免无意识地偏向于某些易于采集的场景。

## 2.3 自采硬件方案：多摄同步时序对齐

自采数据的上限由硬件决定。一套专业的数据采集装置（Data Rig）是必不可少的投资。

```ascii
              +----------------------------+
              |   Industrial PC / Jetson   |
              |   (PTP Grandmaster Clock)  |
              +-------------+--------------+
                            |
           +----------------+----------------+
           |     PTP-Enabled PoE Switch     |
           +--+----------+----------+-----+-+
              |          |          |     |
      +-------+--+ +-----+----+ +---+---+-+ +-------+--+
      | Camera 1 | | Camera 2 | | Camera N| | IMU/LiDAR|
      |(PoE, PTP)| |(PoE, PTP)| |(PoE, PTP)| | (PPS Sync)|
      +----------+ +----------+ +---------+ +----------+
```

*   **时间同步 (Temporal Sync)**: 我们的目标是**所有传感器的时间戳在同一时间基准下，误差 < 1ms**。
    *   **硬件同步 (黄金标准)**:
        *   **PTP (Precision Time Protocol)**: 选择支持 IEEE 1588 PTP 协议的工业相机和网络交换机。由主机作为 Grandmaster Clock，所有设备通过网络同步到纳秒级精度。
        *   **硬件触发**: 更极致的方案是使用一个外部触发盒（通常基于FPGA），通过物理线缆向所有相机的触发引脚（Trigger Pin）发送同步的脉冲信号（如方波），同时将该信号的时间戳与IMU的PPS（Pulse Per Second）信号对齐。这是保证曝光时刻完全一致的终极手段。
    *   **软件后对齐 (备用方案)**:
        *   **原理**: 在采集开始时，通过一个受控的、所有相机都能看到的瞬时事件（如高亮度LED闪光）和一个所有麦克风都能听到的宽频声音（如`chirp`信号），来建立一个共同的时间锚点。
        *   **实现**: 对每个视频流，找到闪光帧的精确索引；对每个音频流，通过与`chirp`模板进行互相关（cross-correlation）计算，找到信号峰值的样本索引。通过这些锚点可以计算出各流之间的时间偏移并进行校正。
        *   **缺点**: 精度有限（通常在10-30ms），且受相机卷帘快门效应影响，流程复杂，不适用于大规模生产。

*   **空间标定 (Spatial Calibration)**:
    *   **联合标定**: 使用 `Kalibr` 等开源工具箱，打印一张高精度的 AprilTag 标定板。在光照良好的环境下，手持标定板在所有相机的视野内做缓慢、平滑、覆盖各角度和距离的“8”字形运动。Kalibr 能够联合优化：
        1.  所有相机的内参（焦距、畸变模型等）。
        2.  相机之间的外参（相对位姿 `T_cam1_cam2`）。
        3.  相机与IMU之间的时空变换（`T_cam_imu` 和时间偏移）。
    *   **陷阱**: IMU的内参（噪声密度、随机游走）对VIO性能至关重要，但其标定过程（静置数小时）常被忽略。Kalibr 可以进行标定，但更精确的方法需要使用专业的温控设备。热胀冷缩会导致标定板和相机支架发生微小形变，对于高精度要求，需在采集环境的温度下进行或进行温度补偿。

## 2.4 开源数据集整合策略

整合开源数据是快速扩充数据多样性的捷径，但前提是建立一套严格的“归化”流程。

1.  **定义统一数据模式 (Unified Data Schema)**:
    设计一套标准的数据存储格式，例如使用 `Apache Parquet` 或 `HDF5` 文件。所有导入的数据，无论来源，都必须被转换成这个统一模式。
    ```python
    # Pseudo-code for a unified schema object
    class NaviDataSample:
        timestamp_ns: int
        sequence_id: str
        rgb_front: Image.Image
        rgb_fisheye_left: Image.Image
        depth_map: np.ndarray
        imu_data: pd.DataFrame # Contains accel_x/y/z, gyro_x/y/z
        ground_truth_pose: SE3Transform # 6D Pose
        annotations: Dict[str, Any] # BBoxes, segmentations, etc.
    ```
2.  **自动化清洗与验证脚本**:
    *   **几何清洗 (for ScanNet/HM3D)**: 使用 `trimesh` 库进行自动化处理。
        ```python
        import trimesh
        mesh = trimesh.load('scene.glb')
        if not mesh.is_watertight:
            mesh.fill_holes()
        mesh.remove_unreferenced_vertices()
        # 剔除过于破碎的小碎片
        components = mesh.split(only_watertight=False)
        if len(components) > 1:
            main_component = max(components, key=lambda x: x.area)
            mesh = main_component
        mesh.export('cleaned_scene.glb')
        ```
    *   **轨迹验证 (for ARKitScenes/Replica)**:
        将数据集提供的轨迹与自己运行的VIO（如`Droid-SLAM`）生成的轨迹进行对比。使用 `evo` 工具包计算绝对轨迹误差 (ATE) 和相对位姿误差 (RPE)。设定一个阈值（如 RPE > 5%），超过阈值的数据段需要被降权、标记或剔除。

## 2.5 YouTube/UGC 数据爬取管线

网络视频是长尾场景的宝库，但也是数据噪声的重灾区。一个健壮的、分阶段过滤的ETL管线是成功的关键。

```mermaid
graph TD
    A[1. Ingest: yt-dlp] --> B[2. Triage: Scene Classifier];
    B --> |Keep (Indoor)| C[3. Quality Filter];
    B --> |Discard| D[Trash];
    C --> |Pass| E[4. Privacy Filter];
    E --> F[5. Deduplication];
    F --> G((Cleaned Video Pool));
```
*   **Stage 1: Ingest (yt-dlp)**
    ```bash
    # 下载 1080p 以上，30fps 以上的视频，并抓取元数据和字幕
    yt-dlp --format "bestvideo[height>=1080][fps>=30]+bestaudio/best" \
           --write-metadata --write-auto-sub \
           --output "%(title)s.%(ext)s" <video_url>
    ```
*   **Stage 2: Triage (场景分类)**
    使用一个在 Places365 数据集上预训练的 `ResNet-50` 或 `MobileNetV3`，对视频每秒抽一帧进行分类。只有当室内场景（如 `office`, `living_room`, `corridor`）的帧数占比超过阈值（如 70%）时，该视频才进入下一阶段。
*   **Stage 3: Quality Filter (质量过滤)**
    *   **模糊检测**: 对每一帧计算拉普拉斯算子（Laplacian operator）的方差。方差低于阈值的帧被认为是模糊的。一个视频中模糊帧过多则被丢弃。
    *   **稳定性检测**: 计算连续帧之间的光流场。光流的全局幅度和方差过大，表明相机运动过于剧烈或不稳定，不适合作为导航数据。
    *   **曝光检测**: 检查帧的亮度直方图。直方图集中在两端表示过曝或欠曝。
*   **Stage 4: Privacy Filter (隐私过滤)**
    这是一个**强制步骤**。使用高性能的人脸检测模型（如 `YOLOv8-face`）和车牌检测模型，对检测到的区域应用高斯模糊或像素化处理。同时，利用语音识别模型检视频中的敏感词汇或姓名，对相应音频段进行静音处理。
*   **Stage 5: Deduplication (去重)**
    对视频每隔 N 帧提取特征向量（如 `CLIP` 图像特征），然后使用近似最近邻搜索库（如 `FAISS` 或 `ScaNN`）来查找和删除内容高度相似的视频，避免数据集中存在大量重复内容。

## 2.6 数据合成管线：Unreal Engine 5 + Houdini

合成数据是解决数据“不可能三角”（规模、质量、标注成本）的终极武器，尤其适用于那些危险或罕见的场景（如有人突然摔倒在你面前）。

*   **世界构建 (World Building)**:
    *   **程序化场景生成 (PCG)**: 使用 Houdini 或 Unreal Engine 5 的 PCG 框架，定义一系列生成规则，如“一个办公室由 1-3 个大房间和 2-5 个小会议室组成”，“办公桌沿窗户排列，椅子在桌子前”等，从而生成成千上万个程序化但结构合理的布局。
    *   **资产注入**: 从 Quixel Megascans 或 Sketchfab 导入海量高质量 3D 资产。关键是编写脚本来**自动化材质的随机化**，改变物体的颜色、纹理和粗糙度，这是域随机化（Domain Randomization）的核心。
*   **动态智能体 (Dynamic Agents)**:
    *   **轨迹**: 使用 Unreal Engine 的行为树（Behavior Trees）和环境查询系统（Environment Query System, EQS）来驱动 NPC（非玩家角色）执行有意义的行为，而不仅仅是随机游走。例如，“一个NPC从工位走到咖啡机，等待，然后返回”。
    *   **物理真实性**: 机器人自身的运动轨迹必须由**物理仿真**生成。首先用贝塞尔曲线规划一条理想路径，然后让机器人的URDF模型在物理引擎（如UE5的Chaos Physics）中尝试跟随这条路径。最终的相机轨迹是仿真后机器人头部实际的运动轨迹，它会包含因步态、惯性、碰撞而产生的真实抖动和偏移。
*   **“真值”数据渲染**:
    利用渲染引擎的G-Buffer，我们可以零成本地生成像素级精确的“真值”数据：
    *   深度图 (Depth)
    *   表面法线 (Surface Normals)
    *   语义分割/实例分割图 (Segmentation)
    *   光流图 (Optical Flow)
    *   无噪点的纯净RGB图像

## 2.7 视频→轨迹数据集：稠密 SLAM 重建 + 人工标注修正

这是将原始视频数据转化为监督学习样本的“最后一公里”，也是成本最高、最容易出错的环节。

1.  **自动化批量处理**:
    *   **SLAM 选型**: 对于多摄+IMU数据，`ORB-SLAM3` 是一个好的起点。对于高动态场景，考虑`VINS-Fusion`。对于需要极高稠密度的场景重建，`Droid-SLAM` 表现出色。
    *   **参数调优技巧**: 针对人形机器人的步态抖动，需要增加 SLAM 系统跟踪的特征点数量 (`ORBextractor.nFeatures`)，并适当放宽关键帧选择的共视（co-visibility）要求，允许在视角变化快时创建更多关键帧。
2.  **闭环检测与全局优化**:
    *   对于长序列数据，漂移是不可避免的。利用 `NetVLAD` 等全局场景描述子技术，在序列中检测“曾到过”的地点，添加闭环约束。然后使用因子图优化（Factor Graph Optimization）工具，如 `GTSAM` 或 `Ceres Solver`，对整个轨迹进行全局束调整（Bundle Adjustment, BA），将闭环处的误差分配到整个轨迹上，从而消除漂移。
3.  **人工修正平台**:
    一个高效的标注平台是必须的。该平台应具备：
    *   **多视图同步显示**: 3D点云/mesh视图、相机轨迹视图、当前帧的2D图像视图、IMU数据曲线图。
    *   **交互式修正**: 允许标注员拖动某个时刻的相机位姿，使其与3D场景对齐。系统应能基于此进行局部BA，平滑地调整周围轨迹。
    *   **质量评估辅助**: 自动高亮显示轨迹中速度或角速度异常的点，引导标注员关注潜在问题区域。

## 2.8 脏数据过滤方案

在数据最终入库前，必须经过一道严格的自动化“质检”程序。

*   **几何一致性检查**: 将深度图反投影到3D空间，再投影回相邻的相机视角。计算重投影误差，过大的误差表明标定或同步有问题。
*   **时序连续性检查**: 检查连续帧之间的时间戳间隔是否稳定。大的跳变意味着丢帧。检查IMU数据，过大的加速度值（>50 m/s²）通常是噪声或错误。
*   **数据熵检查**: 对于内容过于单调的片段（如长时间对着白墙），其图像熵会很低。可以过滤掉这些信息量稀疏的数据，以提高训练效率。

## 2.9 数据版本管理：DVC + LakeFS 实践

数据也应像代码一样被严格管理，以确保实验的可复现性。

*   **DVC (Data Version Control)**: 适用于百GB到TB级的数据集。
    *   **工作流**:
        1. `dvc add my_dataset/` # 将数据集目录交由DVC跟踪
        2. `git add my_dataset.dvc .gitignore` # 将生成的元数据文件提交到Git
        3. `git commit -m "Add initial office scene dataset"`
        4. `dvc push` # 将实际数据推送到远程存储（S3, GCS, etc.）
    *   **优势**: 轻量级，与Git工作流无缝集成。非常适合算法工程师个人或小团队使用。
*   **LakeFS/Delta Lake**: 适用于PB级的、多团队协作的“数据湖”场景。
    *   **特性**: 提供类似Git的`branch`, `commit`, `merge`操作，但直接作用于底层对象存储。支持“零拷贝”创建分支，让团队可以安全地在数据的隔离副本上进行实验，实验成功后再合并回主分支。这是中大型企业构建可靠数据基础设施的基石。

## 2.10 数据质量看板：Grafana + Great Expectations

数据管线的健康状况需要被实时监控。

*   **Great Expectations**: 这是一个数据验证工具。你可以用它来定义对数据的“断言”（Expectations）。
    ```python
    # Example Expectation Suite
    validator.expect_column_values_to_be_between("imu.accel_x", min_value=-20, max_value=20)
    validator.expect_table_row_count_to_be_between(1000, 100000) # Per sequence
    validator.expect_column_mean_to_be_between("image.brightness", 0.3, 0.7)
    ```
    在ETL管线的每个阶段运行这些验证，生成JSON格式的报告。
*   **Grafana Dashboard**: 将这些报告和数据本身的统计信息可视化。
    *   **数据分布监控**: 各场景类型（办公室、家庭、商场）的数据量占比；光照条件分布；路径复杂度分布。确保数据平衡。
    *   **ETL健康度**: 每天处理的数据量、被过滤掉的“脏数据”比例、各阶段处理耗时。
    *   **数据质量趋势**: 关键质量指标（如轨迹精度ATE）随时间的变化，帮助发现数据采集或处理流程中的系统性问题。

---

## 本章小结

本章我们系统地建立了一套从需求到最终可用训练集的数据工程全景图。其核心思想是，**高质量的数据是通过精心设计和严格的工程流程“制造”出来的，而不是偶然发现的**。

-   **战略先行**: 一切始于**数据需求矩阵**和**数据配方**，它们是连接算法目标与数据采集的蓝图。
-   **多源融合**: 采用**自采+开源+网络+合成**的“四位一体”策略。自采数据保证最高质量，开源与网络数据提供多样性，合成数据攻克长尾难题。
-   **技术基石**: **传感器同步与标定**是物理世界的数字化的基础，其精度决定了后续一切的可能性。自动化的**ETL与过滤管线**是规模化的保障。
-   **数据治理**: 将**版本控制(DVC/LakeFS)**和**质量监控(Great Expectations)**融入日常工作流，是确保数据资产长期健康、可信、可复现的唯一途径。

现在，我们拥有了坚实的数据基础，下一章将探讨如何利用这些数据，从经典的SLAM+规划方案开始，踏上人形机器人导航的算法之旅。

---

## 常见陷阱与错误 (Gotchas)

1.  **陷阱：忽视“卷帘快门”效应。**
    *   **症状**: 在机器人快速旋转时，VIO精度急剧下降，图像边缘出现“果冻效应”。
    *   **原因**: 消费级相机大多使用卷帘快门，图像的顶部和底部不是在同一时刻曝光的。当相机快速运动时，这会导致图像内部的几何畸变。
    *   **调试技巧**: 使用支持全局快门（Global Shutter）的工业相机是根本解决方案。如果预算有限，选择卷帘快门时间（readout time）尽可能短的相机，并在VIO算法中对这种畸变进行建模和补偿（如Kalibr就支持卷帘快门标定）。

2.  **陷阱：标定环境与工作环境不一致。**
    *   **症状**: 在实验室标定完美的系统，拿到实际场景中（如室外阳光下）就出现偏差。
    *   **原因**: 温度变化会导致IMU的零偏（bias）和相机内参发生漂移。光照变化会影响相机自曝光和白平衡，改变特征点的外观。
    *   **调试技巧**: 在多个代表性环境下进行标定，并验证标定结果的一致性。对于IMU，进行在线标定，即在系统运时持续估计和更新其零偏。对于相机，固定曝光和白平衡参数，而不是使用自动模式。

3.  **陷阱：合成数据中的“捷径学习” (Shortcut Learning)。**
    *   **症状**: 模型在合成验证集上表现完美，但在真实世界中泛化能力差。
    *   **原因**: 模型可能学到了合成数据中特有的、但与任务无关的“伪影”，例如某种特定的渲染纹理、所有物体都没有划痕等。
    *   **调试技巧**: **加大域随机化的力度**，不仅随机化光照和颜色，还要随机化纹理、增加表面瑕疵（划痕、污垢）、使用不同的渲染管线。更重要的是，始终保留一个纯真实数据的验证集，并将其作为模型选型的“黄金标准”。训练时，可以采用“合成数据预训练，真实数据微调”的策略。

4.  **陷阱：数据存储和访问成为瓶颈。**
    *   **症状**: GPU利用率低，训练脚本大部分时间在等待数据I/O。
    *   **原因**: 使用了低效的数据格式（如海量小体积的JPEG文件），或者数据加载逻辑没有充分利用多线程和预取（prefetching）。
    *   **调试技巧**: 将数据打包成TFRecord, WebDataset, 或 Petastorm 等适合大规模顺序读取的格式。使用 PyTorch的 `DataLoader` 时，将 `num_workers` 设置为大于1的数，并启用 `pin_memory=True`。如果使用云存储，确保训练机器与存储桶在同一区域，并使用专门为云优化的文件系统接口。
