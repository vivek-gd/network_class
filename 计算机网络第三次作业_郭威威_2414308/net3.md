# 静态路由

**静态路由表**

路由器中设置的固定路由表，由系统管理员事先设置好，一般是在系统安装时就根据网络的配置情况预先设定的，不会随着网络结构的改变而改变。

适用于网络规模不大，拓扑结构相对固定的网络，它的特点如下：

①允许对路由行为进行精确控制；

②减少了网络流量；

③是单向的；

④配置相对简单。

在所有的路由表中，静态路由表的优先级最高。

当动态路由表与静态路由表发生冲突时，以静态路由表为准。

## 名称配置图

R1 配置图

![image-20241118204839927](D:/Desktop/image-20241118204839927.png)

R2 配置图

![image-20241118205016134](D:/Desktop/image-20241118205016134.png)

R3 配置图

![image-20241118205107996](D:/Desktop/image-20241118205107996.png)

## 配置静态路由地址

**静态路由配置命令：ip route-static 目的网络号 掩码 下一跳的 ip 地址**

**如果路由命令输入错误，在输入命令前加 undo，可以删除配置的路由**

为路由器 R1 的两个接口配置 IP 地址

![image-20241118213011989](D:/Desktop/image-20241118213011989.png)

![image-20241118213112744](D:/Desktop/image-20241118213112744.png)

![image-20241118213203185](D:/Desktop/image-20241118213203185.png)

为路由器 R2 的 GE0、GE1 接口配置 IP 地址。

![image-20241118213317857](D:/Desktop/image-20241118213317857.png)

为路由器 R3 的 GE0、GE1 接口配置 IP 地址。

![image-20241118213419631](D:/Desktop/image-20241118213419631.png)

![image-20241118213452481](D:/Desktop/image-20241118213452481.png)

## 用 disp ip rout 检查路由表。

![image-20241118213526749](D:/Desktop/image-20241118213526749.png)

路由表中各字段字段的含义如下：

•Destination/Mask：目的网络 / 掩码。掩码为32表示一个具体的IP地址，24表示一个C类网络。

•Proto：表示通过什么协议方式学习到的路由信息。① Static表示通过静态路由配置方式获得；② Direct表示直连网段，即给接口配置IP地址以及掩码，通过IP地址和掩码计算得出网络号；③ RIP表示通过动态路由协议RIP学习到的路由；④ OSPF表示通过动态路由协议OSPF协议学习到的路由。

•Pre：表示的是优先级。优先级值越低，该条路由越优先。华为设备默认的优先级为：Direct为0，OSPF为10，Static为60，RIP为100。

## 使用 ping 命令和 traceRT 命令来验证

![image-20241118213633336](D:/Desktop/image-20241118213633336.png)

## icmp报文分析

![image-20241123192305552](D:/Desktop/code/network/%E8%AE%A1%E7%AE%97%E6%9C%BA%E7%BD%91%E7%BB%9C%E7%AC%AC%E4%B8%89%E6%AC%A1%E4%BD%9C%E4%B8%9A_%E9%83%AD%E5%A8%81%E5%A8%81_2414308/image-20241123192305552.png)

# 动态路由（RIP）

与静态路由表相对，能够根据网络系统运行情况而进行自动调整，系统管理员不需要像管理静态路由表一样手工进行维护。动态路由表能够实时地适应网络结构变化，当网络发生变化时，路由器会启动其路由算法进行更新。

适用于网络规模大，网络拓扑结构复杂的网络，它的特点如下：

①节点增删时工作量少；

②网络拓扑变化，协议自动调整；

③配置不容易出错；

④对网络扩容性较好；

⑤需要占用相当的路由器资源。

## 输入的命令和输出（截屏）

![image-20241122234603638](D:/Desktop/image-20241122234603638.png)

![image-20241122234701506](D:/Desktop/image-20241122234701506.png)

![image-20241122234832138](D:/Desktop/image-20241122234832138.png)

## 路由表截图

（R1 路由表截屏）

![Snipaste_2024-11-23_21-36-58](D:/Desktop/code/network/%E8%AE%A1%E7%AE%97%E6%9C%BA%E7%BD%91%E7%BB%9C%E7%AC%AC%E4%B8%89%E6%AC%A1%E4%BD%9C%E4%B8%9A_%E9%83%AD%E5%A8%81%E5%A8%81_2414308/Snipaste_2024-11-23_21-36-58.png)

（R2 路由表截屏）

![R2rip](D:/Desktop/code/network/%E8%AE%A1%E7%AE%97%E6%9C%BA%E7%BD%91%E7%BB%9C%E7%AC%AC%E4%B8%89%E6%AC%A1%E4%BD%9C%E4%B8%9A_%E9%83%AD%E5%A8%81%E5%A8%81_2414308/image-20241123220216346.png)

（R3 路由表截屏）

![image-20241123220422538](D:/Desktop/code/network/%E8%AE%A1%E7%AE%97%E6%9C%BA%E7%BD%91%E7%BB%9C%E7%AC%AC%E4%B8%89%E6%AC%A1%E4%BD%9C%E4%B8%9A_%E9%83%AD%E5%A8%81%E5%A8%81_2414308/image-20241123220422538.png)

## 验证 PC1 和 PC2 可以 ping 通

![image-20241123220522266](D:/Desktop/code/network/%E8%AE%A1%E7%AE%97%E6%9C%BA%E7%BD%91%E7%BB%9C%E7%AC%AC%E4%B8%89%E6%AC%A1%E4%BD%9C%E4%B8%9A_%E9%83%AD%E5%A8%81%E5%A8%81_2414308/image-20241123220522266.png)



# 动态路由（OSPF）

## 输入命令截图

![image-20241123220601023](D:/Desktop/code/network/%E8%AE%A1%E7%AE%97%E6%9C%BA%E7%BD%91%E7%BB%9C%E7%AC%AC%E4%B8%89%E6%AC%A1%E4%BD%9C%E4%B8%9A_%E9%83%AD%E5%A8%81%E5%A8%81_2414308/image-20241123220601023.png)

## 路由表截图

（R1 路由表截屏）

![image-20241123220647079](D:/Desktop/code/network/%E8%AE%A1%E7%AE%97%E6%9C%BA%E7%BD%91%E7%BB%9C%E7%AC%AC%E4%B8%89%E6%AC%A1%E4%BD%9C%E4%B8%9A_%E9%83%AD%E5%A8%81%E5%A8%81_2414308/image-20241123220647079.png)

（R2 路由表截屏）

![image-20241123220710962](D:/Desktop/code/network/%E8%AE%A1%E7%AE%97%E6%9C%BA%E7%BD%91%E7%BB%9C%E7%AC%AC%E4%B8%89%E6%AC%A1%E4%BD%9C%E4%B8%9A_%E9%83%AD%E5%A8%81%E5%A8%81_2414308/image-20241123220710962.png)

（R3 路由表截屏）

![image-20241123220739172](D:/Desktop/code/network/%E8%AE%A1%E7%AE%97%E6%9C%BA%E7%BD%91%E7%BB%9C%E7%AC%AC%E4%B8%89%E6%AC%A1%E4%BD%9C%E4%B8%9A_%E9%83%AD%E5%A8%81%E5%A8%81_2414308/image-20241123220739172.png)

## 网络收敛ping

![image-20241123220848002](D:/Desktop/code/network/%E8%AE%A1%E7%AE%97%E6%9C%BA%E7%BD%91%E7%BB%9C%E7%AC%AC%E4%B8%89%E6%AC%A1%E4%BD%9C%E4%B8%9A_%E9%83%AD%E5%A8%81%E5%A8%81_2414308/image-20241123220848002.png)

# 遇到问题

实验操作PDF里在进行rip，ospf配置时没有说明删除静态路由配置。

# 解决方案

按照PPT删除静态路由后重做rip,ospf实验。

