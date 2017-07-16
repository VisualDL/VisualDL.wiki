# TensorBoard 调研
本文会大概分析TensorBoard现有的可视化支持，整体架构等信息。
## 可视化组件
### scalar
![scalar](https://www.tensorflow.org/images/mnist_tensorboard.png "scalar")
- 显示单个scalar的折线图，一般用于如下场景
  - 单个数值tensor的变化追踪 
  - train/test cost

### histogram 
![histogram](https://www.tensorflow.org/images/tensorboard/histogram_dashboard/1_moving_mean.png "histogram")
- tensor数值的分布，按照时间堆叠起来
- 可以用于查看模型参数训练的情况
### graph
![graph](https://www.tensorflow.org/images/graph_vis_animation.gif "graph")

- 针对DNN模型丰富的计算图分析
- name scope 折叠隐藏内部细节
- 不同颜色标记不同device上的节点

### image
图片预览功能
![image](https://i.stack.imgur.com/HTdSJ.png "image")

- 将 tensor 转化为图像预览
- 用于基于图像的模型（比如CNN）的可视化

### audio
音频预览

- 用于音频类模型，比如deep speach2
### text
文本预览

- 用于语言类模型，比如机器翻译
- 可以将丰富信息转化为文本输出

![text](https://cloud.githubusercontent.com/assets/18069263/26475951/2030a548-41f6-11e7-8898-ca7ac12aa137.png "text")

## 数据抽象及计算方法

后端代码在 https://github.com/tensorflow/tensorboard/blob/master/tensorboard/backend

`scalar, images, audio, histogram, graph, run_metadata` 各代表一种数据类型，并关联到一种解析方法。

TF通过 `tf.summary.FileWriter` 用统一的protobuf格式写入event文件，TB解析文件获得数据。

具体执行流程:

- tensorflow 的 `op.summary` 会把每个时间步的相关的summary信息增量写入到 `logdir` 下
- tensorboard 的 `backend` 会扫描 `logdir` 新增信息，解析出不同的数据类型，追加到不同的队列中
- 使用蓄水池抽样压缩需要分析的数据量
- tensorboard 将不同队列中的信息转换成JSON，提供给前台使用

其中需要注意的难点： **前台和后台都是增量更新**

## 参考文献
1. [tensorboard](https://github.com/tensorflow/tensorboard)
2. [graph visualizaton](https://www.tensorflow.org/get_started/graph_viz)
3. [histogram](https://www.tensorflow.org/get_started/tensorboard_histograms)
