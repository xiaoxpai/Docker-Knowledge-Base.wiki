
实现第一个`Dockerfile` 自定义容器镜像文件

## 一个简单的`Dockerfile` 脚本

```bash

# STEP1
FROM alpine
# STEP2
RUN apk add --update redis
# STEP3
CMD redis-server
```



![image](https://github.com/user-attachments/assets/0a58d6e3-f3c2-4cec-bd08-31c3a10664fa)


## 幕后工作原理 

![Docker-basic-chapter-12 docker build dockerfile幕后流程简易图 drawio](https://github.com/user-attachments/assets/48359ac9-0afe-456b-beff-ea046cb02db8)

