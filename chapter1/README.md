# 第1章 ROS 2 概述与环境搭建

ROS（Robot Operating System，机器人操作系统）是用于构建机器人软件系统的开源开发框架。相比基于中心节点 `roscore` 的 ROS 1，ROS 2 底层全面切换到去中心化的 **DDS（Data Distribution Service）** 通信中间件，在实时性、多机协同、跨平台支持与工业级可靠性上完成了代际升级，是目前机器人算法验证与真机落地的绝对主力框架。

本章基于 **Ubuntu 24.04 LTS + ROS 2 Jazzy Jalisco** 基线，带你完成从核心理念认知、环境部署、第一个 C++/Python 节点跑通到 VS Code 工程化开发环境搭建的全流程，为后续通信机制与真机开发打好底座。

## 本章概览

| 章节 | 学习内容 | 学习收获（含工程进阶要点） |
| :--- | :--- | :--- |
| [1.1 ROS 2 简介](1.1-intro.md) | ROS 2 的设计目标、核心架构演进以及与 ROS 1 的本质差异 | 建立对 DDS 去中心化通信的底层认知，明确 ROS 2 在机器人系统中的定位 |
| [1.2 ROS 2 安装](1.2-install.md) | Ubuntu 24.04 下安装 ROS 2 Jazzy、配置环境变量与测试校验 | 独立搭建干净的开发环境，掌握 `ROS_DOMAIN_ID` 多机隔离与多版本环境管理 |
| [1.3 ROS 2 快速体验](1.3-quickstart.md) | 分别使用 C++ (`rclcpp`) 与 Python (`rclpy`) 编写并运行第一个节点 | 走通工作空间创建、功能包初始化、`colcon build` 编译与 `ros2 run` 运行全链路 |
| [1.4 ROS 2 集成开发环境搭建](1.4-vscode.md) | 配置 VS Code 的 C/C++、CMake、ROS 扩展及头文件路径补全 | 解决 `rclcpp` 头文件标红与代码跳转问题，配置高效的编译/调试任务 |
| [1.5 ROS 2 体系框架](1.5-architecture.md) | ROS 2 文件系统、计算图概念以及 `ament_cmake` / `package.xml` 规范 | 读懂标准功能包结构，掌握 `rosdep` 依赖管理与常用调试命令行工具 |
| [1.6 本章小结](1.6-summary.md) | 本章高频命令速查与环境搭建避坑清单 | 沉淀可直接复用的 C++ 功能包模板与排错记录 |