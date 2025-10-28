# SkyPilot 模板 / SkyPilot Templates

本目录包含 SkyPilot 任务提交的各种模板。

This directory contains various templates for submitting SkyPilot tasks.

## 模板列表 / Template List

1. **basic-gpu.yaml** - 基础单 GPU 任务模板 / Basic single GPU task template
2. **multi-gpu.yaml** - 多 GPU 任务模板 / Multi-GPU task template
3. **distributed-training.yaml** - 分布式训练模板 / Distributed training template
4. **jupyter-notebook.yaml** - Jupyter Notebook 服务模板 / Jupyter Notebook service template

## 使用方法 / How to Use

### 1. 复制模板 / Copy Template

```bash
cp basic-gpu.yaml my-task.yaml
```

### 2. 编辑配置 / Edit Configuration

根据你的需求修改模板文件：
- 修改 `setup` 部分的环境配置
- 修改 `run` 部分的任务命令
- 调整 GPU 数量和类型

Edit the template file according to your needs:
- Modify the `setup` section for environment configuration
- Modify the `run` section for task commands
- Adjust GPU count and type

### 3. 提交任务 / Submit Task

```bash
sky launch my-task.yaml
```

### 4. 查看状态 / Check Status

```bash
sky status
```

### 5. 查看日志 / View Logs

```bash
sky logs <cluster-name>
```

### 6. 停止任务 / Stop Task

```bash
sky down <cluster-name>
```

## 最佳实践 / Best Practices

1. **资源管理 / Resource Management**
   - 使用完毕后及时释放资源 / Release resources promptly after use
   - 避免长时间占用 GPU / Avoid prolonged GPU occupation
   - 合理设置任务超时时间 / Set reasonable task timeout

2. **命名规范 / Naming Convention**
   - 使用有意义的集群名称 / Use meaningful cluster names
   - 格式：`<username>-<project>-<task>` / Format: `<username>-<project>-<task>`
   - 例如 / Example: `zhangsan-llm-training`

3. **环境配置 / Environment Setup**
   - 使用 conda 或 virtualenv 管理依赖 / Use conda or virtualenv for dependencies
   - 在 setup 阶段安装所有依赖 / Install all dependencies in the setup phase
   - 缓存大型数据集和模型 / Cache large datasets and models

4. **监控和调试 / Monitoring and Debugging**
   - 定期检查任务状态 / Regularly check task status
   - 使用 TensorBoard 或 W&B 监控训练 / Use TensorBoard or W&B for training monitoring
   - 保存检查点以便恢复 / Save checkpoints for recovery

## 常见问题 / FAQ

### Q: 如何选择 GPU 类型？ / How to choose GPU type?

A: 使用 `resources.accelerators` 字段指定，例如 `A6000:1` 表示 1 张 A6000 卡。

Use the `resources.accelerators` field, e.g., `A6000:1` means 1 A6000 card.

### Q: 如何使用多 GPU？ / How to use multiple GPUs?

A: 修改 `A6000:1` 为 `A6000:N`，其中 N 是 GPU 数量。

Change `A6000:1` to `A6000:N`, where N is the number of GPUs.

### Q: 任务失败如何调试？ / How to debug failed tasks?

A: 使用 `sky logs <cluster-name>` 查看详细日志。

Use `sky logs <cluster-name>` to view detailed logs.

### Q: 如何传输数据？ / How to transfer data?

A: 使用 `file_mounts` 字段挂载本地文件或远程存储。

Use the `file_mounts` field to mount local files or remote storage.

## 参考资源 / References

- [SkyPilot Documentation](https://skypilot.readthedocs.io/)
- [SkyPilot Examples](https://github.com/skypilot-org/skypilot/tree/master/examples)
- [YAML Configuration Reference](https://skypilot.readthedocs.io/en/latest/reference/yaml-spec.html)
