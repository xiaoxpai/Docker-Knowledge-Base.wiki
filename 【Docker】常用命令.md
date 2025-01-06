创建并运行容器

```bash
docker run container_id
```

创建容器并启动
```bash
docker create container_id
```

> 这两个是独立的过程
docker run = docker create + docker run


容器的生命周期

缓慢停止
```bash
docker stop container_id 
```

立即关闭
```bash
docker kill container_id 
```

物理删除“停止的容器”

```bash
docker system prune
```

查看docker日志
```bash
docker logs container_id
```


---

## 在容器内部执行指令

不重复打开正在运行容器或上下文打开一个shell终端
```bash
docker exec -it container_id [sh/bash/zsh]
```

- `-i` 确保信息定向传输到某处
- `-t` 文本格式化，暂时这么理解

允许将输入到终端内容定向到郑州运行的进程中，且将信息返回到终端



 