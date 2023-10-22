# File operation
1. rename the single filename \
`mv old_name.txt new_name.txt`

2. rename the prefix of the .txt file by batch processing \
`rename 's/old_prefix/new_predix/' *.txt`

# Docker
docker相当于一个独立的虚拟机，为代码创造一个不受底层操作系统的环境，一般又基础的image实例化container，并在container内部做一系列操作。
常用的命令：\
`docker run -itd -v <absolute_path_on_host_compter>:</workspace_of_this_container> --gpus all -p <host_port>:<container_port> --ipc=host --name <your_container_name> <image_name> ` 
\
`docker ps -a #查看所有容器状态`   \
`docker exec -it <your_container_name> /bin/bash # 进入容器方式1 `  \
`ssh -p <host_port> root@<local_ip> # 进入容器方式2：根据端口` \
`_docker commit <container_name or container_id> <image_repo_name>:<image_tag> # 导出容器环境至镜像`


# Annaconda
