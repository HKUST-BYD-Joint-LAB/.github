# HKUST-BYD-Joint Lab

## 重要通知 / Important Notice

**严禁占卡，发现封号**

**Card hogging is strictly prohibited. Violators will have their accounts suspended.**

## 可用集群 / Available Clusters

目前可使用集群：
1. **A6000 × 24** - Available Now
2. **Coming soon** - More resources will be added

## 使用方法 / Usage

使用 SkyPilot 提交任务 / Submit tasks using SkyPilot

### 基本概念 / Basic Concepts

- **cluster** = 实例 / Instance
- **job** = 任务 / Task

### 模板 / Templates

模板见 `skypilot-template/` 目录

See templates in the `skypilot-template/` directory

### 调度器 / Scheduler

目前没有 GPU 调度器，后续会加上 Kai Scheduler，基于公平原则调度所有任务。

Currently, there is no GPU scheduler. Kai Scheduler will be added in the future to schedule all tasks based on fairness principles.

## 快速开始 / Quick Start

1. 安装 SkyPilot / Install SkyPilot:
   ```bash
   pip install skypilot
   ```

2. 查看模板文件 / Check template files:
   ```bash
   cd skypilot-template
   ```

3. 提交任务 / Submit a task:
   ```bash
   sky launch your-task.yaml
   ```

4. 查看任务状态 / Check task status:
   ```bash
   sky status
   ```

## 更多资源 / More Resources

- [SkyPilot Documentation](https://skypilot.readthedocs.io/)
- [SkyPilot GitHub](https://github.com/skypilot-org/skypilot)