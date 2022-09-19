# Pipeline

# 1st stage

# 2nd stage
基于region proposal network提取出的proposals，进一步优化proposal的几何位置参数和物体类别。

## RoI box feature extractor
### 第一步：RoI Align
根据输入的feature map和proposals提取RoI特征，并进行RoI align，RoI Align的目的是将尺寸各异的RoI对齐到尺寸一致，以输入给后续的回归网络和分类网络。
需要指定输出RoI的尺寸、scales和sampling ratio。

### 第二步：特征提取
对aligned RoI卷积提取特征，卷积的层数由配置参数指定。

### 第三步：全连接Fully connected layer
将2维卷积后的结果通过全连接层输出为指定维度。



## RoI box predictor



