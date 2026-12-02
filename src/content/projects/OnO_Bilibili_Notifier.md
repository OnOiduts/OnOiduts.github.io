---
name: OnOB站通知订阅工具
cover: /images/project/OnO_Bilibili_Notifier/OnO_Bilibili_Notifier_cover.webp
created: "2026-09-17T23:35:19+08:00"
updated: "2026-12-01T12:36:42+08:00"
tags: [直播通知, 工具, 消息推送, B站]
summary: 一个跑在自己电脑上的订阅提醒机器人：B 站 UP 主开播 / 投稿 / 发动态 / 置顶评论更新，或微博发新内容时，自动往指定的 QQ 群推一张卡片。
featured: true
links:
  - name: Github仓库页面
    url: "https://github.com/OnOiduts/OnO_Bilibili-Notifier"
linksPos: top
---
# 前言
:text[在写本篇项目描述的时候，]{size="lg"}:text[当前项目版本为：V2.4.2]{color="#ffbb00" size="lg"}
:text[可能之后还会添加新功能或者进行其他版本维护]{size="lg"}
:text[并不能作为100%的参考来源]{color="#fe2020" size="xxl"}
:text[本篇只用来描述项目的主要功能]{size="lg"}

# 这是什么？
这是由:text[**OnOiduts工业**]{color="#00bfff" size="xl"}所制作的:text[B站消息通知器]{color="#00bfff" size="xl"}
涵盖了:text[直播提醒]{color="#ff94d2" size="xl"}、:text[动态推送]{color="#ff94d2" size="xl"}、:text[视频推送]{color="#ff94d2" size="xl"}、以及:text[置顶动态的置顶评论推送]{color="#ff94d2" size="xl"}
近期还加了:text[微博的消息推送]{color="#ff0000" size="xl"}

#  它是怎么诞生的
最开始，是因为万子姐因为:text[**某些原因**]{color="#575757"}离开舰长群后，群里就没人提醒万子姐开播了
同时那个时期我也在使用各种第三方的QQ机器人来搞开播提醒
:text[可是QQ老是在风控我的账号，还封过一段时间]{color="#ff8080"}
于是我打算借助:text[AI的力量]{color="#00bd0d"}来协助我，搞一个来自于[:text[QQ开放平台]{color="#2e74ff" size="xl"}](https://q.qq.com/#/)的官方机器人
这样既不用登录QQ号，也不用担心还要被QQ官方风控
正好那段时间我一直在用[:text[腾讯元宝]{color="#00b30c" size="xl"}](https://yuanbao.tencent.com/chat)
对于新出现的:text[专家模式]{color="#00b30c" size="xl"}，也就是:text[Hy4预览版]{color="#00b30c" size="xl"}模型产生了好奇
所以就开始执行我的想法
:text[我想知道，]{size="xl"}:text[它到底能做到什么样子？]{color="#ff5757" size="xxl"}

# 我要怎么使用它？
可以点击该页面顶部:text[**【Github仓库页面】**]{size="xl"}了解相关内容

# 功能展示

## 第一次使用机器人
启动机器人程序的时候，会给你开一个前端页面方便你操作
![概况页面](/images/project/OnO_Bilibili_Notifier/OnO_Bilibili_Notifier_03.webp)
第一次使用的时候页面会有提醒的消息让你去填写或者登录对应的内容
你可以点击消息条快速的跳转到对应位置进行这些操作
也可以根据下面的内容去填写或者对应的内容

## 添加凭据和平台cookie🍪
![导航栏](/images/project/OnO_Bilibili_Notifier/OnO_Bilibili_Notifier_01.webp)
导航栏位于整个页面的左侧位置，方便跳转到各个板块去进行其他操作
点击导航栏的【凭据】跳转到对应页面
可以进行QQ凭据和Cookie的填写与登录
:::gallery{dl="0"}
![QQ机器人凭据](/images/project/OnO_Bilibili_Notifier/OnO_Bilibili_Notifier_gallery_01.webp)
![Cookie登录](/images/project/OnO_Bilibili_Notifier/OnO_Bilibili_Notifier_02.webp)
:::

## 添加订阅

### 前期准备
添加订阅前需要把【已经配置好的机器人】给拉到所需要的群内
群主需要点击【机器人-设置】页面
点击【机器人主动在群聊内发言】开关
以及你自己或者是注册QQ开放平台机器人的账户
需要在【机器人-设置】页面点击【机器人权限设置】
打开【允许主动发送消息】开关
至此，机器人已经能主动的在群内发送消息推送了
![群主需要把中间两个的开关打开（上面是主动消息推送，下面是方便开播@全体成员）](/images/project/OnO_Bilibili_Notifier/OnO_Bilibili_Notifier_05.webp)
在群内`@机器人 测试`
可以查看是否对应权限已开启，并且自动登记群
![交互正常提示](/images/project/OnO_Bilibili_Notifier/OnO_Bilibili_Notifier_04.webp)
之后就能在面板上看到该群，用来执行其他相关操作

#### 补充——@全体成员
> 目前@全体成员只给开播推送做了@全体的开关，并且不是每个群分开的独立功能
<br>也就是说@全体的开关影响全部开了开播推送的群聊是否在推送时@全体成员

如果需要@全体成员的功能
则需要并且群主需要点击【机器人-设置】页面点击【设为管理员】开关
并且在【机器人-设置】页面里
把【机器人管理员权限设置】内的【撤回成员消息】和【移除群成员】功能关闭
以防万一出现别的什么问题导致损坏群内正常消息
至此机器人就只有了@全体成员的功能

> @全体功能目前QQ开放平台所给的次数是机器人只能一天@一次全体成员
<br>虽然有点鸡肋，但是总比以前完全没有强

### 添加订阅
点击导航栏的【订阅】板块
再点击页面上方导航栏的【添加订阅】
即可选择群聊来订阅相对应的UP主或者视频合集
消息订阅类型我们放在后面再展开聊
> 订阅UP主的同时如果该UP主有微博账号也可以填写链接或者UID一起订阅

:::gallery{dl="0"}
![添加订阅](/images/project/OnO_Bilibili_Notifier/OnO_Bilibili_Notifier_06.webp)
![示例](/images/project/OnO_Bilibili_Notifier/OnO_Bilibili_Notifier_07.webp)
![订阅视频合集](/images/project/OnO_Bilibili_Notifier/OnO_Bilibili_Notifier_08.webp)
:::

### 查看已经订阅的内容
点击导航栏的【订阅】板块
再点击页面上方导航栏的【群与订阅】
即可看见所对应的群关注了订阅了哪些内容
默认群卡片视图应该是条状的，也可以改成方形卡片
:::gallery{dl="0"}
![方形卡片](/images/project/OnO_Bilibili_Notifier/OnO_Bilibili_Notifier_09.webp)
![条形卡片](/images/project/OnO_Bilibili_Notifier/OnO_Bilibili_Notifier_10.webp)
:::
不管是哪一种，反正展开后都是以下的样子

#### B站消息订阅内容
![B站](/images/project/OnO_Bilibili_Notifier/OnO_Bilibili_Notifier_11.webp)
上面的图是该UP主没有绑定微博账号的样子
所以就只能调整和B站有关的消息订阅内容
我们可以看到分四个类型：直播、视频、动态、置顶评论
直播：检测到该UP主开播时就会往群里发消息
:::gallery{dl="0"}
<img src="/images/project/OnO_Bilibili_Notifier/OnO_Bilibili_Notifier_12.webp" alt="开播推送">
<img src="/images/project/OnO_Bilibili_Notifier/OnO_Bilibili_Notifier_13.webp" alt="下播推送">
:::
> 不光开播的时候会有提醒，默认下播的时候也会有提醒
<br>这个可以去设置-通用-提醒开关里面进行调整

视频：检测到该UP主新视频投稿就会往群里发消息
动态：检测到该UP主发布了新动态（包含转发动态）就会往群里发消息
:::gallery{dl="0"}
<img src="/images/project/OnO_Bilibili_Notifier/OnO_Bilibili_Notifier_14.webp" alt="B站动态推送消息">
<img src="/images/project/OnO_Bilibili_Notifier/OnO_Bilibili_Notifier_15.webp" alt="推送的图片点开后是原比例图片">
:::
> 如果同时开启了动态提醒和视频提醒，根据b站目前逻辑
<br>新视频更新时，动态推送新投稿优先级高于视频页出现新投稿的速度
<br>所以也就是说基本上动态推送完新投稿，视频基本就不再推送新投稿提醒了

置顶评论：此置顶评论并非彼置顶评论，实际情况是
"检测到该UP主的【置顶动态】的【置顶评论】时就会往群里发消息"
![置顶动态的置顶评论推送](/images/project/OnO_Bilibili_Notifier/OnO_Bilibili_Notifier_16.webp)
> 该功能目前的消息推送逻辑是：必须【置顶评论】是UP本人的评论
<br>当时搞这个检测也就是为了用于像【星瞳_Official】这类
<br>有个固定位置类似于【瞳瞳空间】这种的来分享日常的地方
<br>所以这个功能就是为此设计的

#### 微博消息订阅内容
而如果该UP主绑定了微博账号，则看到的样子应该是这样的
:::gallery{dl="0"}
<img src="/images/project/OnO_Bilibili_Notifier/OnO_Bilibili_Notifier_17.webp" alt="B站通知页面">
<img src="/images/project/OnO_Bilibili_Notifier/OnO_Bilibili_Notifier_18.webp" alt="微博通知页面">
:::
你会发现，在该UP主的昵称右边，多了一个切换按钮
点击对应的位置则会切换到对应平台的消息订阅设置页面
我们可以看到正对于微博，又有两个消息推送类型
分别是普通推送和转发推送
普通推送：检测到该UP主微博更新原创内容就会往群里发消息
转发推送：检测到该UP主微博更新转发内容就会往群里发消息
> 从订阅页面添加订阅的时候是没有功能选择的，因为默认的是只开【普通推送】
<br>（因为转发很吵啊...）如果你还是想要转发内容也推送，你可以自己到这个页面手动打开

#### 合集消息订阅内容
有个一直没说的东西，那就是视频合集订阅
比如，有个人有个固定的合集更新相关的内容
你也可以订阅，订阅后也能在群卡片展开后的UP主和合集选项里选择合集查看该群所订阅的视频合集
![B站视频合集订阅页面](/images/project/OnO_Bilibili_Notifier/OnO_Bilibili_Notifier_19.webp)

##### 补充——专属文案
相信你已经看见了，在UP订阅卡和合集订阅卡右侧有一个【专属文案】
里面可以写特定的推送文本，之后推送的文本就会照着所编辑的内容去发送
:::gallery{dl="0"}
![UP主专属推送文案页面](/images/project/OnO_Bilibili_Notifier/OnO_Bilibili_Notifier_20.webp)
![示例1](/images/project/OnO_Bilibili_Notifier/OnO_Bilibili_Notifier_21.webp)
![视频合集专属推送文案页面](/images/project/OnO_Bilibili_Notifier/OnO_Bilibili_Notifier_22.webp)
![示例2](/images/project/OnO_Bilibili_Notifier/OnO_Bilibili_Notifier_23.webp)
:::

# 结语
这就是目前的主要功能展示以及演示了
部分更多内容可以前往Github仓库查看
不出以外的话之后也许还会更新本项目页面内容描述的