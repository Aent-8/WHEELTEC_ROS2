# ROS2 orb_slam2ros 视觉建图功能使用

# 1. 功能介绍

本文档主要用于介绍orb_slam2_ros功能使用方式，该功能可以实现纯视觉的3D稠密点云建图、3D稀疏点云建图以及使用octomap将3D稠密点云转换为2D栅格地图。

在使用该功能之前需要注意，每个相机的内参矩阵并不一定完全相同，为了更好的建图效果，大家在使用相机之前需要做一次相机内参的标定。

在进行源码移植编译过程中需要注意的是编译此功能包过程中需要的运行内存大约在13G左右，需要大家在编译之前增加交换空间来完成编译。

关于适配orb_slam2_ros功能，我们目前只适配了RGBD相机的稠密点云建图，其他单目、或者双目相机可以自己尝试适配使用。

# 2. orb_slam2_ros 的使用

① 运行orb_slam2ros功能

ssh 登录到小车终端，运行 orb_slam2_ros 中的启动文件，并启动小车的底层节点以及键盘控制节点：

```txt
ros2 launch orb_slam2_ros orb_slam2_Astra_rgbd_launch.py  
ros2 run wheeltec_robot_keyboard wheeltec_keyboard
```

在虚拟机终端中运行 rviz2 可以订阅相关话题查看可视化数据，或者直接打开配置好的 rviz 配置文件进行查看：

```txt
rviz2
```

rviz2配置文件路径：orb_slam2_ros-ros2/orb_config.rviz

注意：在 rviz 图传过程中，对主控的 CPU 负担比较重，如果希望有一个好的建图效果，可以在小车跑完一圈后再开启 rviz 查看效果。

注意：纯视觉建图在建图过程中，为了保证建图效果，请确保相机的视角与被扫描的物体垂直；并且确保相机与墙体的距离在深度相机扫描的范围之内。

![](images/68b308dd2f0ec923eb130ccc82e53d6bc411a11e0cdc76fa34bfac4473711b62.jpg)  
图3-1-1 建图过程中小车运动示意图

# ② orb_slam2_ros 输出话题及其可视化

表 3-1 orb_slam2_ros 输出话题描述  

<table><tr><td>话题名称</td><td>描述</td></tr><tr><td>/RGBD debug_image</td><td>提取orb特征点图像话题</td></tr><tr><td>/RGBD/cloud_points</td><td>输出稠密点云话题</td></tr><tr><td>/RGBD/map_points</td><td>输出稀疏点云话题</td></tr><tr><td>/RGBD/pose</td><td>视觉位姿估计输出话题</td></tr></table>

表 3-2 octomap 输出话题描述  

<table><tr><td>话题名称</td><td>描述</td></tr><tr><td>/ octomap_point_cloudcenters</td><td>octomap 输出点云话题</td></tr><tr><td>/ occupied_cells.visit_array</td><td>octomap 输出体素模型话题</td></tr><tr><td>/projected_map</td><td>输出二维栅格地图话题</td></tr></table>

以下是视觉建图效果的展示：

![](images/d9e6b2c813b9945cd4d88bcd057fc96cb18d47335a01883c3404ea728881fccc.jpg)  
图3-1-2orb_slam2_ros输出稠密点云

![](images/a3290577698b0741d67c1528bb67db1f8478869f8e4aa97f9aca48a7ac397b4c.jpg)  
图3-1-3orb_slam2_ros输出稀疏点云

![](images/56c06e06b628163160646b004ebf6c174c99eaad1e98055d78291916f2eb3d50.jpg)  
图3-1-4 octomap输出体素点云模型

![](images/5d06e7ad706c20250f397b080c1a1013984536ee0ba15af75508c9aca7bb338b.jpg)  
图3-1-5 octomap输出二维栅格地图