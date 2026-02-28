# ROS2多点导航功能使用与讲解

# 1. 功能简介

ROS2 当中的多点导航功能，可以通过上位机 RVIZ2 中的【Publish Point】插件，在 Map 中点击对应的位置，然后小车的导航系统会自动按照顺序导航到相应的点并且进行循环。

# 2.使用方法

在进行 SSH 远程登录后的终端运行 Navigation 导航对应的启动文件

(SSH 远程登录操作请查看 ROS2 小车上手操作文档或功能演示视频)

ros2 launch wheeltec_nav2 wheeltec_nav2. launch.py

![](images/0875bfcbcb63a301ac0a2773cc8c7c8d826ce302c0a7f932616b04999e353c75.jpg)  
图1终端运行命令行示意图

接着，在上位机的终端运行rviz2，并在rviz2的菜单栏中点击【Publish Point】，再点击Map视图中的相应位置来发布导航点。

rviz2

![](images/ad03480aa72471416371b4ef5d185fbc37131bf1897ae167c67277c0c906dba3.jpg)  
图2ROS2多点导航效果示意图

随即小车就会按照我们发布的导航点进行移动。

# 3.注意事项

如果发布导航点之后小车没有生成路径，需要检查在【Panels】-->【Tool Projecties】-->【Publish Point】组件中的话题名是否为“/clicked_point”。

# 4.功能讲解

多点导航功能涉及源码主要存放于工作空间下【nav2_waypoint_cycle】功能包中，ROS2 多点导航功能作为一个辅助节点可以单独启动或者添加在 launch.py 中使用。在小车环境中，启动节点一般添加在 wheeltec nav2.launch.py 文件中。

```python
waypoint_cycle = Node(
    name=' waypoint_cycle',
    package='nav2 Waypoint_cycle',
    executable='nav2_Waypoint_cycle',
)
```

ROS2 多点导航功能，主要是通过订阅上位机发布的【/clicked_point】话题，记录点击位置，并将其作为目标点发送到【/goal Pose】话题，小车的导航系统会自动进行导航到点的操作，通过订阅导航状态【/navigate_to Pose/_action/status】并判断是否执行完成，来确定是否继续发送下一个目标点。

![](images/b0f2279472a420d04e4bb4abbdb32ea1c7dfaca7973918cb21210aed4e46f158.jpg)  
图3 ROS2多点导航功能对应的rqt_graph