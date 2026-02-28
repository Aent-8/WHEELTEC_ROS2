# 轮趣科技

# ROS2 多机器人编队使用教程

推荐关注我们的公众号获取更新资料

![](images/8a7bb3dc0d4319d4fcc24b25f6220d55989d4b164b422f80a821fd693ab51284.jpg)

版本说明：

<table><tr><td>版本</td><td>日期</td><td>内容说明</td></tr><tr><td>V1.0</td><td>2024/07/18</td><td>第一次发布</td></tr><tr><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td></tr></table>

网址：www.wheeltec.net

# 序言

本文档主要讲解了多机器人编队功能包（wheeltec-multi）的使用方法，文档分为三个部分：第一部分主要是多机编队方法的相关简介；第二部分主要讲述了ros2环境的设置，包括udp通信的搭建和搭建过程中需要注意的问题；第三部分阐述了多机编队功能包的具体使用方法。本文档目的是让用户能快速上手实现多机器人编队。

# 目录

# 序言 2

# 1. 多机编队算法介绍 4

1.1 编队算法 4  
1.2 避障算法 4

# 2. ROS2 环境设置 ..... 5

2.1 实现 UDP 广播的步骤 6  
2.2 ROS2 开机自动连接 wifi 设置 8  
2.3 功能包编译 14

# 3. 多机编队功能包使用 ..... 14

3.1 功能包简介 14  
3.2 上手使用流程 21

# 1. 多机编队算法介绍

# 1.1 编队算法

本功能包就多机器人的编队控制问题作为协同控制中的一个典型问题进行研究，为后续对此课题进行研发的同学奠定了基础。编队控制算法是指控制多个机器人组成特定的某种队形来执行任务的算法，协作是指多个机器人之间利用某种约束关系合作来完成一项任务，以多机器人编队问题为例，协作就是指多个机器人共同组成期望的队形，其本质为各机器人的位置之间满足某种数学关系。编队方法主要分为集中式编队控制与分布式编队控制两种，集中式编队控制方法中主要有虚拟结构法、图论法和模型预测控制，分布式编队方法主要有跟随领航者法、基于行为法和虚拟结构法。

本功能包使用分布式编队控制中的领航-跟随法实现多机器人编队，指定队形中的某一个机器人作为领航者(Leader)，其他的机器人作为 Slave 跟随领航者运动。该算法先利用 Leader 机器人的运动轨迹来分离出坐标，将此作为 Follower 机器人的期望跟踪位姿，让 Slave 跟随着以一定的方向、速度跟踪领航者，并通过与期望跟踪位姿的位置偏差修正 Slave 跟随者的方向、速度，最终使 Slave 跟随着与期望跟踪位姿位置偏差为零，从而达到编队目的。算法复杂度较低。

# 1.2 避障算法

常见的避障算法为人工势场法。将机器人在环境中的运动视为一种机器人在虚拟的人工受力场的运动，通过雷达识别最近的障碍物，该障碍物提供斥力场对机器人产生斥力，目标点提供引力场对机器人产生引力，通过斥力与引力的共同作用下控制机器人运动。

本功能包基于人工势场法作出了改进。先利用编队算法求出 Slave 跟随者的线速度与角速度，然后根据避障需求，对其进行增减变化，从而达到避障要求。当 Slave 跟随者与障碍物距离越近，障碍物对 Slave 跟随者斥力越大，线速度与角速度增减量变化的越大。当障碍物越靠近 Slave 跟随者的前方时，障碍物对 Slave 跟随者斥力越大（正前方斥力最大，正侧方斥力最小），线速度与角速度增减量变化的越大。通过改进人工势场法，优化改进了人工势场法对于障碍物在

机器人正前方，机器人会停止不动的缺点，从而更好了达到避障的目的。

# 2. ROS2 环境设置

ROS2 是一个先进的分布式通信框架，专为构建复杂的机器人和自动化系统而设计。它基于 DDS（Data Distribution Service）中间件，支持多机环境下的实时、可靠通信，通过主题、服务、动作等通信模式，使节点能够在不同物理机器上无缝协作。ROS2 能通过定义不同的 DDS 域（Domain）来组织和隔离网络上的通信，处于同一域 ID 下的节点可以互相发现并通信，而不同域 ID 下的节点则被隔离，防止不必要的网络干扰。在多机环境下，ROS2 节点通过设置相同的域 ID，即便分布在不同的物理机器上，也能像在同一台机器上一样进行高效、实时的通信。

理论上每一个DDS域没有对节点数量进行限制。但是，在实际中受系统硬件的限制，以及端口数量的限制，节点数量是有一个上限的。超过上限的节点将不能与其他节点通讯。这就使得编队小车数量有了限制。

本功能优化通信方式，每辆小车定义不同的DDS域，保证各个小车的定位、避障、编队等节点顺利运行，不受节点数量限制。此时，主车（领航者Leader）通过udp广播(一种网络通讯协议)不断广播其位姿等信息给从车(跟随者Slave)，从车接收到相关信息，发送给编队节点进行编队行为。利用udp广播的方式选择一些重要信息进行通讯，使得编队数量不再容易受同一域下节点数量的限制。

![](images/e26f9c8dbf0b852e61f6612a63f2316cf8c0427d7358f80ba43a0dcab7d9cb14.jpg)  
图2-0-1 通信框架

# 2.1 实现 UDP 广播的步骤

# ① 将 ROS2 主控处于同一个网络

将主车和从车的 ROS2 主控均处于同一个网络下有两种方案。

一种是由主车的主控发射wifi提供网络。一般由其中一台车作为主车发出wifi，其他车作为从车连接到这个wifi。

另一种是由第三方路由器提供网络作为信息中转，所有车辆连接同一路由器。该路由器不联网也可以使用。

方案可以根据实际的需求来选择，如果进行通信的机器人数量较少，则建议使用方案一，可以节约成本，设置更简便；而当需要进行多机通信的机器人数量较多时，推荐使用方案二，因为ROS2主车的板载wifi性能有限，使用路由器可以增强网络的稳定性，更大的带宽更加保证的通讯的质量。

需要注意的是，虚拟机想要获取其中一辆车的话题节点，则必须要通过多机通讯方式，其网络模式需要设置成桥接模式。设置步骤为：

![](images/2581c347ca880064d3397d4a4e83b6c3ccf8dcb2733f6fcc391553b0b1e6432f.jpg)  
图2-1-1 虚拟机网络设置桥接模式步骤1

![](images/ea36a50b6db024ee804063decb92eb282f095e8be1e74c762eec79f4a3ab75bf.jpg)  
图2-1-2 虚拟机网络设置桥接模式步骤2

# ② 设置 ROS2 环境变量

ROS2 主控连接同一个网络，同时要保证各个主控的 ip 地址不一致。

ROS2 通信的环境变量的设置在主目录下的.bashrc 文件, 运行 gedit ~/.bashrc 命令打开它, 在最底下添加一句 export ROS_DOMAIN_ID=0, 注意各个小车的 ROS_DOMAIN_ID 数字要设置成不一样的, 如主车 ROS_DOMAIN_ID 为 0 , 从车 1 的 ROS_DOMAIN_ID 为 1 , 从车 2 的 ROS_DOMAIN_ID 为 2 。

相同序号 ROS_DOMAIN_ID 的才能互相通讯。

![](images/1b8ec7675e4ed665e596ae50bbc4394d3c715af3333d66c3893464befcb3b61f.jpg)  
图2-1-4 环境配置文件.bashrc

本功能采用的udp通信是不受ROS系统版本限制的，在通信的过程中，有以下这些注意事项：

1）通信里的所有主控ip地址需要处于同一个网段，即ip地址和子网掩

码相与得到相同的网络地址。

2) 因为各个小车不采用 ROS2 多机通讯方式, 各个小车无法知道其余小车的话题、节点等信息。  
3) 如果是虚拟机想要获取其中一辆小车的话题信息，建议先 ssh 登录这辆小车，然后再获取，或者设置.bashrc 文件的 ROS_DOMAIN_ID 为此车一样的序号，再获取。

# 2.2 ROS2 开机自动连接 wifi 设置

此步骤是针对需要自动连接主车网络或者路由器网络的小车进行网络配置。

① Jetson、orin 系列自动连接 wifi 设置

首先使用 VNC 远程工具或将主控连接至屏幕。打开命令行，输入 nm-connection-editor 并按下回车键运行

![](images/7bced8ae48a491a0f891d0cd372c216d1f6007c629a099cc3ff85d767e28e6a2.jpg)  
图2-2-1 Jetsonorin系列连接wifi步骤（一、二）

在网络连接中点击+按钮。

![](images/a4a17c9ff75b11d14e3fa7c684eacbe767e22b28e6cd8439d69bbeedf6f45c42.jpg)  
图2-2-2 Jetson orin系列连接wifi步骤（三）

在“Choose a Connection Type”弹窗中, 选择“Wi-Fi”选项, 然后点击“Create...”

![](images/11fcfd3865b35098a58ad95ca8f59e09989fc68c4e82f2f15ec05c76851ea734.jpg)  
图2-2-3 Jetson orin系列连接wifi步骤（四）

在设置面板中点击“Wi-Fi”选项，然后按照下面的图片设置填写相关内容：

![](images/b793ff78c15ecea276d06d831eb4c13993cf4a59b9abad777832b5b7e4313844.jpg)  
图2-2-4 Jetson orin系列连接wifi步骤（五）

在设置面板中点击“General”选项，勾选“Automatically connect to this network...”之后，在“Connection priority for auto-activation”这一选项中设置连接优先级为1，勾选“All users may connect to this network”栏。其他的wifi在“Connection priority for auto-activation”这一选项设置为0，表示在历史连接上的wifi中优先连接至此wifi。

![](images/d51b735aadffad90dbb920759648833751756ab7d53364098d4d91b07d9aaf8c.jpg)  
图2-2-5 Jetson orin系列连接wifi步骤（六）

在设置面板中点击“Wi-Fi Security”选项，在“Security”选项中选择“WPA & WPA2 Personal”，然后在“Password”中填入 WIFI密码。

![](images/8161e757c7a6909992e682415bc36894cb6a73a79fc13a8f5def14a8196558ab.jpg)  
图2-2-6 Jetson orin系列连接wifi步骤（七）

这里需要注意的是：如果设置了优先级为 0 的 wifi，在开机之后无法自动连接，可能是 wifi 信号强度的问题，为了避免这一问题，可以选择将历史连接过的 wifi 选项全部删除，只留下主车或路由器发出的 wifi。

在网络设置面板中点击“IPv4 Settings”选项，在“Method”中选择“Manual”选项。然后点击“Add”，在“Address”中填入从机的IP地址，在“Netmask”填入“24”，在“Gateway”中填入IP网段，IP网段即把IP地址后三位数字改成“1”即可。该步骤主要目的为固定IP地址，第一次设置完成，后续连接同一WIFI时IP地址会保持不变。

![](images/7c1eb3c845a996e760c21d01cd685b9517b638fecafc9e6817865a19ef8e058d.jpg)  
图2-2-7 Jetson orin系列连接wifi步骤（八）

全部设置完成后，点击“save”保存设置。保存成功后，后续小车上电就会自动连接主车或者路由器的网络。

这里需要注意的是：

1) 不同小车设置的 IP 地址必须保持不一致。  
2) 主从机ip地址需要处于同一个网段。  
3) 主车或者路由器先开机, 待其发出WiFi后, 从车才能开机自动连接WiFi。  
4) 如图 2-2-7, 网段处必须填写完整, 否则无法进行 UDP 通讯。

② 树莓派自动连接wifi设置

在树莓派中连接wifi的设置与在jetson orin系列的设置方法一致。

③ jetson TX1 自动连接 wifi 设置

在jetson TX1中连接wifi的设置与在jetson orin系列的设置方法大致一致，有一点与jetson orin系列不同的是，jetson TX1在网络设置面板中，“Device”应选择“wlan1”的设备。

![](images/c1c0d8a4918d79b20901185bc64387cb85d5a56250ffc18e49cd1c879e6ab089.jpg)  
图2-2-8 Jetson TX1连接wifi设置

# ④ 鲁班猫自动连接wifi设置

在鲁班猫中连接 wifi 的设置与在 jetson orin 系列的设置方法一致，但需要增加的一步操作是：取消勾选其他 wifi 的 “Automatically connect to this network when……” 选项，让其他 wifi 开机时不能自动连接上，确保当前自动连接的只有之前设置好的 wifi。

![](images/44f79e492d3952e4b842d77b89420c8a70686f935cd76b41a6528a99a3c4060e.jpg)  
图2-2-9 鲁班猫连接wifi设置

# 2.3 功能包编译

功能包默认已编译安装在小车中。

有需要的，先联网分别运行下面的命令安装相关依赖

```batch
pip install paramiko  
pip install transforms3d  
sudo apt-get install ros-humble-tf-transformations
```

然后把功能包 wheeltec_multiple 拷贝到工作空间中，编译即可

```batch
colcon build --packages-select wheeltec-multi
```

# 3. 多机编队功能包使用

# 3.1 功能包简介

# ① 设置从车坐标（需要设置）

wheeltec-multi功能包可实现自定义的编队队形，需要不同的队形时，只需要修改从车的期望坐标即可。slave_x、slave_y是以主车为原点的从车x、y坐标，单位：m，以主车前方为x坐标正方向，左侧为y坐标正方向。

![](images/7c433042e3c57c81ad4dc28c88f6080272cf980ba888614e9c0611645b87e7a2.jpg)  
图3-1-1 设置从车坐标

如有一辆主车，两辆从车的情况下，可设置如下队形：

1）横队队形：可将左侧从车坐标设置为：slave_x: 0.0, slave_y: 0.8，右侧从车坐标设置为：slave_x: 0.0, slave_y: -0.8。

2）纵队队形：可将一从车坐标设置为：slave_x: -0.8，slave_y: 0.0，另一从车坐标设置为：slave_x: -1.8，slave_y: 0.0。  
3）三角队形：可将一从车坐标设置为：slave_x: -0.8，slave_y: 0.8，另一从车坐标设置为：slave_x: -0.8，slave_y: -0.8。

其他队形根据需要可自定义。

设置完成重新编译

```batch
colcon build --packages--select wheeltec-multi
```

注意：如果编队模式选择编队模式1，从车与主车距离尽量设置小点，推荐设置范围为  $0.6 \sim 1.8$  ，根据车辆大小进行相应的变化，距离主车越远，主车在做转弯运动时从车的线速度会越大，由于最大速度的限制，从车速度达不到要求就会偏离轨迹，编队队形变乱。

如果编队模式选择编队模式 2，则从车与主车的距离在 0.6 以上即可（0.6为避障范围接线，在 0.6 范围内从车会有避障动作）。

# ② 从车位姿初始化设置（可选）

从车的初始位姿默认为从车的期望坐标位置。在运行程序前，只需要把小车放在从车期望坐标附近位置，便可完成从车位姿的初始化。

该功能具体是在 wheeltec_multiple 功能包下面的 wheeltec(slave.launch.py 文件中的 set_pos 节点中实现。

![](images/731b91d6875e104a14afaa129159186260150866722aac87c51a121cba8be64f.jpg)  
图3-1-2 从车位置初始化节点

若用户想自定义从车的初始位置，只需要在 wheeltec(slave.launch.py 中设置 set_pos 节点中的 slave_x、slave_y 值便可。在运行程序前，只要把小车放在自定义的位置便可。

![](images/23e8bdfd987e2321629ef4074a4c1d2fdb1e2c9a184eec6d98470bb675a09e9d.jpg)  
图3-1-3 从车初始位置可自定义

# ③ 定位问题（需要设置）

在多机编队中，首先解决的是主从车定位问题，用来确定主从车之间的相对位置关系。

首先主从车都需要有2D地图，运行自适应蒙特卡洛定位（amcl定位）功能，借助自适应蒙特卡洛定位（amcl定位）来实现定位。要想确认主从车之间的相对位置关系，就需要两者的地图一致，主从车分别利用amcl定位知道自己相对于地图原点的坐标，因为两者的地图一致，地图原点位置重合，就可以求出两者的相对位置关系，作为slave_tf listener编队节点计算从车速度的基础信息。

![](images/94c7881533472bc498d71d26958a3784b87fc73f092aa7e5e77f32a0f93db93f.jpg)  
3-1-4 从车定位节点

# 操作步骤：

a. 主车运行 gmapping 建图功能进行建图，并保存地图（地图默认保存在~/wheeltec_ros2/install/wheeltec nav2/share/wheeltec nav2/map/文件夹里面）

b. 将主车的地图文件 WHEELTEC.yaml 与 WHEELTEC.pgm 文件复制到从车的

$\sim$  /wheeltec_ros2/install/wheeltec/nav2/share/wheeltec/nav2/map/文件夹里：可以拿U盘拷贝，也可以ssh远程到主车端，在主车端运行以下命令进行复制：

```txt
scp -r  
/home/wheeltec/wheeltec_ros2/install/wheeltec/nav2/share/wheeltec/nav2/map/WHEELTEC*  
wheeltec@192.168.0.101:/home/wheeltec/wheeltec_ros2/install/wheeltec/nav2/share/wheeltec/nav2/map/
```

格式为：“scp -r 主车地图文件路径 从车用户名@从车 ip 地址：从车 map 文件夹路径”，逐一修改命令中的从车 ip 地址，运行命令复制给所有从车即可。（需要主从车在同一网络下，详情请参照第 2 章内容）

```txt
wheletec@wheletec:~$ scp -r /home/wheletec/wheletec_ros2/install/wheletec.nav2/share/wheletec.nav 2/map/WHEELTEC* wheletec@192.168.0.101:/home/wheletec/wheletec_ros2/install/wheletec.nav2/share/wheletec.nav2/map/  
wheletec@192.168.0.101's password:  
WHEELTEC.pgm 100% 903KB 2.0MB/s 00:00  
WHEELTEC.yaml 100% 125 33.2KB/s 00:00  
wheletec@wheletec:~$
```

图3-1-5 主车端 map 地图复制给从车端

# (4) 队形生成、队形保持问题（可选）

在编队运动的过程中，主车运动可通过rviz、键盘控制、遥控器控制等多种方式控制。从车则通过slave_tf listener节点计算得到从车的速度，从而控制从车的运动，达到编队的目的。

在 slave=tf Listener 节点中，对从车的运动速度进行限制，避免节点计算输出的从车速度过大，造成一系列影响。具体的数值可在 wheeltec(slave.launch.py) 中修改。

![](images/1c62c7956f74bb0ba6c1af3dd81956fe914126c012ffbb26d5b1ecaca5044007.jpg)  
图3-1-6 速度限制

编队算法相关参数如下图：

![](images/51bbfcebd566fdd16a2e92a77bc19b15d5d9ce9dc6218afcfe255c0891474815.jpg)  
图3-1-7 编队算法

在编队中，主车通过 send_tfodom 节点发布 UDP 广播信息，信息包含了主车的位置以及速度信息，从车通过 listen_tfodom 节点，接受从主车发出的 UDP 广播信息，接收主车的位置以及速度信息，并通过 multifodom 话题发布出来，编队节点 slave_tf Listener 订阅 multifodom 话题，然后进行编队。

# ⑤ 编队避障问题（可选）

在多机编队中，通过键盘控制主车运动，可以控制主车进行避障。但从车的速度由 slave_tf Listener 编队节点在不考虑障碍物作用下计算得到，有障碍物下直

接输出给从车运动会导致从车与障碍物相撞。

从车实现避障功能，就需要multi_avoidance避障节点进一步处理编队节点输出的从车原速度，结合障碍物信息输出从车最终的速度信息，从而实现从车避障。

在功能包中默认开启multi_avoidance避障功能，有需要的话可将avoidance参数设置为false关闭避障节点，从而关闭避障功能。

![](images/38595908d92b18e29fbb9bdf2d5a34e3c5f4e70175d41acdf5907339aca259a6.jpg)  
图3-1-8 开启从车避障节点

避障节点的一些相关参数如下图，其中 safe_distance 为障碍物安全距离界限，danger_distance 为障碍物危险距离界限。当障碍物处于 safe_distance 与 danger_distance 之内时，从车调整位姿避让障碍物。当障碍物处于 danger_distance 之内时，从车以远离障碍物为主。

![](images/3fd85ecbf4448c736dd556e47d0ff0634c494dfa49050ae38e4311605e0c7de5.jpg)  
图3-1-9 从车避障相关参数

⑥ 多机编队模式选择（可选）

多机编队设置两种编队模式：编队模式1和编队模式2，用户在wheeltec(slave.launch.py中修改multi_mode参数即可，编队模式1设置multi_mode参数为1，编队模式2设置multi_mode参数为2。

![](images/1cd5f75390772c79ae1270f90b252f4f7204d44a238313f5aa60142ee7af0b55.jpg)  
图3-1-10 多机编队模式选择

阿克曼车推荐使用编队模式2。非阿克曼车编队模式1或者编队模式2都可以。

编队模式1与编队模式2区别如下图所示。

模式 1: 主车原地自旋转时, 从车绕主车旋转, 即队形整体旋转

模式2：主车原地自旋转时，从车也原地自旋转，即队形内小车各自旋转，队形整体方向不变

![](images/82826dc5451dff963fdb29a198f569c72346a8778a5a24379d66ea6e07de783f.jpg)  
图3-1-11 不同编队模式的区别

# 3.2 上手使用流程

# (1) 输入执行指令

使用多机编队前准备：

√ 主车从车连接同一网络并正确设置ROS2环境  
√ 主车提前进行gmapping建图，并把地图复制给从车，保证主从车地图一致  
√ 主车放在建图起点，从车放在初始化位置（默认从车编队位置）附近

5车编队以下两种执行命令方式皆可，6车编队以上请使用执行命令方式二。

# 执行命令方式一：

第一步：在主车端中运行多机编队导航程序

```txt
ros2 launch wheeltec_multiple navigation. launch.py
```

第二步：在从机端中分别运行编队程序

```txt
ros2 launch wheeltec-multi wheeltec(slave launch.py
```

第三步：在主车端打开键盘控制节点控制主车运动

```txt
ros2 run wheeltec_robot_keyboard wheeltec_keyboard
```

# 执行命令方式二：

第一步：修改主车 wheeltec_multiple 功能包下的 cmd.py 文件，将你当前所要操作所有编队小车的 ip 地址写进 ip 变量里面

![](images/4bcde015cc7a4454eb90da95e62b47597045ef1acdfee6877cc685461f2508e1.jpg)  
图3-2-1 cmd.py文件

第二步：ssh 远程主车，先运行 cd ~/wheeltec_ros2/src/wheeltec-multi，进入 wheeltec-multi 文件夹，然后执行 cmd.py 文件

python cmd.py

![](images/6195056f805e0cd464ee3d98c18cdfbc284803bded917113b26cbe9d94231407.jpg)  
图3-2-2 cmd.py运行操作步骤1

回车键确认。等待小车初始化完成后，输入0，然后再输入open开启所有小车编队功能：

![](images/caf7cddbc5a825835681ecf0c1a56084a08571b4f3df3aa5a50a9fe7aad83188.jpg)  
图3-2-3 cmd.py运行操作步骤2

期间你可以根据 cmd.py 命令提示，控制某一辆小车开启或者关闭功能。

第三步：在主车端打开键盘控制节点控制主车运动

```txt
ros2 run wheeltec_robot_keyboard wheeltec_keyboard
```

# ② 使用注意事项

1. 执行程序前一定要确认主车从车连接同一网络。  
2. 在多机编队选择编队模式 1 的时候，控制多机编队的主车时，角速度不宜过快。建议线速度  $0.2 \mathrm{~m} / \mathrm{s}$ ，角速度  $0.3 \mathrm{rad} / \mathrm{s}$  以下。  
3. 因为车与车之间话题数据不进行通讯连接，要获取某一车的话题数据，建议 ssh 远程该车然后在获取。  
4. 主车的网络设置面板中，需要将网段填写进去，否则 UDP 无法通讯，从车无法发出/multfodom 话题。  
5. 若从车没有动作，请检查从车的multfodom话题是否发出数据，能否正常运行2D导航功能，若无法正常发出multfodom话题，请检查第4点。  
6. wheeltec_multiple 功能包修改参数之后，需要重新编译才能生效。  
7. 当小车有两个 ip 地址时（如使用网口雷达时，一个 ip 地址为雷达目的 ip，一个 ip 地址为小车 wifi），主车的 send_tfodom.py 文件的第 34 行添加一句代码

如下图，其中的ip地址填写主车wifi的ip地址。

```txt
# teb_local_planner-noetic-level
# turn_on_wholettac_robot
# usb_com
# vision_openness
# web Video_Server
# wholettac_pse_driver
# wholettac_joy_control
# wheeletec-multi
# include
# launch
# msg
# param
# scripts
/* initialize */
/* registercarah
/* listen_todom.py
/* send_todom.py
/* set_pospy
/* slavecarsh
/* turtlesbot_teleportkeypy
# src
```

```python
28 global odom_vx, odom_vy, odom_az   
29 rospy.init_node('send_tfodom')   
30 rospy.Subscribers('odom',Odometry,odom_callback   
31 listener  $=$  tf.TransformListener()   
32 socSocket(socket(socket.AF_INET,socket.SOCK_D   
33 soc_bind((192.168.0.108",0))   
34 soc.setsockopt(socket.SOL_SOCKET,socket.SO_BR   
35 network  $= <$  broadcast>   
36 rate  $=$  rospy RATE(15.0)   
37 while not rospy.is shutdown():   
38 try:   
39 (trans,rot)  $=$  listener.lookupTransform   
40 except(tfLOOKupException,tf.Connectivit   
41 #print("i cant reciver")   
42 rospy.Duration(1.0)   
43 continue   
44 (roll,pitch,yaw)  $=$  tf.transformations.eule   
45 send_data  $=$  struct.pack("ffffff",trans[0],   
46 soc.sendto(transdata,(network,10000))   
47 print(trans[0],trans[1],yaw,odom_vx,odom_vy   
48 rate.sleep()
```

图3-2-4 send_tfodom.py文件修改