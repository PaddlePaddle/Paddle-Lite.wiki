# Benchmark 测试方法

您可以选择“一键Benchmark”快速测试Lite性能，也可以按照“逐步测试说明”灵活测试Lite性能。

## 1. 一键Benchmark
* 将测试手机连接电脑，确保手机打开调试和文件传输
* 下载run_benchmark.sh
    ```sh
    wget https://paddle-inference-dist.bj.bcebos.com/LiteOptimizedModel/run_benchmark.sh
    ```
* 执行run_benchmark.sh
    ```sh
    sh run_benchmark.sh
    ```
* 测试需要一定时间，测试完毕后，可以在电脑当前目录的result.txt文件查看测试结果

## 2. 逐步测试说明

### 2.1. benchmark_bin

测试Lite的性能，首先需要准备benchmark_bin可执行文件

#### 2.1.1. 下载benchmark_bin

您可以[下载](https://paddle-inference-dist.bj.bcebos.com/benchmark_bin_v8)已经编译好的benchmark_bin
```sh
wget https://paddle-inference-dist.bj.bcebos.com/benchmark_bin_v8
```
下载完成，本地有benchmark_bin_v8可执行文件

#### 2.1.2. 编译benchmark_bin

您也可以手动编译benchmark_bin
* 按照[源码编译](./use_docker_install.md)配置Lite的docker编译环境，进入docker容器
* 在docker容器中，检查当前路径是Paddle-Lite根目录，使用ci_build.sh脚本编译benchmark_bin

    **编译ARM-V8 benchmark_bin**
    ```shell
    ./lite/tools/ci_build.sh  --arm_os="android" --arm_abi="armv8" --arm_lang="gcc "  build_arm
    ```
    编译完成后，有```/paddlelite/build.lite.android.armv8.gcc/lite/api/benchmark_bin```

    **编译ARM-V7 benchmark_bin**
    ```shell
    ./lite/tools/ci_build.sh  --arm_os="android" --arm_abi="armv7" --arm_lang="gcc "  build_arm
    ```
    编译完成后，有```/paddlelite/build.lite.android.armv7.gcc/lite/api/benchmark_bin```


### 2.2. 模型

Lite提供多个常见模型用于benchmark测试，您可以[下载](https://paddle-inference-dist.bj.bcebos.com/LiteOptimizedModel/benchmark_models.tar.gz)并解压
  * 下载

    下载benchmark_models.tar.gz模型文件到本地，包括mobilenetv1、mobilenetv2、shufflenetv2、squeezenet_v1.1和mnasnet。
    ```sh
    wget https://paddle-inference-dist.bj.bcebos.com/LiteOptimizedModel/benchmark_models.tar.gz
    ```
  * 解压
    解压benchmark_models.tar.gz文件到benchmark_models文件
    ```sh
    tar zxvf benchmark_models.tar.gz
    ```
您也可以选择单独下载模型测试

| 说明         | 链接 |
| ------------------- | ------------------------------------------------------------ |
| MobilenetV1 | [下载](https://paddle-inference-dist.bj.bcebos.com/LiteOptimizedModel/mobilenetv1.tar.gz) |
| MobilenetV2 | [下载](https://paddle-inference-dist.bj.bcebos.com/LiteOptimizedModel/mobilenetv2.tar.gz) |
| ShufflenetV2 | [下载](https://paddle-inference-dist.bj.bcebos.com/LiteOptimizedModel/shufflenetv2.tar.gz) |
| Squeezenet_V1.1 | [下载](https://paddle-inference-dist.bj.bcebos.com/LiteOptimizedModel/squeezenet_v1.1.tar.gz)|
| Mnasnet | [下载](https://paddle-inference-dist.bj.bcebos.com/LiteOptimizedModel/mnasnet.tar.gz) |


### 2.3. 测试
* 将测试手机连接电脑，检查手机打开调试和文件传输
* 使用```/PaddleLite/lite/tools/benchmark.sh```脚本执行测试
    * 考虑到使用docker编译Lite，可以将benchmark.sh拷贝到docker外的目录
    * 执行benchmark.sh脚本，需要设置ARMV7或者ARMV8版本benchmark_bin的完整路径、测试模型文件的路径，该模型文件里面包含多个模型，可以一次性测试得到结果
    * 比如，benchmark.sh、可执行文件（benchmark_bin_v8）和模型文件（benchmark_models）在相同路径下，执行如下命令开始测试
    ```
    sh benchmark.sh ./benchmark_bin_v8 ./benchmark_models
    ```
* 测试完毕，在当前目录的result.txt可以查看测试数据

## 3. 完整实例

* 将测试手机连接电脑，确保手机打开调试和文件传输，执行```adb devices```，可以看到
![phone_list](./images/phone_list.png)

* 下载run_benchmark.sh
    打开终端，执行如下命令
    ```sh
    wget https://paddle-inference-dist.bj.bcebos.com/LiteOptimizedModel/run_benchmark.sh
    ```
    下载到run_benchmark.sh脚本
    ![phone_list](./images/run_benchmark.png)

* 执行run_benchmark.sh
    执行如下命令，会下载模型文件（benchmark_models）和可执行文件（benchmark_bin_v8），然后测试所有模型在1、2和4线程的执行速度。
    ```sh
    sh run_benchmark.sh
    ```

* 测试需要一定时间，测试完毕后，可以在电脑当前目录的result.txt文件查看测试结果。下面是在华为Mate10（麒麟910 CPU）上的测试结果
<img src="./images/benchmark_result.png" width = 50% height = 50%  align=center>
