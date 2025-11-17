# 如何查看容器的启动命令

本文档介绍了几种查看 Docker 容器启动命令的方法。

## 方法一：使用 docker inspect

`docker inspect` 是最常用和最全面的方法，可以查看容器的详细配置信息。

### 查看运行中的容器

```bash
docker inspect <容器名称或ID>
```

### 查看启动命令

```bash
docker inspect -f '{{.Config.Cmd}}' <容器名称或ID>
```

### 查看完整的启动参数（包括 ENTRYPOINT）

```bash
docker inspect -f '{{.Config.Entrypoint}} {{.Config.Cmd}}' <容器名称或ID>
```

### 查看完整的 JSON 配置

```bash
docker inspect <容器名称或ID> | jq '.[0].Config'
```

## 方法二：使用 docker ps

查看正在运行的容器及其命令：

```bash
docker ps
```

查看所有容器（包括已停止的）：

```bash
docker ps -a
```

查看完整的命令（不截断）：

```bash
docker ps --no-trunc
```

## 方法三：使用 docker container inspect

这是 `docker inspect` 的新版本命令格式：

```bash
docker container inspect <容器名称或ID>
```

查看启动配置的特定部分：

```bash
docker container inspect --format='{{json .Config}}' <容器名称或ID> | jq
```

## 方法四：查看容器的创建历史

查看容器镜像的构建历史，了解镜像层和命令：

```bash
docker history <镜像名称或ID>
```

查看详细的构建历史（不截断）：

```bash
docker history --no-trunc <镜像名称或ID>
```

## 实用示例

### 示例 1：查看 nginx 容器的启动命令

```bash
# 启动一个 nginx 容器
docker run -d --name my-nginx nginx

# 查看启动命令
docker inspect -f '{{.Config.Cmd}}' my-nginx

# 输出示例: [nginx -g daemon off;]
```

### 示例 2：查看容器的环境变量

```bash
docker inspect -f '{{.Config.Env}}' <容器名称或ID>
```

### 示例 3：查看容器的工作目录

```bash
docker inspect -f '{{.Config.WorkingDir}}' <容器名称或ID>
```

### 示例 4：查看容器的端口映射

```bash
docker inspect -f '{{.NetworkSettings.Ports}}' <容器名称或ID>
```

### 示例 5：查看容器的挂载卷

```bash
docker inspect -f '{{.Mounts}}' <容器名称或ID>
```

## 完整配置信息字段说明

使用 `docker inspect` 可以查看以下关键信息：

- **Config.Cmd**: 容器启动时执行的命令
- **Config.Entrypoint**: 容器的入口点
- **Config.Env**: 环境变量
- **Config.Image**: 使用的镜像
- **Config.WorkingDir**: 工作目录
- **Config.ExposedPorts**: 暴露的端口
- **HostConfig**: 主机配置（资源限制、网络模式等）
- **NetworkSettings**: 网络配置
- **Mounts**: 挂载的卷

## 使用 jq 美化输出

如果系统安装了 `jq`，可以美化 JSON 输出：

```bash
docker inspect <容器名称或ID> | jq '.[0].Config'
```

只查看启动命令相关信息：

```bash
docker inspect <容器名称或ID> | jq '.[0] | {Cmd: .Config.Cmd, Entrypoint: .Config.Entrypoint, WorkingDir: .Config.WorkingDir}'
```

## 注意事项

1. **容器必须存在**：容器不需要正在运行，但必须存在（未被删除）才能使用 `docker inspect`
2. **权限要求**：某些操作可能需要 root 权限或将用户添加到 docker 组
3. **命令格式差异**：不同版本的 Docker 可能在输出格式上略有差异
4. **ENTRYPOINT vs CMD**：
   - ENTRYPOINT 定义容器启动时的主命令
   - CMD 提供默认参数或命令
   - 实际执行的命令是 ENTRYPOINT + CMD 的组合

## 常见问题

### Q: 如何查看已停止容器的启动命令？

A: 使用相同的 `docker inspect` 命令，只要容器没有被删除即可。

### Q: 如何复制容器的启动命令来重新创建容器？

A: 可以使用 `docker inspect` 查看所有配置，然后使用 `docker run` 命令重新创建：

```bash
# 导出容器配置
docker inspect <容器名称或ID> > container-config.json

# 或使用 runlike 工具自动生成 docker run 命令
# 安装: pip install runlike
runlike <容器名称或ID>
```

### Q: docker ps 显示的命令被截断了怎么办？

A: 使用 `--no-trunc` 参数：

```bash
docker ps --no-trunc
```

## 相关命令

- `docker logs <容器ID>`: 查看容器日志
- `docker top <容器ID>`: 查看容器内运行的进程
- `docker exec -it <容器ID> /bin/bash`: 进入容器内部
- `docker port <容器ID>`: 查看端口映射
- `docker stats <容器ID>`: 查看容器资源使用情况
