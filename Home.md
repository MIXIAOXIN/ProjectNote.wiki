点云处理基本环境配置
基础库：
* cmake \
    `sudo apt install cmake` \
    `sudo apt-get install build-essential`

* pcl \
    `sudo apt install libpcl-dev`
* opencv \
    `sudo apt update`\
    `sudo apt install libopencv-dev python3-opencv`
    `sudo ln -s /usr/include/opencv4/opencv2 /usr/include/.`
* boost （安装pcl后已有）
* gdal （安装pcl后已有）
* json \
    `sudo apt-get install libjsoncpp-dev` \
    `sudo ln -s /usr/include/jsoncpp/json/ /usr/include/json`
* dxf \
    `sudo apt-get install libdxflib-dev`
* shapelib （克隆github仓库后编译） \
    `git clone https://github.com/OSGeo/shapelib.git ` \
    `cmake .`  \
    `make` \
    `make install`
* libLas （go to the libLas github）
    `git clone https://github.com/libLas/libLas.git ` \
    follow the instructions on the home page: https://liblas.org/compilation.html#using-unix-makefiles-on-linux

* CGAL \
    `sudo apt-get install libcgal-dev`

