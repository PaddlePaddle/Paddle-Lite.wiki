# Lite 文档修复标准流程

为了持续迭代文档效果，并持续将问题和建议变成可实施的任务，现将一些流程标准化如下。

本文档是一篇 Best practice，可以根据具体执行效果不断优化。

## 描述文档问题
目前文档位于 [latest](https://paddle-lite.readthedocs.io/zh/latest/index.html)，页面不支持 comment。

如果发现有问题的文档，可以

1. 截图，在图上相应位置加问题描述问题或者建议
2. 建issue，并设置
   - title: `[dev]` 开头
   - label: `develop`, `doc`
   - milestone: 下个版本对应 milestone
   - project: `v2.x` (暂时）
3. 将 issue 链接发到 `[Lite/文档专项]` 群里
4. 相关同学可以讨论并 assign 出去

比如

https://github.com/PaddlePaddle/Paddle-Lite/issues/2999

## 修复文档
修复文档同样采用 Pull Request 的方式，在 PR 对应的描述里，需要引用修复的目标 Issue 的url。

PR 首先merge 进 `develop` 分支，如果该修复适用于之前多个版本，可以 cherry-pick 进对应的发布分支（比如 `release/v2.3`）。