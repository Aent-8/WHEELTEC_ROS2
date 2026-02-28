# ROS2 cartographer 建图功能使用与讲解

# 1.功能简介

Cartographer 是一个跨多个平台和传感器配置提供 2D 和 3D 实时同步定位和映射 (SLAM) 的系统。出厂镜像中已安装好 cartographer 建图算法, 用户自行安装请运行以下指令:

```txt
sudo apt install ros-humble-cartographer*
```

源码仓库：https://github.com/ros2/cartographer_ros

官方文档：https://google-cartographer.readthedocs.io/en/latest/

# 2.使用方法

在进行 SSH 远程登录后的终端运行雷达跟随功能对应的启动文件

(SSH 远程登录操作请查看 ROS2 小车上手操作文档或功能演示视频)

```txt
ros2 launch wheeltec_carographer cartographer. launch.py
```

![](images/4491d80cbf321e0ddfbb353a3bcb3b36c6cc038043a13ea3e7fadf3dd8a285e6.jpg)  
图1运行cartographer建图功能

在虚拟机终端开启rviz可视化工具查看建图效果

```txt
rviz2
```

![](images/e1070079287cedd08ed886a74b3247abcca05aac8c2572a66043b6f07c2d8c33.jpg)  
图2运行rviz可视化工具

添加tf、model、scan、map等，成功运行后rviz可视化界面如下图

![](images/a83d5ea9408dd581d44d4b806d9be8adf6c19463816ebf815b69c0a6ba24a5f9.jpg)  
图3rviz显示效果

可以使用键盘控制/蓝牙控制/航模控制/USB 手柄控制小车运动完成建图

（小车的运动控制方式请查看其他相关的ROS2功能视频）

如果 rviz 没有显示模型，需要检查 RobotModel 中的 Description 有没有选中话题，话题为/robot_description。

![](images/10f71b390e07ffd331b87be0041b5c11d0469e1a5963ad5d586e0cdf0f1d3707.jpg)

# 3.注意事项

建图后如想用所建地图进行导航，需要进行保存地图操作，同样需要在进行SSH后的终端运行对应命令行

![](images/1972e4aa4d9717040b97373c83ca72f85c4f871a7219c3e683aae72143f23e96.jpg)  
图4运行保存地图文件命令行

成功保存地图后，终端会有对应的提示信息，提示我们地图文件已经保存到对应的路径下

![](images/fbe465ec4b09aa98205aca101a7af72dcf757beab239a857803745694f75e5b2.jpg)  
图5 保存地图成功的终端显示

此时可以在~/wheeltec_ros2/src/wheeltec_robot_nav2/map 目录下看到地图文件 WHEELTEC.pgm 和 WHEELTEC.yaml，双击可查看地图图像。

Map Server 是用于处理堆栈的地图加载请求并托管地图主题的服务器，同时它也是一个地图保存服务器，根据服务请求保存地图。存在一个类似于 ROS 1 的地图保护程序 CLI，用于单个地图保存。

若想指定地图保存路径，也可以使用以下指令

```txt
ros2 run nav2_map_server map savercli -f <map_dir>/<map_name>
```

# 4.功能讲解

Cartographer 建图功能的启动，包括启动底盘与雷达等硬件配件与启动 cartographer 建图相关节点，cartographer 建图算法总共可以分为两个部分：第一个是 Local SLAM，主要是利用里程计与 IMU 数据做推算，与雷达数据匹配，形成子图；第二个是 Global SLAM，主要是回环检测，后端优化使子图拼凑为完整地图。总体而言，Local SLAM 负责生成较好的子图，而 Global SLAM 用于融合子图输出地图

![](images/ac48fa1e8279037aee0416b250fb4ec75e7e9276b7950edbc5aa4be47cc80ad4.jpg)

回环检测

后端优化，全部子图形成一张完整可用的地图

总体而言，Local Slam部分负责生成较好的子图，而Global Slam部分

进行全局优化，将不同的子图以最匹配的位姿融合在一起

![](images/7da8d3761e03192384735397303df4f008ec26d9abc76de56ef2c50117d19711.jpg)  
图6 cartographer建图算法详解  
图7 cartographer建图功能对应的rqt_graph

![](images/bfdaa68b7483f62d2ca6a95d70b3b64553f2711211f80cbb5c07bbd73902aac9.jpg)  
图8 cartographer建图功能功能对应的tf图