## 概述

FastLib 是一个整合了常用主流开源项目的 Android 快速搭建UI库, 其中包含 Retrofit、RxJava 、RxAndroid、RxLifecycle等三方库, 并且提供较多的基础Activity与Fragment如快速搭建微信类tab+fragment 的FastMainActivity、快速搭建包含TitleBar的FastTitleActivity及FastTitleFragment、快速搭建列表刷新的FastRefreshLoadActivity及FastRefreshLoadFragment，并提供快速配置Retrofit相关功能解决添加统一请求header及多url等常见功能。FastLib 只是一个快速搭建UI及网络请求的库，是常用三方库的一个封装集合,可以在此基础上做MVP、MVVM等框架的扩展。
该wiki是基于2.2.12版本编写,后期重大变更会同步更新。

## 主要功能

* 基于Retrofit2.x及RxJava2.x的网络请求封装、网络请求与生命周期绑定、快速观察者、快速loading观察者、快速返回常用错误
* 常用功能库二次封装方便调用:Glide加载图片封装、TabLayout+ViewPager Fragment切换封装、Logger日志打印封装
* 多种常用界面布局:标题+多状态+下拉刷新+列表、标题+ViewPager等方便快速创建常用布局增加layout复用
* Fragment 懒加载封装
* 快速实现Activity滑动返回、下拉刷新加载更多、沉浸式等