---
title: "想用Claude但是门槛太高，可以试试中转站"
date: 2026-12-14
author: yolobbx
category: tools
description: "不想折腾海外信用卡和账号风控，在 Mac 上通过银河录像局旗下中转站 APINebula 接入 Claude Code：三步配置好，带模型测智商监测、团队管理以及对公开发票。"
---

之前在[《用 Claude Code 一周的一些心得》](/posts/claude-code-tips/)里聊过，国内用 Claude Code，卡住大多数人的不是配置有多难，而是海外信用卡和账号环境那几关。绕开这些麻烦最省事的办法就是走中转站。

那篇里我也提醒过，以前在淘宝买过个人搭的小中转，用着用着站长跑路，余额直接清零。所以后来挑中转站，我首先看它是不是正经团队在做。最近在用的 [**APINebula**](https://apinebula.cc/)，本身是老牌平台[银河录像局](https://nf.video)（`nf.video`）的子站。银河录像局从 2019 年做到现在，公司主体在运营，不是个人或小作坊搭出来玩票的那种站点，充额度用着心里会稳很多。

下面结合我自己在 Mac 上的配置过程，简单说说怎么接上，顺带看看它几个比较实用的功能。

---

## 一、为什么试试 APINebula

除了背景更靠谱，用下来我觉得有三个点比较实在。

### 1. 公开的「模型监测」页面，不怕掺水换模型

用第三方中转站，很多人心里都会犯嘀咕：后台会不会偷偷换成便宜小模型，或者模型降智了？

APINebula 直接挂了一个公开的[模型生成效果监测页](https://iq.apinebula.ai/)，每隔 20 分钟用固定题库跑一轮测试，把最近 50 轮的完成率、单轮耗时和输出速度（TPS）实时公开出来。每次生成的 HTML/SVG 作品和源码都可以直接点开比对。是不是稳定、输出有没有缩水，翻一下记录自己就能看出来。

![APINebula 模型生成效果监测页面：每 20 分钟自动测一次，公开最近 50 轮完成率、输出速度与生成作品](./images/01-model-iq.png)

### 2. 带团队管理，多人分着用不乱

以前几个人合用一套 API，往往是把同一把 Key 到处转发，谁用了多少完全算不清。APINebula 后台自带团队管理功能。管理员拉人进团队后，可以直接在后台调整团队总预算，或者给每个成员单独设每月预算。大家各自创建自己的子令牌来用，费用统一从管理员钱包扣，各人的消耗记录也能分开查。

![APINebula 团队管理页：支持邀请成员、分设每月预算，以及进入发票管理](./images/02-team-management.png)

### 3. 支持签合同、对公转账和开增值税发票

个人玩玩可以用支付宝按需充值，如果是工作室或公司项目要用，走个人报销往往很麻烦。这家有专门的企业采购通道，大额采购可以签正式采购合同、走对公银行账户转账；平时后台消费也可以直接申请开具增值税普通发票或专用发票，电子发票一般 1 个工作日发到邮箱。

![APINebula 企业采购 FAQ：支持开具增值税普通/专用发票与对公转账](./images/03-enterprise-invoice.png)

---

## 二、Mac 上三步配置好 Claude Code

按 [APINebula 官方 CLI 教程](https://docs.apinebula.ai/docs/cli/claude-code)，Mac 端走完下面三步就能开始对话。

### 第一步：装好 Claude Code CLI

先确认 Mac 上有 Node.js（需要 22 及以上版本），打开「终端」安装 CLI：

```bash
npm install -g @anthropic-ai/claude-code
claude --version
```

能正常吐出版本号就行。要是提示权限不够，命令前面加 `sudo` 再跑一遍。

### 第二步：在控制台拿一个 API 令牌

登录 APINebula 后台，点进左侧的「令牌管理」，再点右上角的「添加令牌」：

- 分组选文档里指定好的 `Claude Code全球高防`
- 「模型可用列表」留空，不用填白名单

提交后回到列表点复制，拿到的就是以 `sk-` 开头的那串密钥。

![APINebula 令牌管理页：添加令牌并选择 Claude Code全球高防 分组后复制密钥](./images/04-token-management.png)

### 第三步：写入本地配置文件 `~/.claude/settings.json`

Claude Code 在 Mac 上的配置固定放在 `~/.claude/settings.json`。直接在终端执行下面三行，没有的话系统会自动建出来并打开：

```bash
mkdir -p ~/.claude
touch ~/.claude/settings.json
open -e ~/.claude/settings.json
```

把下面这段填进去，把 `你的API_KEY` 换成刚刚复制的那串密钥保存。`ANTHROPIC_BASE_URL` 照抄文档里的 `https://img-api.apinebula.cc` 就行，末尾不要加 `/v1`：

```json
{
  "env": {
    "ANTHROPIC_AUTH_TOKEN": "你的API_KEY",
    "ANTHROPIC_BASE_URL": "https://img-api.apinebula.cc"
  },
  "includeCoAuthoredBy": false
}
```

保存后重新开一个终端窗口，切到你的工作目录，输入 `claude` 就可以用了。

---

## 三、怎么看有没有接通，以及怎么对账

配完之后顺手验证一下很简单。终端里跑起 `claude`，发一句 `hi` 能正常回你话，没报连接 Anthropic 官方失败，说明链路已经通了。想再确认一下，进后台的「数据看板」就能看到当天的花费、请求次数和 Token 总量。

![APINebula 数据看板：查看当日花费、请求次数与 Token 总量](./images/05-console-dashboard.png)

我自己在 Mac 上发了两句短测试，看板上显示一共 3 次请求（多出来的一次是 Claude Code 自动用来生成对话标题的后台调用），合计扣了 `¥0.32`。点进左侧「使用日志」把某一条记录展开，里面连输入、输出、缓存写入的 Token 数，还有人民币单价乘分组倍率的完整算式都写出来了，首轮为啥多扣了三毛钱、分别扣在哪个部分，都能自己算清楚。

![APINebula 使用日志：展开单条记录可看到 Token 明细与人民币计算过程](./images/06-usage-log.png)

---

用下来配置其实没几步。有银河录像局这么多年老平台做背书，加上模型监测和团队开票这些配套，不管个人写代码还是小团队分摊报销，都能省不少心。按我自己的习惯，新用一家站还是先充小额跑通流程，用顺了再慢慢加。Windows 和 Linux 的命令在 [APINebula 帮助文档](https://docs.apinebula.ai/docs/cli/claude-code) 里也都有，需要的话可以直接对照着来。
