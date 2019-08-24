# 使用 Docker 源码编译

## Docker简介

[Docker](https://www.docker.com/) 是一个开源的应用容器引擎, 使用沙箱机制创建独立容器，方便运行不同程序。Docker初学者可以参考[Docker使用方法](https://thenewstack.io/docker-station-part-one-essential-docker-concepts-tools-terminology/)正确安装Docker。

## 准备Docker镜像

Lite为开发者提供Docker镜像，使用该镜像可以方便编译PaddleLite，免去配置编译环境的麻烦。

您可以选择拉取Docker镜像到本地，也可以选择从本地编译出docker镜像
### 从Dockerhub直接拉取Docker镜像（推荐）

```
docker pull paddlepaddle/paddle-lite:2.0.0_beta
```
拉取需要一定时间，完成后可以使用```docker images```看到新增的```paddlepaddle/paddle-lite```镜像。

### 从DockFile编译出Docker镜像

如果不选择直接拉取Docker镜像，也可以在base_path目录下，执行如下代码编译出Docker镜像：
    
```
cd Paddle-Lite/lite/tools
mkdir mobile_image
cp Dockerfile.mobile mobile_image/Dockerfile
cd mobile_image
docker build -t paddlepaddle/paddle-lite .
```
编译需要一定时间，完成后可以使用```docker images```看到新增的```paddlepaddle/paddle-lite```镜像。

## Clone PaddleLite代码
假定当前路径是base_path，
```
git clone https://github.com/PaddlePaddle/Paddle-Lite.git
或者
git clone git@github.com:PaddlePaddle/Paddle-Lite.git
```
clone完毕后，在当前路径下可以看到保存源码的Paddle-Lite目录。

## 创建Docker容器

在base_path目录，执行如下代码创建Docker容器并进入容器

```sh
 docker run -it --name paddlelite_docker -v $PWD/Paddle-Lite:/Paddle-Lite --net=host paddlepaddle/paddle-lite 
 /bin/bash
```
我们将容器命名为paddlelite_docker，将当前目录下的Paddle-Lite挂在到容器的/Paddle-Lite目录，执行上述命令自动进入容器中。


注意：下次进入容器可以直接运行如下命令
```sh
docker start paddlelite_docker
docker attach paddlelite_docker
```

## 编译Lite
在Docker容器中，```cd /Paddle-Lite```进入Paddle-Lite目录，使用build.sh脚本编译

**注意，执行脚本需要在 Paddle-Lite 根目录！！！**

- 编译tiny publish so lib
    ```bash
    ./lite/tools/build.sh --arm_os=android --arm_abi=armv8 --arm_lang=gcc --android_stl=c++_static tiny_publish
    ```
- 编译full publish so lib
    ```
    ./lite/tools/build.sh --arm_os=android --arm_abi=armv8 --arm_lang=gcc --android_stl=c++_static full_publish
    ```

- 编译脚本 `./lite/tools/build.sh` 参数说明

  - `--arm_os` ：选择安装平台，可选```android```
  - `--arm_abi` ：选择编译的arm版本，可选```armv8```、```armv7```
  - `--arm_lang` ：选择编译器，可选```gcc```、```clang```，建议使用```gcc```
  - `--android_stl` ：可选```c++_static```(静态链接STL）, `c++_shared`(动态链接STL)
  - target：可选```tiny_publish```(mobile 部署库)、```full_publish```(非mobile 全量库)、```test```(单元测试)
    - `tiny_publish` ：mobile 部署库，编译部署必须最小集合
    - `full_publish` ：编译适用于所有平台的部署库
    - `test`：单元测试（开发用）

编译最终产物位于 `build.lite.xxx.xxx.xxx` 下的 `inference_lite_lib.xxx.xxx` ，比如 android 下 armv7 的产物位于
![](https://user-images.githubusercontent.com/328693/63631174-5c53e580-c656-11e9-8726-d8cf7500a7f2.png)

相应的内容（可能）如下

![](https://user-images.githubusercontent.com/328693/63631178-65dd4d80-c656-11e9-804e-c091963f6dc0.png)

## 补充说明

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

* 当您需要删除不需要的Docker容器，可以通过：

  ```shell
  docker rm name_of_container
  ```

  删除已经停止的Docker容器