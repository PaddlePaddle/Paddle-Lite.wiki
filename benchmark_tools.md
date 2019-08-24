# Benchmark 测试方法

## 1. benchmark_bin

测试Lite的性能，我们首先需要编译或者下载编译好的benchmark_bin可执行文件。

### 下载benchmark_bin

您可以[下载](https://paddle-inference-dist.bj.bcebos.com/benchmark_bin_v8)已经编译好的benchmark_bin
```sh
wget https://paddle-inference-dist.bj.bcebos.com/benchmark_bin_v8
```

### 编译benchmark_bin

您也可以手动编译benchmark_bin

1. 按照[源码编译](./use_docker_install.md)配置Lite的docker编译环境，进入docker容器

2. 在docker容器中，检查当前路径是Paddle-Lite根目录，使用ci_build.sh脚本编译benchmark_bin

    * 编译ARM-V8 benchmark_bin
    ```shell
    ./lite/tools/ci_build.sh  --arm_os="android" --arm_abi="armv8" --arm_lang="gcc "  build_arm
    ```
    编译完成后，有```/paddlelite/build.lite.android.armv8.gcc/lite/api/benchmark_bin```

    * 编译ARM-V7 benchmark_bin
    ```shell
    ./lite/tools/ci_build.sh  --arm_os="android" --arm_abi="armv7" --arm_lang="gcc "  build_arm
    ```
    编译完成后，有```/paddlelite/build.lite.android.armv7.gcc/lite/api/benchmark_bin```


## 2. 模型

Lite提供常见模型用于benchmark测试，可以直接[下载](https://paddle-inference-dist.bj.bcebos.com/lite_benchmark%2Fbenchmark_models.tar.gz)并解压到本地
```
wget https://paddle-inference-dist.bj.bcebos.com/lite_benchmark%2Fbenchmark_models.tar.gz
```

## 3. 测试

1. 将手机连接电脑，确保处于调试状态
2. 使用```/paddlelite/lite/tools/benchmark.sh```脚本执行测试
  * 需要设置ARMV7或者ARMV8版本benchmark_bin的完整路径、测试模型的目录
  * 比如，benchmark.sh、benchmark_bin和模型文件（benchmark_models）在相同路径下，执行
    ```
    sh benchmark.sh ./benchmark_bin ./benchmark_models
    ```
3. 测试结束后在当前目录的result.txt可以看到结果数据

## 4. 具体示例