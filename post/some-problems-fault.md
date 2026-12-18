---
title: "本站长久未更新后积累的一些问题和故障"
slug: "some-problems-fault"
pubDate: 2022-10-05
updatedDate: 2024-08-24
description: "记录博客长期未更新后集中暴露的故障与处理方案，包括 LeanCloud 国际版停服导致 Valine 评论失效、Cloudflare CDN 与网易对象存储配置问题以及 Coding 持续集成停用后的 GitHub Actions 迁移。"
tldr: "博客久未维护主要遇到四类故障：Valine 因 LeanCloud 国际版服务调整失效、Cloudflare 线路波动、网易对象存储异常，以及将自动化部署全面切换为升级 Node 14+ 后的 GitHub Actions。"
tags: ["网站", "CDN"]
categories: ["技术"]
author: "唐瑞平"
canonical: "https://www.tangruiping.com/post/some-problems-fault/"
---

# 本站长久未更新后积累的一些问题和故障

> 发布：2022-10-05 · 更新：2024-08-24
> TL;DR：博客久未维护主要遇到四类故障：Valine 因 LeanCloud 国际版服务调整失效、Cloudflare 线路波动、网易对象存储异常，以及将自动化部署全面切换为升级 Node 14+ 后的 GitHub Actions。
> 标签：网站、CDN
> 分类：技术
> 原文：https://www.tangruiping.com/post/some-problems-fault/

差几天就一年没有新写文章了，虽然偶尔会对其他文章做做更新，但时隔上次更新文章也已将近三月有余。下面简单记录一下这段时间以来所遇到的一些问题。

### Valine评论问题

2022年8月1日起LeanCloud宣布国际版的域名不再为中国大陆的IP提供访问服务，尽管7月份就有邮件通知我了，只是觉得有些力不从心，没前两年的那种倒腾精神，不能评论就不能评论吧，于8月16日干脆关闭了评论。也就不再为此寻找其他方案来解决了。当然如果今后有精力或许会考虑其他方案来解决评论问题。

### Cloudflare问题

因本站一直采用多CDN部署，电信访问Cloudflare的速度还不错，故此电线线路一直都是走[Cloudflare](https://dash.cloudflare.com)。同时本站又启用了[Service Worker](https://www.tangruiping.com/post/service-worker-hexo/)，自己访问即便有故障也不一定能在浏览器中体现的出来，所以直到昨天偶然才发现Cloudflare出现了问题，显示为`ERR_SSL_VERSION_OR_CIPHER_MISMATCH`，为此我还以为是自己浏览器的问题或者本地城域网的问题，又特意去看了[Cloudflare的系统状态](https://www.cloudflarestatus.com)，虽然有不少节点显示 `Re-routed`，继续下拉还显示各种维护通知，想着或许是因为此原因？无奈等到今天还是这样，看来并非Cloudflare的节点故障。于是在`Cloudflare中的网站一栏→SSL/TLS→边缘证书→禁用通用 SSL`中把证书禁用了，禁用等同于删除原来的证书，稍等十秒钟又重新启用，让Cloudflare自动申请证书，不到5分钟都自动配置好了，一看证书的验证者有变化了，先前的是`Cloudflare, Inc.`，现在的验证者是`Google Trust Services LLC`，并不清楚这个期间发生了什么，是不是Cloudflare的证书泄露不在被信任啥的，总之这个问题通过重新配置证书解决了。


### 网易对象存储

网站的小部分静态资源是存储在网易的对象存储中，等我把上面Cloudflare的问题解决后，强制跳过缓存刷新本站发现排版错乱，发现是部分静态资源不能加载，于是登录网易数帆的控制台一看，对象存储的页面我都进不去，以为是不支持火狐浏览器，换成edge也不行，也懒得找原因，估计是不免费提供服务或者是网易的故障原因吧。于是乎干脆把资源迁移到腾讯云的对象存储，用腾讯CDN来分发好了。

说道云服务商，或许是今年大环境不好加速了云服务商的各种免费服务。就拿腾讯云来说，老用户还是有免费10GB的CDN国内流量，但从10月份开始也改为手动领取了。之前腾讯的云函数等相关环境也不在提供免费版了，什么日志服务也是如此。

10月5日发现此问题，6日就已经解决了这个问题，ε=(´ο｀*)))唉又白折腾一次。

### Coding持续集成

之前我采用的方案是本地的文章上传到Coding，通过Coding自动构建Hexo环境持续集成输出到Coding的仓库，然后同步到Github的仓库，但今天发现把文章提交到Coding后，虽然Coding帮我自动构建完成并成功输出到另一个Coding仓库，但没法自动触发同步到Github仓库。

细细想来或许是因为现在Coding只能同时进行一个任务的原因，导致无法触发吧？但按理来说不应该第一个任务结束了以后再出发第二个同步任务吗？总是之前都没有问题，现在没法使用了。于是干脆就一步到位吧，直接在构建环境的时候HEXO直接输出到Github仓库好了。之前没有这么做是因为Coding page用着还不错，找到了好的IP节点固定后国内访问速度是很快的，因此才来了这么一个转折方案。

嗯，对了，上一次在7月19号的时候因为[Coding的推送问题](https://www.tangruiping.com/post/coding-ci-hexo/#coding%E4%BB%A3%E7%A0%81%E6%89%98%E7%AE%A1ssh%E5%8D%8F%E8%AE%AE%E6%8E%A8%E9%80%81%E5%BC%82%E5%B8%B8)导致无法成功，害得我折腾了大半天。

因coding下线DevOps，于2025年8月24日已经弃用此方案，继续使用《[Github Actions自动部署Hexo博客](https://www.tangruiping.com/post/github-actions-hexo/)》来处理，长时间不弄这些，今天都花了2个小时来解决，然后继续更新一下之前的文章，比如Github Actions的文章node版本就需要升级到14x，之前是10x，不更新的话就无法使用。
