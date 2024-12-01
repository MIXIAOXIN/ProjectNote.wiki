# File operation
1. rename the single filename \
`mv old_name.txt new_name.txt`

2. rename the prefix of the .txt file by batch processing \
`rename 's/old_prefix/new_predix/' *.txt`

# Docker
docker相当于一个独立的虚拟机，为代码创造一个不受底层操作系统的环境，一般又基础的image实例化container，并在container内部做一系列操作。
\
一般的仓库代码对于cuda toolkit （nvcc）或pytorch的版本有要求，则根据需要至docker hub的pytorch页面查找相应的版本
`docker pull 'image that I need'` \
一般情况下不需要下载带有特定ubuntu系统编号的image，这会带来额外的image存储开支。
\
常用的命令：\
`docker run -itd -v <absolute_path_on_host_compter>:</workspace_of_this_container> --gpus all -p <host_port>:<container_port> --ipc=host --name <your_container_name> <image_name> ` 
\
`docker ps -a #查看所有容器状态`   \
`docker exec -it <your_container_name> /bin/bash # 进入容器方式1 `  \
`ssh -p <host_port> root@<local_ip> # 进入容器方式2：根据端口` \
`docker stop <container_id> #停止container` \
`docker restart <container_id> #重新启动container`  \
`docker commit <container_name or container_id> <image_repo_name>:<image_tag> # 导出容器环境至镜像`  \
`docker save <image_id or image_repo_and_tag> -o <filename>.tar #保存image至物理机`  \
`docker load -i <filename>.tar #加载镜像至物理机` \
一般可在vs code中编辑代码。

## vs code中debug代码：
（1）配置sshserver, sshclient,openssh等； \
（2）在vs code中先通过ssh（ctrl+shift+P）连接运行中的container： `ssh -p 40001 root@127.0.0.1` \
（3）连接上ssh之后，（ctrl+shift+P）输入：python interpreter，然后选择合适的bin路径下的python.
（4）vs code中加参数调试python程序： \
* 点击左侧的debug图标，弹出launch.json文件，配置其中的configuration字段：
`"configurations": [` \
        `{` \
            `"name": "python: configs/bemapnet_nuscenes_swint.py",` \
            `"type": "python",`\
            `"request": "launch",`\
            `"python": "${command:python.interpreterPath}",`\
            `"args": [`\
                `"-d", "0",`\
                `"--eval",`\
                `"--ckpt", "assets/weights/bemapnet_nuscenes_swint_ep30_model.pth"`\
              `],      `\
            `"program": "${file}",`\
            `"console": "integratedTerminal",`\
            `"cmd":"${workspaceFolder}"`,\    # 设置调试目录为当前目录
            `"env": {"PYTHONPATH": "${workspaceFolder}/libs/"}${workspaceFolder}${env:PYTHONPATH}`\ # 设置代码运行环境
                    `]`
  运行代码时报错：无法load项目中位于其他子目录的函数
  <\br>
  原因一：子目录未加__init__.py
  <br>
  原因二：python工作路径设置错误，设置当前项目的python工作根目录，索引其他文件函数时，以该路径为根目录；设置方法,再当前终端输入以下
  `export PYTHONPATH=/current/path`
# VSCode & C++ cmake代码
（1）安装vs code中编译代码依赖的第三方库：'sudo apt-get install xxxx' \
（2）安装vs code插件： code runner、xmamke等 \
（3）点左侧工具列表中的build，在弹出的配置里选择gcc等，开始编译cmakelist.txt \
（4）针对某一个main文件，点击右上角的编译按钮。 \


# Annaconda
conda可视为管理python包的工具。

# Ubuntu 系统中安装多个CUDA及CUDNN
（1）下载需要的CUDA toolkit版本，并安装，安装的时候只选择toolkit，不选择driver；\
（2）根据CUDA Toolkit版本，下载需要的CUDNN版本（https://developer.download.nvidia.com/compute/cudnn/redist/cudnn/linux-x86_64/），然后安装；\
`tar -xvf cudnn-linux-x86_64*  # 解压` \
`cd cudnn-linux-x86_64*` \
`sudo cp include/cudnn*.h /usr/local/cuda-11.8/include` \
`sudo cp lib64/libcudnn* /usr/local/cuda-11.8/lib64`    \          
`sudo chmod a+r /usr/local/cuda-11.8/include/cudnn*.h /usr/local/cuda-11.8/lib64/libcudnn*` \
（3）设置环境变量：
`export PATH=/usr/local/cuda-11.8/bin:${PATH:+:${PATH}}` \
`export LD_LIBRARY_PATH=/usr/local/cuda-11.8/lib64:/usr/local/cuda-11.8/extras/CUPTI/lib64:${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}`  \
（4）设置CUDA路径：\
方案一： \
`sudo rm /usr/local/cuda` \ 
`sudo ln -s /usr/local/cuda-11.8 /usr/local/cuda` \
 `source ~/.bashrc # 启动环境变量`  \
方案二： \
在当前终端运行以下命令，改变当前终端的系统变量：
`export PATH="/usr/local/cuda-11.8/bin:$PATH"` \
`export LD_LIBRARY_PATH="/usr/local/cuda-11.8/lib64:$LD_LIBRARY_PATH"` \
`export LIBRARY_PATH="/usr/local/cuda-11.8/lib64:$LIBRARY_PATH" ` \
`export CUDA_HOME="/usr/local/cuda-11.8" ` \

`nvcc --version # 查看系统运行的cuda toolkit的版本`
