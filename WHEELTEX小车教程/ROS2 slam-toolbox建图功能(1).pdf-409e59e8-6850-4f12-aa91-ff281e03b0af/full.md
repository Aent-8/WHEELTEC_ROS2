# ROS2 slam-toolbox 建图功能使用与讲解

# 1.功能简介

slam toolbox 是 2D SLAM 构建的一组工具和功能，该软件包将允许用户完全序列化要重新加载的 SLAM 映射的数据和姿态图，以继续映射，本地化，合并或进行其他操作。这个建图算法支持构建大地图。（该软件包已在 5 倍以上实时高达约 30,000 平方英尺和 3 倍实时高达约 60,000 平方英尺的地图构建方面进行了基准测试。使用的最大面积是 200,000 平方英尺。）

关于slam-toolbox算法的更多详细介绍可以在github上查找到。

![](images/87ed5889a6e83eba83099e65cea4030926d7ff1b70125fbf87d95e7881720426.jpg)

# 2. 使用方法

在进行 SSH 远程登录后的终端运行雷达跟随功能对应的启动文件

(SSH 远程登录操作请查看 ROS2 小车上手操作文档或功能演示视频)

![](images/27de3d85b40213f7572d68c09b1f76a023867d412933edd66a35ff7688d510b7.jpg)  
图1运行gmapping建图功能

在虚拟机终端开启rviz可视化工具查看建图效果

rviz2

![](images/48e21e3965172d81ffba3b39d6a2fb526d04327e8eb0f6ae1769e35268cd0f84.jpg)  
图2运行rviz可视化工具

添加tf、model、scan、map等，成功运行后rviz可视化界面如下图

![](images/34f1066755632eac6a3eb60f552ed27afc929c9e4e3fcb222348e6528b9bf937.jpg)  
图3rviz显示效果

可以使用键盘控制/蓝牙控制/航模控制/USB 手柄控制小车运动完成建图（小车的运动控制方式请查看其他相关的 ROS2 功能视频）

如果 rviz 没有显示模型，需要检查 RobotModel 中的 Description 有没有选中话题，话题为/robot_description。

![](images/a660ae34ed22cb0e088b37cda8fe7e98695c93a2b85e95a225336d730b1a74a5.jpg)

# 3.注意事项

使用 slam toolbox 建图时，系统可以调用 slam toolbox 功能包中的 rviz2 插件，实现在 rviz2 中即时保存地图。注意：只针对 slam toolbox 建图算法

在 rviz 可视化界面中进行操作，点击左上角的 Panels 添加面板，点击 Add New Panel 选项。

![](images/082c2f10cc7085f9edc8b7c42f407094642f2acd43347b7f62604ab3fc590a92.jpg)  
图4添加面板

在弹窗中选择slam_toolbox一栏下的SlamToolboxPlugin插件

![](images/0bf93c1a94cb7625036a3c9747d02d4c56e63d5fd3389e9c885c89f46d1491e6.jpg)  
图5选择SlamToolboxPlugin插件

点击ok，在rviz2中出现新的面板，界面如图所示：

![](images/896716ec0c3c819d8edf1969828e11f5e44836f94aefee89149a26465c607c22.jpg)  
图6点击SaveMap保存

点击 Save Map 即可保存 slam_toolbox 建图，运行 slam_toolbox 建图的终端提示如下：

![](images/633eb07b595892e4da506fc562c98c620d90207e7aab312fbb070c61a824582a.jpg)  
图7终端保存地图成功提示

地图保存在运行 slam_toolbox 建图算法的终端所在目录中。

![](images/4343a295d6a3cc6c35e5a0932ace41963fd8ee351d56450457559f38ee18f1d8.jpg)  
图8 地图文件会保存在slam-toolbox功能运行终端的路径下

# 4.功能讲解

slam-toolbox 建图功能的启动，包括启动底盘与雷达等硬件配件与启动 slam-toolbox 建图相关节点，在 slam-toolbox 建图算法中，地图的生成方式如下图描述所示，通过生成 ROS 节点订阅雷达和 imu 话题，回调函数调用算法进行处理，并对处理后的数据进行匹配后更新地图，最终发布地图话题。由于 slam-toolbox 算法较为庞大，可以到 github 上查看更加详细的讲解

![](images/3d91808d1a4089bdae2f3f6eb220a46c461e7101f48c1458b3a7ba7e05f2a7b2.jpg)  
图9 slam-toolbox建图算法详解

![](images/ec91a4125adaecaec65619bb0bf6b8934dccbc4da02498cf9fe51bb45a2e3f72.jpg)  
图10slam-toolbox建图功能对应的rqt_graph

Recorded at time: 1720518303.735825

![](images/380497355f7d5a713421ddc0d01606253303a0638a5a378c5d2975a69b6eeae7.jpg)  
图11slam-toolbox建图功能对应的tf图