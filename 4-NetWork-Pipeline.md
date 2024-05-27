# 1. Register
注册构成网络的各个模块：
**Preencoder**、**Backbone**、**Neck**、**Head**、**Backdecoder**
（1）每个模块单独形成一个文件夹时需要将函数init至对外可见，（2）并将将各文件夹模块init至对外可见

# 2. 配置文件

# 3. 调试代码
（1）CUDA报错，显示数组越界，但是无法准确定位时： \
    解决方案：设置CUDA同步执行，`export CUDA_LAUNCH_BLOCKING=1`；\
    原因：cuda在运行过程中为加速运算，一般是异步执行，即该值设置为0，导致报错时无法定位到准确的错误位置。

