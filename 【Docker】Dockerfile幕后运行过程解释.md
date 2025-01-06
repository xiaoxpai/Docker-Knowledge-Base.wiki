
实现第一个`Dockerfile` 自定义容器镜像文件

```bash
# STEP1
FROM alpine
# STEP2
RUN apk add --update redis
# STEP3
CMD redis-server
```

![image](https://github.com/user-attachments/assets/0a58d6e3-f3c2-4cec-bd08-31c3a10664fa)
