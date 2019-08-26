# 模型转化方法

Lite架构在预测过程中表现出来的高性能得益于其丰富的优化组件，其中包括量化、子图融合、混合调度、Kernel优选等等策略。为了使优化过程更加方便易用，我们提供了**Model Optimize Tool**来自动完成优化步骤，输出一个轻量的、最优的可执行模型。具体使用方法介绍如下：

## 准备model_optimize_tool

可以选择下载或者手动编译model_optimize_tool可执行文件。

### 下载model_optimize_tool

```sh
wget https://paddle-inference-dist.bj.bcebos.com/PaddleLite/model_optimize_tool
chmod 777 model_optimize_tool
```

### 编译model_optimize_tool

1. 参照 [编译安装](./source_compile) 进行环境配置和编译
2. 进入docker中PaddleLite根目录，```git checkout develop```切换到develop分支
2. 使用cmake构建目标，执行如下命令编译model_optimize_tool
```bash
./lite/tools/build.sh --arm_os=android --arm_abi=armv8 --arm_lang=gcc --android_stl=c++_static full_publish
```
3. 编译完成，优化工具在```Paddle-Lite/build.lite.android.armv8.gcc/lite/api/model_optimize_tool```

## 使用方法

1. 准备需要优化的模型

如果模型的权重全部保存到一个param文件中，则需要使用PaddlePaddle进行转换。

```
import paddle.fluid as fluid
import numpy as np

src_dir = ''
model_filename = '__model__'
params_filename = '__params__'
save_dir = ''
exe = fluid.Executor(fluid.CPUPlace())
[inference_program, feed_target_names, fetch_targets] = \
    fluid.io.load_inference_model(dirname=src_dir, executor=exe, model_filename=model_filename, params_filename=params_filename)

with fluid.program_guard(inference_program):
   fluid.io.save_inference_model(save_dir, feeded_var_names=feed_target_names, target_vars = fetch_targets, executor=exe)
```
安装PaddlePaddle，使用上述脚本加载模型并保存。保存模型的每个权重是单独保存成一个一个的文件，如下。

![img_mobilenetv1_inference](./images/img_mobilenetv1_inference.png)

2. 将model_optimize_tool和需要优化的模型文件push到手机端

3. 使用model_optimize_tool对模型进行优化，优化后的模型包括__model__.nb和param.nb文件。model_optimize_tool使用说明如下：
```shell
./model_optimize_tool \
    --model_dir=<you_model_dir> \
    --optimize_out_type=(protobuf|naive_buffer) \
    --optimize_out=<output_optimize_model_dir> \
    --valid_targets=(arm|opencl|x86) \
    --prefer_int8_kernel=(ture|false)
```

| 选项         | 说明 |
| ------------------- | ------------------------------------------------------------ |
| --model_dir         | 待优化的fluid模型路径。 |
| --optimize_out_type | 输出模型类型，目前支持两种类型：protobuf和naive_buffer，其中naive_buffer是一种更轻量级的序列化/反序列化实现。若您需要在mobile端执行模型预测，请将此选项设置为naive_buffer。默认为protobuf。 |
| --optimize_out      | 优化模型的输出路径。                                         |
| --valid_targets     | 指定模型可执行的backend，目前可支持x86、arm、opencl，您可以同时指定多个backend(以空格分隔)，Model Optimize Tool将会自动选择最佳方式。默认为arm。 |
| --prefer_int8_kernel | 是否启用int8量化模型，默认为false。                          |