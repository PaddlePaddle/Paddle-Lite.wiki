<!--ts-->
* [源码编译指南](#源码编译指南)
  * [一、环境准备](#一环境准备)
     * [1、 Docker开发环境](#1-docker开发环境)
        * [Docker简介](#docker简介)
        * [准备Docker镜像](#准备docker镜像)
           * [从Dockerhub直接拉取Docker镜像（推荐）](#从dockerhub直接拉取docker镜像推荐)
           * [从DockFile编译出Docker镜像](#从dockfile编译出docker镜像)
        * [创建Docker容器](#创建docker容器)
        * [补充说明](#补充说明)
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

源码编译部分，Paddle-Lite 提供了一键编译安装工具 `lite/tools/build.sh` 用于编译移动端部署库。

其有三种编译模式：

- `tiny_publish` ：编译移动端部署 lib，不依赖任何第三方库（包括 protobuf）
- `full_publish` ：编译离线模型转化工具在内的全量的库
- `test` ：编译所有移动端的单元测试，适用于开发者

具体的编译流程包括：

1. 准备环境，可以使用docker，或者使用 Linux 裸机
2. 调用 `build.sh` 脚本一键编译

## 一、环境准备

目前支持两种编译环境，一种是在docker虚拟机中编译，另外一种是直接在 Linux系统 （推荐 Ubuntu 16.04）的环境下编译。

### 1、 Docker开发环境

#### Docker简介

[Docker](https://www.docker.com/) 是一个开源的应用容器引擎, 使用沙箱机制创建独立容器，方便运行不同程序。Docker初学者可以参考[Docker使用方法](https://thenewstack.io/docker-station-part-one-essential-docker-concepts-tools-terminology/)正确安装Docker。

#### 准备Docker镜像

可以选择拉取Docker镜像到本地，也可以选择从本地编译出docker镜像

##### 从Dockerhub直接拉取Docker镜像（推荐）

```
docker pull paddlepaddle/paddle-lite:2.0.0_beta
```


##### 从DockFile编译出Docker镜像

如果不直接拉取Docker镜像，也可以从源码中的dockerfile编译出Docker镜像：
    
```
git clone https://github.com/PaddlePaddle/Paddle-Lite.git
cd Paddle-Lite/lite/tools
mkdir mobile_image
cp Dockerfile.mobile mobile_image/Dockerfile
cd mobile_image
docker build -t paddlepaddle/paddle-lite .
```

镜像准备成功后可以使用```docker images```命令可以看到新增的```paddlepaddle/paddle-lite```镜像。


#### 创建Docker容器

在base_path目录，执行如下代码创建Docker容器并进入容器

```
docker run -it --name paddlelite_docker -v $PWD/Paddle-Lite:/Paddle-Lite --net=host paddlepaddle/paddle-lite /bin/bash
```
容器被命名为paddlelite_docker，将当前目录下的Paddle-Lite挂在到容器的/Paddle-Lite目录，上述命令自动进入容器中。

#### 补充说明

* 当您需要第二次进入Docker容器中，使用如下命令：

  ```SHELL
  #启动之前的创建的容器
  docker start name_of_container
  #进入启动的容器
  docker attach name_of_container  
  ```

* 当您需要停止正在运行的Docker容器，使用如下命令：

  ```shell
  docker stop name_of_container
  ```

* 当您需要重新启动正在运行的Docker容器，使用如下命令：

  ```shell
  docker restart name_of_container
  ```

* 当您需要删除不需要的Docker容器，可以通过下面命令删除已停止的容器

  ```shell
  docker rm name_of_container
  ```
### 2、Linux 开发环境
#### 环境要求

- gcc、g++、git、make、curl、python
- cmake（建议使用3.10或以上版本）
- Java environment
- Arm linux compile
- Android ndk (ndk18以下版本)

#### 具体步骤

安装软件部分以 Ubuntu 为例，其他 Linux 发行版类似。

> **注意**：下列安装命令可能需要sudo，请自行添加并检查安装是否成功。

1、安装基础软件

```
apt-get install -y --no-install-recommends gcc g++ git make curl python unzip
```

2、安装cmake（建议使用3.10或以上版本），例如：

```
curl -O https://mms-res.cdn.bcebos.com/cmake-3.10.3-Linux-x86_64.tar.gz && \
    tar xzf cmake-3.10.3-Linux-x86_64.tar.gz && \
    mv cmake-3.10.3-Linux-x86_64 /opt/cmake-3.10 && \  
    ln -s /opt/cmake-3.10/bin/cmake /usr/bin/cmake && \
    ln -s /opt/cmake-3.10/bin/ccmake /usr/bin/ccmake
```
补充说明：若第一次安装使用 `curl` 后运行出现证书问题： `curl error: Problem with the SSL CA cert (path access rights?)` 。则需要安装 `ca_cert`: `apt-get install ca-certificates`

3、安装Java Environment

```
apt-get install  default-jdk
```

4、在`https://developer.android.com/ndk/downloads/`地址下载安装NDK，例如：

```bash
cd /tmp && curl -O https://dl.google.com/android/repository/android-ndk-r17c-linux-x86_64.zip
cd /opt && unzip /tmp/android-ndk-r17c-linux-x86_64.zip
```
**如果已经有 NDK，可以跳过本步**

5、在 .bashrc 或者 .bash_profile 中设置 NDK 环境变量，例如：

```bash
#export NDK_ROOT= user/path/to/android-ndk-r17c
export NDK_ROOT=/opt/android-ndk-r17c
```

设置环境变量后，执行```source path_to_bashrc_or_bash_profile```使其生效。

### 3、Mac OS 开发环境（只支持 tiny publish 编译 ）

#### 环境要求

- gcc、git、make、curl、unzip
- cmake（建议使用3.10或以上版本）
- Android ndk (ndk18以下版本)

#### 具体步骤

1、安装基础软件

```bash
brew install curl gcc git make unzip
```

2、安装cmake（建议使用3.10或以上版本），例如：

```bash
brew install camke
```
3、在`https://developer.android.com/ndk/downloads/`地址下载安装NDK，例如：

```bash
cd ~/Document && curl -O https://dl.google.com/android/repository/android-ndk-r17c-darwin-x86_64.zip
cd ~/Library && unzip ~/Documents/android-ndk-r17c-darwin-x86_64.zip
```
**如果已经有 NDK，可以跳过本步**

4、在 .bashrc 或者 .bash_profile 中设置 NDK 环境变量，例如：

```
#export NDK_ROOT= user/path/to/android-ndk-r17c
export NDK_ROOT=~/Library/android-ndk-r17c
```

## 二、编译PaddleLite
### 下载源代码
```bash
git clone https://github.com/PaddlePaddle/Paddle-Lite.git
cd Paddle-Lite
```
### 编译源代码

- 编译tiny publish so lib，这是手机端的部署库，体积小， **不依赖任何第三方库**
```bash
./lite/tools/build.sh --arm_os=android --arm_abi=armv8 --arm_lang=gcc --android_stl=c++_static tiny_publish

```
- 编译full publish so lib（**mac os 下不支持**），这里是适用于多平台的部署库，体积会稍大，里面会编译离线模型转换工具，这个需要依赖 gflags 等第三方库
```bash
 ./lite/tools/build.sh --arm_os=android --arm_abi=armv8 --arm_lang=gcc --android_stl=c++_static full_publish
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

### 编译选项
编译脚本 `./lite/tools/build.sh` 参数说明

  - `--arm_os` ：选择安装平台，可选```android```
  - `--arm_abi` ：选择编译的arm版本，可选```armv8```、```armv7```
  - `--arm_lang` ：选择编译器，可选```gcc```、```clang```，建议使用```gcc```
  - `--android_stl` ：可选```c++_static```(静态链接STL）, `c++_shared`(动态链接STL)
  - `--build_extra` ：是否编译控制流相关op,kernel，可选 `ON|OFF`
  - target：可选```tiny_publish```(mobile 部署库)、```full_publish```(非mobile 全量库)、```test```(单元测试)
    - `tiny_publish` ：mobile 部署库，编译部署必须最小集合
    - `full_publish` ：编译适用于所有平台的部署库
    - `test`：单元测试（开发用）
