# 新人指南
首先请参考[安装说明](use_docker_install)，确保PaddleMobile可以正确运行。下面以MobileNetV1为例，详细说明使用方法。

## 准备模型
PaddleMobile直接支持PaddlePaddle的预训练模型，因此使用的MobileNetV1模型由以下三种方式得到：
- 从PaddlePaddle模型库中下载[MobileNetV1模型](https://github.com/PaddlePaddle/models/blob/develop/PaddleCV/image_classification/README_cn.md)
- 使用[PaddlePaddle](https://paddlepaddle.org.cn/)构建MobileNetV1网络并训练
- 使用[X2Paddle](https://github.com/PaddlePaddle/X2Paddle)对caffe或者tensorflow的MobileNetV1模型进行转换得到

MobileNetV1模型文件中，网络结构存储在__model__文件中，预训练权重分别存储在多个独立文件中，部分文件如下图所示：
![img_mobilenetv1_inference](./images/img_mobilenetv1_inference.png)

## 加载模型
加载MobileNetV1的网络结构和预训练权重
```c++
std::vector<Place> valid_places({
      Place{TARGET(kHost), PRECISION(kFloat)},
      Place{TARGET(kARM), PRECISION(kFloat)},
      Place{TARGET(kOpenCL), PRECISION(kFloat)},
  });
std::vector<Place> preferred_place({
      Place{TARGET(kARM), PRECISION(kFloat)}
  );  
DeviceInfo::Init();
DeviceInfo::Global().SetRunMode(LITE_POWER_HIGH, FLAGS_threads);
lite::Predictor predictor;
predictor.Build(model_dir, preferred_place, valid_places);

```
具体可以参考 `paddlelite/lite/api/mobilenetv1_test.cc` 。其中，model_dir是MobileNetV1模型文件的路径，preferred_place选择执行Place，valid_places是可选的Place。

## 设定输入
接下来可以设定模型的输入，得到input_tensor，此处我们设定输入值为1
```c++
auto* input_tensor = predictor.GetInput(0);
input_tensor->Resize(DDim(std::vector<DDim::value_type>({1, 3, 224, 224})));
auto* data = input_tensor->mutable_data<float>();
auto item_size = input_tensor->dims().production();
for (int i = 0; i < item_size; i++) {
  data[i] = 1;
}
```

## 执行并得到输出
最后执行并获取输出
```c++
predictor.Run()；
auto* out = predictor.GetOutput(0);
LOG(INFO) << "dims " << out->dims();
LOG(INFO) << "out data size: " << out->data_size();
```
