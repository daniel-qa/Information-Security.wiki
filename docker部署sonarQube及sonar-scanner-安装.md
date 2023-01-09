# docker部署sonarQube及sonar-scanner 安装
https://liufenglin.cn/archives/docker%E9%83%A8%E7%BD%B2sonarqube%E5%8F%8Asonar-scanner%E5%AE%89%E8%A3%85

## 环境准备
```
# 创建容器映射路径
sudo mkdir -p /home/sonar/postgres/{postgresql,data}
sudo mkdir -p  /home/sonar/sonarqube/{extensions,logs,data,conf}
sudo chmod -R 777 /home/sonar/*  # 启动容器映射路径权限问题
```

```
docker pull postgres:12.3
docker pull sonarqube:7.9.2-community
```