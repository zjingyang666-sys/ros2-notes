# 《ROS 2 核心篇》工程学习总控台

## 1. 开发基线与参考入口
- **系统与版本**：Ubuntu 24.04 LTS + ROS 2 Jazzy Jalisco（对应课程 Humble，差异项单独标注）
- **主力技术栈**：C++ (`rclcpp`) 为主，Python (`rclpy`) 辅助 Launch 与脚本；构建工具 `colcon` + `ament_cmake`
- **核心查阅文档**：
  - ROS 2 官方文档：https://docs.ros.org/en/jazzy/
  - 功能包索引（ROS Index）：https://index.ros.org/
  - 坐标系与单位规范：REP-103 / REP-105

## 2. 核心章节与工程进阶映射表

| 章节 | 课程基础内容 | 真机工程必补深水区（自加项） | 验收产出物（GitHub 打卡） |
| :--- | :--- | :--- | :--- |
| **Ch.1 环境与工作空间** | 概念、VS Code 配置 | `colcon` 增量编译、`ament_cmake` 规范、多机 `ROS_DOMAIN_ID` 隔离 | 标准化 C++ 功能包模板 |
| **Ch.2 通信机制核心** | Topic / Service / Action / Parameter | 自定义 `.msg/.srv/.action` 接口包、参数动态回调校验 | 一套完整的 C++ 通信交互 Demo |
| **Ch.3 通信底层与避坑** | 零散实用知识点 | **QoS 策略矩阵、多线程 Executor 与回调组、Composable 零拷贝、Lifecycle 节点** | 防死锁多线程服务调用 + QoS 排障笔记 |
| **Ch.4 Launch 与 rosbag2** | 批量启动、数据录放 | Python Launch + YAML 参数解耦、MCAP 录制、PlotJuggler/Foxglove 曲线分析 | 多节点一键启动包 + 离线回放脚本 |
| **Ch.5 坐标变换 TF2** | 静态/动态广播与监听 | REP-105 坐标树规范、时间戳同步、TF 延迟/外推报错排查 | 多传感器坐标树广播与坐标变换节点 |
| **Ch.6 可视化与建模** | RViz 2、URDF 建模 | **Xacro 模块化**、准确配置 `inertial`/`collision`、为 Gazebo Sim 预留接口 | 可在 RViz 2 中联动关节的 Xacro 机器人模型 |

## 3. 全局踩坑与版本差异日志（持续追加）
- [ ] **Humble → Jazzy 差异**：（记录学习中遇到的头文件、API、命令行变动）
- [ ] **高频报错库**：（记录报错信息 → 根因 → 最小复现与解法）