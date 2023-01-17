# Sonarqube 及 Sonar Scanner 容器化

* Dockerfile

```
FROM ubuntu:20.04  AS builder

# 安装依赖
RUN apt-get update && apt-get upgrade -y && apt-get install -y sudo
RUN apt-get install wget -y && apt-get install unzip -y

# Install Tools
RUN sudo apt-get install git -y

# Install JAVA
RUN DEBIAN_FRONTEND=noninteractive apt install default-jdk -y

FROM builder AS build1
# Install Sonarqube
#RUN wget https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-4.7.0.2747-linux.zip
ADD sonarqube-9.8.0.63668.zip /opt/sonarqube/sonarqube-9.8.0.63668.zip
#RUN unzip sonar-scanner-cli-4.7.0.2747-linux.zip

```

* 要新增 sonar 的使用者，資料夾權限要設為 sonar:sonar, 並用 sonar 帳號執行


* run_sonarqube.sh
```
#!/bin/bash

# Build
docker build --tag=sonarqube-custom .

cd /opt/sonarqube

pwd
ls

docker run --name sonarqube -ti -p 9000:9000 --rm sonarqube-custom

#docker run --name sonarqube -ti -p 9000:9000 -v /opt/sonarqube/data:/opt/sonarqube/data -v /opt/sonarqube/code:/opt/sonarqube/code sonarqube-custom

#docker run --name sonarqube -ti -p 9000:9000 -v data:/opt/sonarqube/data -v code:/opt/sonarqube/code sonarqube-custom


# Run Sonarqube
#docker run --name sonarqube -ti -p 9000:9000 -v data:/opt/sonarqube/data sonarqube
#docker run --name sonarqube -ti -p 9000:9000 -v data:/opt/sonarqube/data -v code:/opt/sonarqube/code sonarqube-custom
```

