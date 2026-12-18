---
title: "Coding持续集成自动部署Hexo博客"
slug: "coding-ci-hexo"
pubDate: 2020-07-30
updatedDate: 2025-08-24
description: "详细介绍使用 Coding 持续集成（Coding CI）自动化构建并部署 Hexo 静态博客的完整步骤，涵盖账号创建、仓库上传、CI 脚本方案与地区 SSH 异常处理经验。"
tldr: "通过配置 Coding CI 触发 Hexo 编译与推送，可省去本地生成静态文件步骤；若遇到特定区域 SSH 推送超时，可改用 HTTPS Token 认证方式规避。"
tags: ["HEXO", "网站"]
categories: ["技术"]
author: "唐瑞平"
canonical: "https://www.tangruiping.com/post/coding-ci-hexo/"
---

# Coding持续集成自动部署Hexo博客

> 发布：2020-07-30 · 更新：2025-08-24
> TL;DR：通过配置 Coding CI 触发 Hexo 编译与推送，可省去本地生成静态文件步骤；若遇到特定区域 SSH 推送超时，可改用 HTTPS Token 认证方式规避。
> 标签：HEXO、网站
> 分类：技术
> 原文：https://www.tangruiping.com/post/coding-ci-hexo/

>2020年9月新版Coding静态网站由腾讯云静态网站提供服务，因此是收费的，可参见《[Coding Pages 与腾讯云静态网站合并后变相为收费](https://www.tangruiping.com/post/coding-pages-website/)》
>
>看官网文档是支持`Jekyll，Hexo，Gatsby，Zola`预编译功能的，因此如果你现在用的是新版，不妨看看[官网文档](https://help.coding.net/docs/cd/static-website-v2.html#%E9%9D%99%E6%80%81%E7%BD%91%E7%AB%99%E9%83%A8%E7%BD%B2)的方案，而不是下面方案，虽然下面方案也适用Coding新版。

散了吧，[Coding都开始下线DevOps](https://coding.net/help/docs/admin/pay/price-adjustment.html)，因此强烈推荐使用《[Github Actions自动部署Hexo博客](https://www.tangruiping.com/post/github-actions-hexo/)》

### 流程介绍

前面写了一篇文章《[Github Actions自动部署Hexo博客](https://www.tangruiping.com/post/github-actions-hexo/)》，是可以通过Github本身自带的持续集成功能来处理hexo项目，从而免去了在本地执行这项操作，只需要在Github上编写Markdown文档即可实现自动部署到hexo博客。

~~这篇文章也是这个思路，但用的是coding自带的持续集成功能，那么跟《[Coding持续集成自动同步到GitHub](https://www.tangruiping.com/post/coding-sync-github/)》有什么区别呢？~~

~~区别还是有的，《Coding持续集成自动同步到GitHub》这篇文章用的还是需要在本地执行`hexo g`命令生成好后，再通过`git push`到`Coding Pages`仓库，从而触发coding的持续集成自动同步到`Github Pages`仓库。~~

~~这样，既可以通过coding的持续集成推送到coding pages仓库，再次触发coding pages的文件自动同步到github pages，就能做到一次更新完成两个`节点`的部署。~~

本教程直思路是在Coding中持续集成后部属到[Github](https://github.com)上，然后在通过[CloudFlare](https://www.cloudflare.com/zh-cn)来加速即可，因为之前Coding pages能用，还可以部属在Coding pages上，现在已经没有这个东西了，那么干脆一次性搞到Github上。那么为什么不直接用Github Actions的，毕竟Github的访问或多或少会存在点不方便啦。

### Coding申请与创建

首先注册Coding，需要验证你手机号，这点没有github方便（2024年现在Github也不方便了，强制启用F2A）。然后新建一个项目，选择项目模板为代码托管项目即可。

~~项目名称随意，项目标志我这里命名为`hexo-blog`，这个用来存放`hexo g`后生成的静态网页文件，如果你已经有了，则不需要再创建。~~

项目名称随意，项目标志我命名为`hexo-blog`，这个用来存放Hexo的必须文件。

~~然后点击`代码仓库`，快速初始化仓库，勾选`启用README.md`文件初始化仓库后进行初始化。点击代码仓库默认的就是你刚创建的这个仓库，点击右边靠上的克隆记住这一串地址`https://e.coding.net/你的coding用户名/项目名/仓库名.git`，后面repo的时候会用到。~~

然后点击`代码仓库`→`+创建初始化仓库`，仓库类型为`git仓库`，名称以英文的形式命名。勾选`启用README.md文件`，点击`完成创建`。回到刚才创建的代码仓库，右上角有一个`克隆/下载`，

![Coding 代码仓库创建页面截图](https://static-1252739229.file.myqcloud.com/trpic/coding-create.webp)

~~同样再次`新建代码仓库`，不需要新建项目了，仓库名称我这里为`hexo-source`，仓库类型为`GIT仓库`，勾选`启用 README.md 文件初始化项目`确认完成，这个是用来存放hexo的源文件，比如博客主题之类的hexo必须文件。~~

再次找到项目下的`项目设置`，在左下角，点击进入`项目与成员`→`菜单管理` ,全部都开启它，在继续点击左侧的`开发者选项`→`项目令牌`→`新建项目令牌`，令牌名称自己填写，过期时间自己酌情选择。

在代码仓库权限中为`hexo-blog`勾选`读写.推送至代码仓库`权限后新建令牌。记下令牌的`用户名`和`密码`。

### 上传代码

将Hexo源文件传入到你上面创建的仓库，源文件有如下文件和文件夹：

- scaffolds文件夹
- source文件夹
- themes文件夹
- _config.yml
- package.json
- package-lock.json

### 配置Coding持续集成

在`项目→持续集成→构建计划`中，找到右上角的`创建构建计划`点击后继续点击`自定义构建过程`，构建计划名称自己命名一个，代码仓库就选择你刚才创建的仓库，比如我上面创建的是`hexo-blog`，点击确定后，选择`文本编辑器`，复制下面代码粘贴上去。

```
pipeline {
  agent any
  stages {
    stage('检出') {
      steps {
        checkout([$class: 'GitSCM', branches: [[name: env.GIT_BUILD_REF]], userRemoteConfigs: [[url: env.GIT_REPO_URL, credentialsId: env.CREDENTIALS_ID]]])
      }
    }
    stage('环境') {
      steps {
        echo '构建中...'
        sh 'npm config set registry http://mirrors.cloud.tencent.com/npm/'
        sh 'npm install'
        sh 'node -v && npm -v'
        sh 'npm install -g hexo-cli'
        sh 'npm install hexo --save'
        sh 'npm install -g hexo-generator-searchdb'
        sh 'npm install -g'
        sh 'hexo -v'
        echo '构建完成.'
      }
    }
    stage('生产') {
      steps {
        echo '生产中...'
        sh 'hexo clean'
        sh 'hexo g'
        echo '生产完成.'
      }
    }
    stage('部署') {
      steps {
        echo '部署中...'
        dir('public') {
          sh 'ls'
          sh 'git init'
          sh 'git config user.name $USER_NAME'
          sh 'git config user.email $USER_EMAIL'
          sh 'git add -A'
          sh 'git commit -m "$GIT_COMMIT"'
          sh 'git push -u -f "$SYNC_GITHUB" master:master'
        }

        echo '部署完成'
      }
    }
  }
}
```

然后把视线继续移到右上角，点击保存。然后点击上方的`变量与缓存`，在这里进行配置，点击`+添加环境变量`，以此把下面三个都添加上，同时勾选保密，这样做在构建日志中不可见，提高安全性。

- 变量名：`USER_PROJECT`  默认值：`随便填写一个名称,可以是你的用户名`
- 变量名：`USER_EMAIL`  默认值：`填写你注册的邮箱吧`
- 变量名：`SYNC_GITHUB`  默认值：`https://用户名:token@github.com/用户名/仓库名.git`

上面中最后一行的默认值的用户名是你`Github的用户名`，token自己去[Github](https://github.com/settings/tokens)生成，仓库名是`Github的仓库名`。

如此一来，便大功告成了，如果仓库中包含了必备的hexo文件，则点击立即构建即可把生成好的HTML等文件推送到你的Github仓库。

---

下面的2个方案可以不用看了。


### 配置coding持续集成-方案1

配置`_config.yml`文件，也可以先配置好在上传，也可以在coding上修改。

```yaml
deploy:
  type: git
  repo: https://令牌用户名:访问令牌@e.coding.net/coding用户名/hexo-blog/hexo-blog.git
  branch: master
```

其中`e.coding.net/coding用户名/hexo-blog/hexo-blog.git` 就是上面申请hexo-blog仓库克隆中的地址，不过这里去掉`https://`加到@后面即可。



点击`持续集成`→`构建计划`→`自定义构建过程`，代码仓库选择`hexo-source`确定后，进入配置流程，选择`文本编辑器`贴入下面代码。此时，你在`hexo-source`更新文章会进行持续构建，然后push至`hexo-blog`仓库。代码如有复制不便，移步到 `https://gitee.com/ct2/web/blob/master/coding-ci-hexo.md` 

```
pipeline {
agent any
stages {
    stage('检出') {
      steps {
        checkout([$class: 'GitSCM', branches: [[name: env.GIT_BUILD_REF]],
                                            userRemoteConfigs: [[url: env.GIT_REPO_URL, credentialsId: env.CREDENTIALS_ID]]])
      }
    }
    stage('构建') {
      steps {
        echo '构建中...'
        sh 'node -v'
        sh 'npm install -g hexo-cli'
        sh 'npm install hexo --save'
        sh 'npm install -g hexo-generator-searchdb'
        sh 'npm install -g'
        echo '构建完成.'
      }
    }
    stage('测试') {
      steps {
        echo '单元测试中...'
        sh 'hexo clean'
        sh 'hexo g '
        echo '单元测试完成.'
      }
    }
    stage('部署') {
      steps {
        echo '部署中...'
        sh 'npm install hexo-deployer-git --save'
        sh 'hexo deploy'
        echo '部署完成'
      }
    }
  }
}
```


### 配置coding持续集成-方案2

在《[配置coding持续集成-方案1](https://www.tangruiping.com/post/coding-ci-hexo/#%E9%85%8D%E7%BD%AEcoding%E6%8C%81%E7%BB%AD%E9%9B%86%E6%88%90-%E6%96%B9%E6%A1%881)》中，缺点是token以明文形式在日志中输出，而coding是支持提供环境变量保密配置的。

过程如下，把下面代码替换上面中的代码，然后参考《[Coding持续集成自动同步到GitHub](https://www.tangruiping.com/post/coding-sync-github/#%E9%85%8D%E7%BD%AEcoding-ci)》中的 `配置Coding-Ci`这一小节，即可完成配置。

 ```
pipeline {
     agent {
        docker {
            registryUrl 'https://coding-public-docker.pkg.coding.net'
            image 'public/docker/nodejs:12'
        }
    }
  stages {
    stage('检出') {
      steps {
        checkout([$class: 'GitSCM', branches: [[name: env.GIT_BUILD_REF]], userRemoteConfigs: [[url: env.GIT_REPO_URL, credentialsId: env.CREDENTIALS_ID]]])
      }
    }
    stage('环境') {
      steps {
        echo '构建中...'
        sh 'npm config set registry http://mirrors.cloud.tencent.com/npm/'
        sh 'npm install'
        sh 'node -v && npm -v'
        sh 'npm install -g hexo-cli'
        sh 'npm install hexo --save'
        sh 'npm install -g hexo-generator-searchdb'
        sh 'npm install -g'
        sh 'hexo -v'
        echo '构建完成.'
      }
    }
    stage('生产') {
      steps {
        echo '生产中...'
        sh 'hexo clean'
        sh 'hexo g'
        echo '生产完成.'
      }
    }
    stage('部署') {
      steps {
        echo '部署中...'
        dir(path: 'public') {
          sh 'ls'
          sh 'git init'
          sh 'git config user.name $USER_NAME'
          sh 'git config user.email $USER_EMAIL'
          sh 'git add -A'
          sh 'git commit -m "$GIT_COMMIT"'
          sh 'git push -u -f "$USER_PROJECT" master:master'
        }
        echo '部署完成'
      }
    }
  }
}
 ```

USER_NAME=填写你的名称；
USER_EMAIL=填写你的邮件；
USER_PROJECT=https://子账号名:子账号的密码@项目地址，其实就是方案1中`_config.yml`配置文件中的 `repo:`的地址 `https://令牌用户名:访问令牌@e.coding.net/coding用户名/hexo-blog/hexo-blog.git`,此时你还可以删除`_config.yml`配置中的repo等字段。



### Coding代码托管SSH协议推送异常

博客最后一次文章更新已经是在半年前了，因这两天网站的SSL证书也到期了，上午才解决了SSL证书申请的问题，下午就遇见了Coding服务器的网络故障，就大半年更新一次，这么低频率的更新就刚好被我撞见。

因前两个月也更换了电脑，就一直没有配置相关的环境，有了昨日的证书更新，今天才有了点兴致去捣鼓这些。长时间没接触这些一种陌生有熟悉的感觉涌上心头，刚开始一直以为是自己的操作方法不对。后面还各种搜索，看了相关文章并没有解决问题。到后面我把coding的登录密码都修改了，此时web页面自动退出要求重新登录。

重新登录后才有了如下图所示，感情折腾了这么久，是官方的故障导致，但说是部分地区网络，机智如我立马切换网络试试，从电信切换为移动，而Git的命令行提示虽然有些许变化，但终究的错误还是一样的，大概结果都是`Connection reset by 81.69.155.167 port 22 fatal: Could not read from remote repository.`。

![Coding代码托管SSH协议推送异常](https://static-1252739229.file.myqcloud.com/trpic/coding-ssh-fault.webp)

虽然得到了官方的故障通知，但此时的我依旧是怀疑自己的问题，因为自己很久没有接触这玩意了，总感觉自己是哪里漏了一步所致，或者是Coding的策略变更而自己不知道。最终，随着时间的推进，问题自然而然的解决了，确实是Coding在这个地区的SSH协议推送异常所致。
