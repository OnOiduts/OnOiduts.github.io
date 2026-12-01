---
name: OnOB站通知订阅工具
cover: /images/project/OnO_Bilibili_Notifier/OnO_Bilibili_Notifier_cover.webp
created: "2026-09-17T23:35:19+08:00"
updated: "2026-12-01T10:53:26+08:00"
tags: [直播通知, 工具, 消息推送, B站]
summary: 一个跑在自己电脑上的订阅提醒机器人：B 站 UP 主开播 / 投稿 / 发动态 / 置顶评论更新，或微博发新内容时，自动往指定的 QQ 群推一张卡片。自带网页管理面板，订阅、文案、凭据、备份、自检都在面板里点几下搞定。
featured: true
links:
  - name: Github仓库页面
    url: "https://github.com/OnOiduts/OnO_Bilibili-Notifier"
linksPos: top
---
# 前言
在写本篇项目描述的时候，当前项目版本为：V2.4.2
可能之后还会添加新功能或者进行其他版本维护
并不能作为100%的参考来源
本篇只用来描述项目的主要功能
# 这是什么？
这是由**:text[OnOiduts工业]{color="#00bfff "size="xl"}**所制作的:text[B站消息通知器]{color="#00bfff" size="xl"}
涵盖了:text[直播提醒]{color="#ff94d2" size="xl"}、:text[动态推送]{color="#ff94d2" size="xl"}、:text[视频推送]{color="#ff94d2" size="xl"}、以及:text[置顶动态的置顶评论推送]{color="#ff94d2" size="xl"}
近期还加了:text[微博的消息推送]{color="#ff0000" size="xl"}
#  它是怎么诞生的
最开始，是因为万子姐因为:text[**某些原因**]{color="#575757"}离开舰长群后，群里就没人提醒万子姐开播了
同时那个时期我也在使用各种第三方的QQ机器人来搞开播提醒
:text[可是QQ老是在风控我的账号，还封过一段时间]{color="#ff8080"}
于是我打算借助:text[AI的力量]{color="#00bd0d"}来协助我，搞一个来自于:text[QQ开放平台]{color="#2e74ff" size="xl"}的官方机器人
这样既不用登录QQ号，也不用担心还要被QQ官方风控

正好那段时间我一直在用:text[腾讯元宝]{color="#00b30c" size="xl"}
对于新出现的:text[专家模式]{color="#00b30c" size="xl"}，也就是:text[Hy4预览版]{color="#00b30c" size="xl"}模型产生了好奇
所以就开始执行我的想法

:text[我想知道，]{size="xl"}:text[它到底能做到什么样子？]{color="#ff5757" size="xxl"}
# 我要怎么使用它？
可以点击该页面顶部【Github仓库页面】了解相关内容

# 功能展示
## 第一次使用机器人
启动机器人程序的时候，会给你开一个前端页面方便你操作
页面会有提醒的消息让你去填写或者登录对应的内容
你可以点击消息条快速的跳转到对应位置进行这些操作
也可以根据下面的内容去填写或者对应的内容
## 添加凭据和平台cookie🍪
![导航栏](/images/project/OnO_Bilibili_Notifier/OnO_Bilibili_Notifier_01.webp)
导航栏位于整个页面的左侧位置，方便跳转到各个板块去进行其他操作
点击导航栏的【凭据】跳转到对应页面
可以进行QQ凭据和Cookie的填写与登录
:::gallery{dl="0"}
![QQ凭据](/images/project/OnO_Bilibili_Notifier/OnO_Bilibili_Notifier_gallery_01.webp)
![Cookie登录](/images/project/OnO_Bilibili_Notifier/OnO_Bilibili_Notifier_gallery_02.webp)
:::
## 添加订阅
### 前期准备
添加订阅前需要把【已经配置好的机器人】给拉到所需要的群内
群主需要点击【机器人-设置】页面
点击【机器人主动在群聊内发言】开关
你自己或者是注册QQ开放平台机器人的账户
需要在【机器人-设置】页面点击【机器人权限设置】
打开【允许主动发送消息】开关
至此，机器人已经能主动的在群内发送消息推送了
在群内`@机器人 测试`
可以查看是否对应权限已开启，并且自动登记群
之后就能在面板上看到该群，用来执行其他相关操作

#### 补充——@全体成员
> 目前@全体成员只给开播推送做了@全体的开关，并且不是每个群分开的独立功能
也就是说@全体的开关影响全部开了开播推送的群聊是否在推送时@全体成员

如果需要@全体成员的功能
则需要并且群主需要点击【机器人-设置】页面点击【设为管理员】开关
并且在【机器人-设置】页面里
把【机器人管理员权限设置】内的【撤回成员消息】和【移除群成员】功能关闭
以防万一出现别的什么问题导致损坏群内正常消息
至此机器人就只有了@全体成员的功能

> @全体功能目前QQ开放平台所给的次数是机器人只能一天@一次全体成员
虽然有点鸡肋，但是总比以前完全没有强

### 添加订阅
点击导航栏的【订阅】板块
再点击页面上方导航栏的【添加订阅】
即可选择群聊来订阅相对应的UP主或者视频合集
:::gallery{dl="0"}
![订阅UP主](/images/project/OnO_Bilibili_Notifier/OnO_Bilibili_Notifier_gallery_04.webp)
![示例](/images/project/OnO_Bilibili_Notifier/OnO_Bilibili_Notifier_02.webp)
![订阅视频合集](/images/project/OnO_Bilibili_Notifier/OnO_Bilibili_Notifier_03.webp)
:::

