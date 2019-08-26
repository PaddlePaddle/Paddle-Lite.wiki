<!--ts-->
   * [Benchmark 测试方法](#benchmark-测试方法)
      * [1. 一键Benchmark](#1-一键benchmark)
      * [2. 逐步测试说明](#2-逐步测试说明)
         * [1. benchmark可执行文件](#1-benchmark可执行文件)
         * [2. 下载模型](#2-下载模型)
         * [3. benchmark.sh 脚本](#3-benchmarksh-脚本)
         * [4. 测试](#4-测试)
      * [3. 完整实例](#3-完整实例)

<!-- Added by: yanchunwei, at: Sun Aug 25 23:35:28 CST 2019 -->

<!--te-->

# Benchmark 测试方法

Benchmark的测试过程需要安装[adb](https://developer.android.com/studio/command-line/adb)。

可以选择“一键Benchmark”快速测试Lite性能，也可以按照“逐步测试说明”灵活测试Lite性能。

## 一. 一键Benchmark

**检查手机连接**

安卓手机以开发者模式连接到电脑，输入``adb devices``命令可以查看当前连接到的设备

![image-1](https://user-images.githubusercontent.com/52520497/63687477-5bc67500-c837-11e9-919d-0f667cdc5e81.png)

**下载 `run_benchmark.sh` 脚本**

```bash
wget https://paddle-inference-dist.bj.bcebos.com/PaddleLite/run_benchmark.sh
```

**执行 `run_benchmark.sh` 脚本**

```sh
sh run_benchmark.sh
```

`run_benchmark` 执行过程会自动下载测试模型 `benchmark_models`、可执行文件 `benchmark_bin_v7`和`benchmark_bin_v8` 到本地，自动下载并执行测试脚本 `benchmark.sh`。

`benchmark.sh` 执行过程会通过`adb` 将文件上传到手机并测试，测试结束后测试结果保存在当前目录的 `result_armv7.txt` 和`result_armv8.txt`，测试结束截图如下。

![image-2](https://user-images.githubusercontent.com/52520497/63687628-a7791e80-c837-11e9-8bea-d28e02308d08.png)


## 二. 逐步测试说明

### 1. benchmark可执行文件

通过在Android手机上运行benchmark_bin文件可以测试PaddleLite的性能。benchmark_bin文件可以直接下载，也可以编译Lite源码得到。

1. 下载 [benchmark_bin_v7](https://paddle-inference-dist.bj.bcebos.com/PaddleLite/benchmark_bin_v7) 和[benchmark_bin_v8](https://paddle-inference-dist.bj.bcebos.com/PaddleLite/benchmark_bin_v8)可执行文件

```sh
wget https://paddle-inference-dist.bj.bcebos.com/PaddleLite/benchmark_bin_v7
wget https://paddle-inference-dist.bj.bcebos.com/PaddleLite/benchmark_bin_v8
```

2. 由源码编译出 `benchmark_bin` 文件

    按照“[源码编译](./source_compile)”配置Lite的编译环境

    下载源码后进入Paddle-Lite根目录，使用ci_build.sh脚本编译出 ` benchmark_bin` 

    **编译ARM-V7 benchmark_bin**
    ```bash
    ./lite/tools/ci_build.sh  --arm_os="android" --arm_abi="armv7" --arm_lang="gcc "  build_arm
    ```

    编译完成后，有```/paddlelite/build.lite.android.armv7.gcc/lite/api/benchmark_bin```

    **编译ARM-V8 benchmark_bin**
    ```shell
    ./lite/tools/ci_build.sh  --arm_os="android" --arm_abi="armv8" --arm_lang="gcc "  build_arm
    ```
    编译完成后，有```/paddlelite/build.lite.android.armv7.gcc/lite/api/benchmark_bin```
    

### 2. 下载模型

PaddleLite提供多个[常见模型](https://paddle-inference-dist.bj.bcebos.com/PaddleLite/benchmark_models.tar.gz)用于benchmark测试，包括mobilenetv1、mobilenetv2、shufflenetv2、squeezenet_v1.1和mnasnet。可以下载并解压到本地。

下载所有model并解压

```bash
wget https://paddle-inference-dist.bj.bcebos.com/PaddleLite/benchmark_models.tar.gz
tar zxvf benchmark_models.tar.gz
```

下载单个模型直接测试（模型需要放入当前路径的 `benchmark_models` 文件夹）

| 说明            | 链接                                                         |
| --------------- | ------------------------------------------------------------ |
| MobilenetV1     | [下载](https://paddle-inference-dist.bj.bcebos.com/LiteOptimizedModel/mobilenetv1.tar.gz) |
| MobilenetV2     | [下载](https://paddle-inference-dist.bj.bcebos.com/LiteOptimizedModel/mobilenetv2.tar.gz) |
| ShufflenetV2    | [下载](https://paddle-inference-dist.bj.bcebos.com/LiteOptimizedModel/shufflenetv2.tar.gz) |
| Squeezenet_V1.1 | [下载](https://paddle-inference-dist.bj.bcebos.com/LiteOptimizedModel/squeezenet_v1.1.tar.gz) |
| Mnasnet         | [下载](https://paddle-inference-dist.bj.bcebos.com/LiteOptimizedModel/mnasnet.tar.gz) |

### 3. benchmark.sh 脚本

benchmark测试的执行脚本`benchmark.sh` 位于源码中的`/PaddleLite/lite/tools/benchmark.sh`位置，测试时需要将`benchmark.sh`、 `benchmark_bin` 、 `benchmark_models` 文件复制到同一目录下。

### 4. 测试

1. 手机以开发者模式连接电脑（电脑需要提前安装[adb](https://developer.android.com/studio/command-line/adb)）

2. 从终端进入benchmark.sh、可执行文件（benchmark_bin_v8）和模型文件（benchmark_models）所在文件夹

3. 运行 benchmark.sh 脚本执行测试
```bash
sh benchmark.sh ./benchmark_bin_v7 ./benchmark_models result_armv7.txt
```
测试结束后，结果保存在当前目录下的result_armv7.txt文件中

```bash
sh benchmark.sh ./benchmark_bin_v8 ./benchmark_models result_armv8.txt
```
测试结束后，结果保存在当前目录下的result_armv8.txt文件中

## 三. 完整实例 

**连接手机**

将测试手机连接电脑，确保手机打开调试模式和文件传输，执行```adb devices```，可以看到连接的设备

![image-1](https://user-images.githubusercontent.com/45189361/63652069-beb00180-c78e-11e9-9391-8ce71c2f2ee8.png)

**下载run_benchmark.sh**

打开终端，执行如下命令

```sh
wget https://paddle-inference-dist.bj.bcebos.com/LiteOptimizedModel/run_benchmark.sh
```

下载run_benchmark.sh脚本

![image-4](https://user-images.githubusercontent.com/45189361/63652074-d9827600-c78e-11e9-9ea7-35408721cb26.png)

**执行run_benchmark.sh**

执行如下命令，会自动下载模型文件（benchmark_models）和可执行文件（benchmark_bin_v8），然后测试所有模型在1、2和4线程的执行速度。

```sh
sh run_benchmark.sh
```

**查看测试结果**

测试需要一定时间，测试完毕后，可以在当前目录的result.txt文件查看到测试结果。

![image-5](https://user-images.githubusercontent.com/45189361/63652075-dbe4d000-c78e-11e9-9cd5-30f1ea48ea02.png)

下面是在华为Mate10（麒麟910 CPU）上的测试结果 

![image-6](https://user-images.githubusercontent.com/45189361/63652076-e010ed80-c78e-11e9-9c22-ddf6b4cf630e.png)
