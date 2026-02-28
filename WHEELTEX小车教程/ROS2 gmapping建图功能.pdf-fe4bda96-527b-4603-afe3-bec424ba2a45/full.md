# ROS2 gmapping 建图功能使用与讲解

# 1.功能简介

Gmapping建图算法是一个基于2D激光雷达使用RBPF算法完成二维栅格地图构建的SLAM算法

优点：可以实时构建室内环境地图，在小场景中计算量少，且地图精度较高，对激光雷达扫描频率要求较低

缺点：随着环境的增大，构建地图所需的内存和计算量就会变得巨大，所以gmapping不适合大场景构图，并且因为严重依赖里程计，不适应不平坦的环境

slamgapping 软件包包含用于 OpenSlam 的 Gmapping 的 ROS 包装器, 它提供了基于激光的 SLAM (同时定位和映射), 作为 slam_gmapping 的 ROS 节点

# 2.使用方法

在进行 SSH 远程登录后的终端运行 Gmapping 建图功能对应的启动文件（SSH 远程登录操作请查看 ROS2 小车上手操作文档或功能演示视频）

![](images/c5bf85d420d19c7861f999faf235c68162de696639be97b674d141ad46979dd7.jpg)  
图1运行gmapping建图功能

在虚拟机终端开启rviz可视化工具查看建图效果

rviz2

![](images/dfdb0c7a76e2e12bd47e526d03ad7926b7cf318ed167c310939c0e50c0f70276.jpg)  
图2运行rviz可视化工具

添加 tf、model、scan、map 等，成功运行后 rviz 可视化界面如下图

![](images/43f7cd923bd09eca6a0a2bc0a9a4373b84f4882b1d7b8a137589a80763075eba.jpg)  
图3rviz显示效果

可以使用键盘控制/蓝牙控制/航模控制/USB 手柄控制小车运动完成建图

（小车的运动控制方式请查看其他相关的ROS2功能视频）

如果 rviz 没有显示模型，需要检查 RobotModel 中的 Description 有没有选中话题，话题为/robot_description。

![](images/9fff105b26d56304fc6a9a07681564c52de85b5b6cf69494cf5a05bc812e1fbf.jpg)

# 3.注意事项

建图后如想用所建地图进行导航，需要进行保存地图操作，同样需要在进行 SSH 后的终端运行对应命令行

```txt
ros2 launch wheeltec_nav2 save_map. launch.py
```

![](images/1ed4dc768d658bedbc106954a1d1986c73a77004ea4f6e5f2f4e78d3c2fb7346.jpg)  
图4运行保存地图文件命令行

成功保存地图后，终端会有对应的提示信息，提示我们地图文件已经保存到对应的路径下

![](images/9a47cfaddd693af23ef5074627aa03d61c1a51c70ed8c2696e774f0d6d722421.jpg)  
图5 保存地图成功的终端显示

此时可以在~/wheeltec_ros2/src/wheeltec_robot_nav2/map 目录下看到地图文件 WHEELTEC.pgm 和 WHEELTEC.yaml，双击可查看地图图像。

Map Server 是用于处理堆栈的地图加载请求并托管地图主题的服务器，同时它也是一个地图保存服务器，根据服务请求保存地图。存在一个类似于 ROS 1 的地图保护程序 CLI，用于单个地图保存。

若想指定地图保存路径，也可以使用以下指令

```txt
ros2 run nav2_map_server map savercli -f <map_dir>/<map_name>
```

# 4.功能讲解

Gmapping 建图功能的启动，包括启动底盘与雷达等硬件配件与启动 gmapping 建图相关节点，gmapping 建图相关节点位于工作空间中 wheeltec_robot_slam 下的 slam_gmapping 功能包中，其中的 slam_gmapping.cpp 为主要节点所在文件，该节点订阅雷达扫描话题，通过回调函数进行数据处理，涉及几个数据处理的子函数，最终将雷达扫描结果转化为地图信息，输出对应的栅格地图并发布地图话题

![](images/c6cbf8b8eab5f487f78fe7e4362d765be801a888ae7fa04237e7f7e68b43ef98.jpg)  
图6 gmapping建图算法详解

![](images/fd5f7ca54e4b8bc0c432d5a3d9914ed5d2fa68361a95e512c2a8ac2e99ebad85.jpg)  
图7 gmapping建图功能对应的rqt_graph

![](images/b0b3ea03e11c78c8f7a7e1b9d8fb540a19982c509ca0210aa118b8e1f00f8242.jpg)  
图8 gmapping建图功能对应的tf图