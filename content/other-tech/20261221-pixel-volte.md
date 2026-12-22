+++
title = '解决Pixel手机的VoLTE问题'
date = '2026-12-21'
draft = false
weight = 15
+++

# 解决Pixel手机的VoLTE问题

我去年回国的时候还能时不时打个电话，只是时不时给我封禁了。到了今年，则是连电话都打不出去了。

为了解决这个问题，我调查了一下原因。

## 为什么我不能打电话了？

之前我也经历过一次“打不了电话”，有一天中国移动给我发了个短信，说我电话打得太少，“状态异常”，为了“反诈”，禁止了我的电话功能（我：？？？？）

我最后投诉到工信部才给我解封了。

不过这一次和上一次不同，上一次是打着反诈的大旗来榨我们这些低活跃用户的油水，这一次则不是中国移动的问题。

首先，中国移动大规模地停止了2G和3G。

原来我虽然用不了VoLTE，但是打电话还能回退到2G/3G，可现在不得不使用VoLTE了，问题便暴露了出来。尽管是中国移动关停的2G/3G，我仍然不觉得这是中国移动的问题，因为2G之类的通信方式本身确实过于落后了，确实不安全。

主要的问题其实在Pixel上。按照道理来说Pixel的基带是支持VoLTE的通信方式的，但是Pixel因为“Google维护运营商认证组合，非白名单运营商不开放VoLTE/VoWiFi”所以不支持它。不仅如此，也没有任何能够开启它的设置选项，甚至带有一点主动封禁的意思。（妈的，是故意的还是不小心的？）

我查了一下Google和中国运营商们之间的恩怨情仇，Google为了“持续提供稳定流畅的体验”，对于未和运营商充分达成协议的地区则不予支持。

不仅如此，本来能用来进行设置的API还因为去年10月的系统更新而被“不小心”废掉了。总而言之，对于中国的VoLTE，Google似乎是想尽办法地在让它不能用。

我理解安全更新，我甚至也能捏着鼻子理解所谓的“服务品质保证”。但是我也得说，老外要是总不能因为这个就到中国再买一台手机吧？总不能因为你的手机没有卖到X国，就故意地让X国无法正常使用吧？固然使用未经认证的服务会带来诸多问题，但是Google完全可以提示一句并且交给用户自己决定。

我选择Android是为了自由，就是不喜欢苹果当我那温柔的大爹，结果现在你Google也要当我的大爹？


## 目前解决方案：[TensorIMS](https://github.com/Pixel-Tailor-CN/TensorIMS)

要恢复通话，核心思路就是为Pixel手机开启对中国移动VoLTE的支持。目前社区的主流方案是TensorIMS，无需Root，但需要一些动手操作。

1.  **安装Shizuku**：这是一个权限管理工具，用于向其他应用授予系统级权限。可以从[Google Play](https://play.google.com/store/apps/details?id=moe.shizuku.privileged.api)或[GitHub获取](https://github.com/rikkaapps/shizuku)。
2.  **安装TensorIMS**：从[GitHub的Releases页面](https://github.com/Pixel-Tailor-CN/TensorIMS/releases/latest)下载最新版本，除非以前使用过，否则下载 TensorIMS-app.mystery0.ims.tensor-{version}.apk 就可以了。
3.  **授予权限**：通过Shizuku激活TensorIMS。[通常需要开启手机的“无线调试”功能](https://shizuku.rikka.app/guide/setup/)来启动Shizuku服务。
4.  **开启VoLTE**：在TensorIMS应用内，找到开启VoLTE（Voice over LTE）的选项，一键应用配置。在我的测试中，不需要飞行模式或者重新加载就可用了。需要注意，每一张中国的SIM卡都需要单独配置，因为配置是按照SIM卡单独存储的。顺便一提，现在的TensorIMS支持永久写入，重启也不丢失。

