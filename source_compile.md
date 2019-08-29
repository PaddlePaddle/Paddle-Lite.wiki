<!--ts-->
* [源码编译指南](#源码编译指南)
  * [一、环境准备](#一环境准备)
     * [1、 Docker开发环境](#1-docker开发环境)
        * [准备Docker镜像](#准备docker镜像)
        * [创建Docker容器](#创建docker容器)
        * [常用Docker命令](#Docker常用命令)
     * [2、Linux 开发环境](#2linux-开发环境)
        * [环境要求](#环境要求)
        * [具体步骤](#具体步骤)
  * [二、编译PaddleLite](#二编译paddlelite)
     * [下载源代码](#下载源代码)
     * [编译源代码](#编译源代码)
     * [加速第三方依赖repo的下载](#加速第三方依赖repo的下载)
     * [编译选项](#编译选项)

<!-- Added by: yanchunwei, at: Mon Aug 26 16:22:26 CST 2019 -->

<!--te-->

# 源码编译指南

Paddle-Lite 提供了移动端的一键源码编译脚本 `lite/tools/build.sh`，编译流程如下：

1. 准备环境（选择其一）：Docker交叉编译环境、Linux交叉编译环境
2. 编译：调用`build.sh`脚本一键编译

## 一、环境准备

目前支持两种编译的环境：

1. Docker 容器环境；
2. 在 Linux（推荐 Ubuntu 16.04）环境。

### 1、 Docker开发环境

[Docker](https://www.docker.com/) 是一个开源的应用容器引擎, 使用沙箱机制创建独立容器，方便运行不同程序。Docker初学者可以参考[Docker使用方法](https://thenewstack.io/docker-station-part-one-essential-docker-concepts-tools-terminology/)正确安装Docker。

#### 准备Docker镜像

有两种方式准备Docker镜像，推荐方式一：从Dockerhub直接拉取Docker镜像

```shell
# 方式一：从Dockerhub直接拉取Docker镜像
docker pull paddlepaddle/paddle-lite:2.0.0_beta

# 方式二：本地源码编译Docker镜像
git clone https://github.com/PaddlePaddle/Paddle-Lite.git
cd Paddle-Lite/lite/tools
mkdir mobile_image
cp Dockerfile.mobile mobile_image/Dockerfile
cd mobile_image
docker build -t paddlepaddle/paddle-lite .
# 镜像编译成功后，可用`docker images`命令，看到`paddlepaddle/paddle-lite`镜像。
```

#### 进入Docker容器

在拉取PaddleLite仓库代码的上层目录，执行如下代码，进入Docker容器：

```shell
docker run -it \
  --name paddlelite_docker \
  -v $PWD/Paddle-Lite:/Paddle-Lite \
  --net=host \
  paddlepaddle/paddle-lite /bin/bash
```

该命令的含义：将容器命名为`paddlelite_docker`即`<container-name>`，将当前目录下的`Paddle-Lite`文件夹挂载到容器中的`/Paddle-Lite`这个根目录下，并进入容器中。至此，完成Docker环境的准备。

#### Docker常用命令

```shell
# 启动停止的容器
docker start <container-name>

# 从shell进入已启动的容器
docker attach <container-name>

# 停止正在运行的Docker容器
docker stop <container-name>

# 重新启动正在运行的Docker容器
docker restart <container-name>

# 删除Docker容器
docker rm <container-name>
```

### 2、Linux 开发环境

#### 交叉编译环境要求

- gcc、g++、git、make、wget、python、adb
- Java environment
- cmake（建议使用3.10或以上版本）
- Android  (ndk18以下版本)

#### 具体步骤

安装软件部分以 Ubuntu 为例，其他 Linux 发行版类似。

```shell
# 1. Install basic software
apt update
apt-get install -y --no-install-recommends \
  gcc g++ git make wget python unzip adb

# 2. Prepare Java env.
apt-get install -y default-jdk

# 3. Install cmake 3.10 or above
wget -c https://mms-res.cdn.bcebos.com/cmake-3.10.3-Linux-x86_64.tar.gz && \
    tar xzf cmake-3.10.3-Linux-x86_64.tar.gz && \
    mv cmake-3.10.3-Linux-x86_64 /opt/cmake-3.10 && \  
    ln -s /opt/cmake-3.10/bin/cmake /usr/bin/cmake && \
    ln -s /opt/cmake-3.10/bin/ccmake /usr/bin/ccmake

# 4. Download Android NDK for linux-x86_64
#     Note: Skip this step if NDK installed
#     recommand android-ndk-r17c-darwin-x86_64
#     ref: https://developer.android.com/ndk/downloads
cd /tmp && curl -O https://dl.google.com/android/repository/android-ndk-r17c-linux-x86_64.zip
cd /opt && unzip /tmp/android-ndk-r17c-linux-x86_64.zip

# 5. Add environment ${NDK_ROOT} to `~/.bashrc` 
echo "export NDK_ROOT=/opt/android-ndk-r17c" >> ~/.bashrc
source ~/.bashrc
```

至此，完成 Linux 交叉编译环境的准备。

### 3、Mac OS 开发环境（只支持 tiny publish 编译 ）

#### 交叉编译环境要求

- gcc、git、make、curl、unzip
- cmake（建议使用3.10或以上版本）
- Android ndk (ndk18以下版本)

#### 具体步骤

```bash
# 1. Install basic software
brew install -y curl gcc git make unzip

# 2. Install cmake 3.10 or above
brew install -y cmake

# 3. Download Android NDK for Mac
#     recommand android-ndk-r17c-darwin-x86_64
#     ref: https://developer.android.com/ndk/downloads
#     Note: Skip this step if NDK installed
cd ~/Document && curl -O https://dl.google.com/android/repository/android-ndk-r17c-darwin-x86_64.zip
cd ~/Library && unzip ~/Documents/android-ndk-r17c-darwin-x86_64.zip

# 4. Add environment ${NDK_ROOT} to `~/.bash_profile` 
echo "export NDK_ROOT=/opt/android-ndk-r17c" >> ~/.bash_profile
source ~/.bash_profile
```

至此，完成 Mac 交叉编译环境的准备。

## 二、编译PaddleLite

### 下载源代码

```shell
git clone https://github.com/PaddlePaddle/Paddle-Lite.git
cd Paddle-Lite
git checkout <release-version-tag>
```

### 编译模式与编译选项

编译脚本`./lite/tools/build.sh`，支持三种编译模式：

| 编译模式 | 介绍 | 适用对象 |
|:-------:|-----|:-------:|
| tiny_publish | 编译移动端部署库，不依赖任何第三方库 | 用户 |
| full_publish | 编译所有平台，（可将模型转换为无需protobuf依赖的naive buffer格式，供tiny_publish库使用）在内的全量库 | 用户 |
| test | 编译 tiny_publish + full_publish + 所有移动端的单元测试 | 框架开发者 |

编译脚本`./lite/tools/build.sh`，追加参数说明：

|   参数     |     介绍     |     值     |
|-----------|-------------|-------------|
| --arm_os   |必选，选择安装平台     | `android` |
| --arm_abi  |必选，选择编译的arm版本| `armv8`、`armv7`|
| --arm_lang |必选，选择编译器 | `gcc`、`clang`|
| --android_stl |必选，选择静态链接STL或动态链接STL | `c++_static`、`c++_shared`|
| target |必选，选择编译模式，`tiny_publish`为编译移动端部署库、`full_publish`为编译适用于所有平台的全量部署库、`test`为`tiny_publish`和`full_publish`以及单元测试 | `tiny_publish`、`full_publish`、`test` | 
| --build_extra |可选，是否编译控制流相关op、kernel | `ON`、`OFF`|

### 编译源代码

- 编译tiny publish so lib，手机端库，体积小，不依赖任何第三方库

```shell
./lite/tools/build.sh \
  --arm_os=android \
  --arm_abi=armv8 \
  --arm_lang=gcc \
  --android_stl=c++_static \
  tiny_publish
```

- 编译full publish so lib（**mac os 下不支持**）：用于多平台部署库，体积较大，会编译离线模型转换工具，这个需要依赖 gflags 等第三方库

```shell
./lite/tools/build.sh \
  --arm_os=android \
  --arm_abi=armv8 \
  --arm_lang=gcc \
  --android_stl=c++_static \
  full_publish
```

编译最终产物位于 `build.lite.xxx.xxx.xxx` 下的 `inference_lite_lib.xxx.xxx` ，比如 android 下 armv7 的产物位于
![](https://user-images.githubusercontent.com/328693/63631174-5c53e580-c656-11e9-8726-d8cf7500a7f2.png)

相应的内容（可能）如下

![](https://user-images.githubusercontent.com/328693/63631178-65dd4d80-c656-11e9-804e-c091963f6dc0.png)

### 加速第三方依赖repo的下载

在 `full_publish` 及 `test` 两种编译模式中，需要使用 `protobuf` 等第三方依赖 github repo，在国内网络下载速度可能比较慢。

移动端相关编译所需的第三方库均位于 `<PaddleLite>/third-party` 目录下，默认编译方式会利用 `git submodule` 链上相关的 `protobuf` 等第三方 github repo

<img src="https://user-images.githubusercontent.com/328693/63671902-3e7faf80-c813-11e9-8522-9dd5dbe748ce.png"/>

  - 但 protobuf  等repo 比较庞大，可能在执行 `git submodule update --init --recursive` 命令时，下载比较慢，带来 hang 住的感觉


为了加速第三方 repo 的下载，目前最新的 `build.sh` 和 `ci_build.sh` 两个编译工具均支持从国内 CDN 下载第三方的压缩包

方法：clone 完 PaddleLite 代码后，手动删除 `third-party` 目录，比如

```bash
git clone https://github.com/PaddlePaddle/Paddle-Lite.git
cd Paddle-Lite
rm -rf third-party

# 注意，此命令只作示范
./lite/tools/build.sh --arm_os=android --arm_abi=armv8 --arm_lang=gcc --android_stl=c++_static full_publish
# 后续，脚本会忽略 submodule，改为下载第三方压缩包，并解压开始相应编译
```

效果：

<img src="https://user-images.githubusercontent.com/328693/63672028-9a4a3880-c813-11e9-994f-4e8b78883971.png"/>


