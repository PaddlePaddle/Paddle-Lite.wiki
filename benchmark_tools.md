<!--ts-->
   * [Benchmark 准备](#benchmark准备)
      * [1. 一键Benchmark](#一-一键benchmark)
      * [2. 逐步Benchmark](#二-逐步Benchmark)
         * [1. benchmark可执行文件](#1-benchmark可执行文件)
         * [2. 下载模型](#2-下载模型)
         * [3. benchmark.sh 脚本](#3-benchmarksh-脚本)
         * [4. 测试](#4-测试)
      * [3. 完整实例](#3-完整实例)
<!--te-->

# Benchmark准备

本文将会介绍，在Ubuntu:16.04交叉编译环境下，用安卓手机在终端测试Paddle-Lite的性能。

执行以下命令，安装[adb](https://developer.android.com/studio/command-line/adb)等软件

```shell
sudo apt update
sudo apt install -y wget adb
```

下面将会介绍**一键Benchmark**，以及将其拆解后的**逐步benchmark**。

## 一. 一键Benchmark

**1.检查手机连接**

安卓手机USB连上电脑，打开设置 -> 开启开发者模式 -> 开启USB调试。在电脑终端输入`adb devices`命令，查看当前连接到的设备，如：

```shell
$ adb devices
List of devices attached
712QSDSEMMS7C   device
```

**2. 一键benchmark**

下载一键benchmark脚本`run_benchmark.sh`，并执行该脚本：

```shell
wget -c https://paddle-inference-dist.bj.bcebos.com/PaddleLite/run_benchmark.sh
sh run_benchmark.sh
```

该脚本会：

1. 下载模型，并上传手机：包含mobilenetv1/v2、shufflenetv2、squeezenetv1.1、mnasnet；
2. 下载pre-built android-armv7和android-armv8的可执行文件，并上传手机：`benchmark_bin_v7`和`benchmark_bin_v8`；
3. 执行一键测试脚本`benchmark.sh`（多台手机连接USB，请在`benchmark.sh`脚本中对`adb`命令后加上测试手机的`serial number`）；
4. 从手机下载benchmark结果`result_armv7.txt`和`result_armv8.txt`，到当前目录。

## 二. 逐步Benchmark

### 1. benchmark可执行文件

通过在Android手机上运行benchmark_bin文件可以测试PaddleLite的性能。benchmark_bin文件可以直接下载，也可以编译Lite源码得到。

**下载benchmark_bin可执行文件**

```shell
# Download benchmark_bin for android-armv7
wget -c https://paddle-inference-dist.bj.bcebos.com/PaddleLite/benchmark_bin_v7

# Download benchmark_bin for android-armv8
wget -c https://paddle-inference-dist.bj.bcebos.com/PaddleLite/benchmark_bin_v8
```

**由源码编译出 `benchmark_bin` 文件**

按照“[源码编译](./source_compile)”配置Lite的编译环境

下载源码后进入Paddle-Lite根目录，使用ci_build.sh脚本编译出 ` benchmark_bin` 

*编译ARM-V7 benchmark_bin*

```shell
###########################################
# Build benchmark_bin for android-armv7   #
###########################################
./lite/tools/ci_build.sh  \
  --arm_os="android" \
  --arm_abi="armv7" \
  --arm_lang="gcc " \
  build_arm

# build result see: <paddle-lite-repo>/build.lite.android.armv7.gcc/lite/api/benchmark_bin

###########################################
# Build benchmark_bin for android-armv8   #
###########################################
./lite/tools/ci_build.sh  \
  --arm_os="android" \
  --arm_abi="armv8" \
  --arm_lang="gcc "  \
  build_arm

# build result see: <paddle-lite-repo>/build.lite.android.armv8.gcc/lite/api/benchmark_bin
```

> **注意**：为了避免在docker内部访问不到手机的问题，建议编译得到benchmark_bin后退出到docker外面，并且将benchmark_bin文件拷贝到一个临时目录。然后在该临时目录下，按照下面步骤下载模型、拷贝脚本、测试。

### 2. 下载模型

PaddleLite提供多个[常见模型](https://paddle-inference-dist.bj.bcebos.com/PaddleLite/benchmark_models.tar.gz)用于benchmark测试，包括mobilenetv1、mobilenetv2、shufflenetv2、squeezenet_v1.1和mnasnet。上述模型都已经使用`model_optimize_tool`进行转化，而且Lite移动端只支持加载转化后的模型。如果需要测试其他模型，请先参考[模型转化方法](./model_optimize_tool)。

**下载所有model并解压**

```bash
wget https://paddle-inference-dist.bj.bcebos.com/PaddleLite/benchmark_models.tar.gz
tar zxvf benchmark_models.tar.gz
```

**下载单个模型直接测试**

| 说明            | 链接                                                         |
| --------------- | ------------------------------------------------------------ |
| MobilenetV1     | [下载](https://paddle-inference-dist.bj.bcebos.com/PaddleLite/mobilenet_v1.tar.gz) |
| MobilenetV2     | [下载](https://paddle-inference-dist.bj.bcebos.com/PaddleLite/mobilenet_v2.tar.gz) |
| ShufflenetV2    | [下载](https://paddle-inference-dist.bj.bcebos.com/PaddleLite/shufflenet_v2.tar.gz) |
| Squeezenet_V1.1 | [下载](https://paddle-inference-dist.bj.bcebos.com/PaddleLite/squeezenet_v11.tar.gz) |
| Mnasnet         | [下载](https://paddle-inference-dist.bj.bcebos.com/PaddleLite/mnasnet.tar.gz) |

>测试的时候，模型需要放入当前路径的 `benchmark_models` 文件夹

### 3. benchmark.sh 脚本

benchmark测试的执行脚本`benchmark.sh` 位于源码中的`/PaddleLite/lite/tools/benchmark.sh`位置，测试时需要将`benchmark.sh`、 `benchmark_bin` 、 `benchmark_models` 文件复制到同一目录下。

### 4. 测试

手机以开发者模式连接电脑（电脑需要提前安装[adb](https://developer.android.com/studio/command-line/adb)）。

从终端进入benchmark.sh、可执行文件（benchmark_bin_v7、benchmark_bin_v8）和模型文件（benchmark_models）所在文件夹。

运行 benchmark.sh 脚本执行测试

```bash
sh benchmark.sh ./benchmark_bin_v7 ./benchmark_models result_armv7.txt
```
测试结束后，结果保存在当前目录下的result_armv7.txt文件中。

```bash
sh benchmark.sh ./benchmark_bin_v8 ./benchmark_models result_armv8.txt
```
测试结束后，结果保存在当前目录下的result_armv8.txt文件中。

## 三. 完整实例 

**连接手机**

将测试手机连接电脑，确保手机打开调试模式和文件传输。打开终端，执行```adb devices```，可以看到连接的设备。

![image-1](https://user-images.githubusercontent.com/52520497/63687477-5bc67500-c837-11e9-919d-0f667cdc5e81.png)

**下载run_benchmark.sh**

执行如下命令

```sh
wget https://paddle-inference-dist.bj.bcebos.com/PaddleLite/run_benchmark.sh
```

![image](https://user-images.githubusercontent.com/52520497/63691998-48210b80-c843-11e9-906a-ab64abea8bd5.png)

**执行run_benchmark.sh**

执行如下命令，会自动下载模型文件（benchmark_models）、可执行文件（benchmark_bin_v7、benchmark_bin_v8）和benchmark.sh，然后测试所有模型在1、2和4线程的执行速度。

```sh
sh run_benchmark.sh
```

**查看测试结果**

测试需要一定时间，测试完毕后，可以在当前目录的result_armv7.txt和result_armv8.txt文件查看到测试结果。

ARM-V7的测试结果 

```shell
run benchmark armv7
--------------------------------------
PaddleLite Benchmark
Threads=1 Warmup=10 Repeats=30
-- mnasnet               avg = 159.8427 ms
-- mobilenet_v1          avg = 235.0072 ms
-- mobilenet_v2          avg = 173.0387 ms
-- shufflenet_v2         avg = 76.0040 ms
-- squeezenet_v11        avg = 164.2957 ms

Threads=2 Warmup=10 Repeats=30
-- mnasnet               avg = 83.1287 ms
-- mobilenet_v1          avg = 121.6029 ms
-- mobilenet_v2          avg = 86.6175 ms
-- shufflenet_v2         avg = 41.5761 ms
-- squeezenet_v11        avg = 87.8678 ms

Threads=4 Warmup=10 Repeats=30
-- mnasnet               avg = 73.3880 ms
-- mobilenet_v1          avg = 119.0739 ms
-- mobilenet_v2          avg = 85.3050 ms
-- shufflenet_v2         avg = 38.0762 ms
-- squeezenet_v11        avg = 64.2201 ms
--------------------------------------
```

ARM-V8的测试结果 

```shell
run benchmark armv8
--------------------------------------
PaddleLite Benchmark
Threads=1 Warmup=10 Repeats=30
-- mnasnet               avg = 165.3073 ms
-- mobilenet_v1          avg = 306.0188 ms
-- mobilenet_v2          avg = 195.1884 ms
-- shufflenet_v2         avg = 99.3692 ms
-- squeezenet_v11        avg = 156.6971 ms

Threads=2 Warmup=10 Repeats=30
-- mnasnet               avg = 90.2290 ms
-- mobilenet_v1          avg = 157.0007 ms
-- mobilenet_v2          avg = 118.1607 ms
-- shufflenet_v2         avg = 68.6804 ms
-- squeezenet_v11        avg = 91.3090 ms

Threads=4 Warmup=10 Repeats=30
-- mnasnet               avg = 179.9730 ms
-- mobilenet_v1          avg = 204.0684 ms
-- mobilenet_v2          avg = 181.6486 ms
-- shufflenet_v2         avg = 123.2728 ms
-- squeezenet_v11        avg = 412.9046 ms
--------------------------------------
```