---
layout: default
title: "HappyWan 上架 TryAllAPI：45 秒一次成片，新增 Alibaba-video-3 分组"
description: "阿里巴巴 12 月 8 日发布的新一代视频生成模型 HappyWan，现已上架 TryAllAPI。本次同时上架标准版 和高速版 ，并新增 Alibaba-video-3 分组。"
---

# HappyWan 上架 TryAllAPI：45 秒一次成片，新增 Alibaba-video-3 分组

阿里巴巴 12 月 8 日发布的新一代视频生成模型 **HappyWan**，现已上架 TryAllAPI。本次同时上架标准版 `happywan` 和高速版 `happywan-prime`，并新增 **Alibaba-video-3** 分组。

> 系统公告：模型上架：happywan、happywan-prime，新增Alibaba-video-3分组

![TryAllAPI 系统公告：模型上架 happywan、happywan-prime，新增 Alibaba-video-3 分组](https://upload.maynor1024.live/file/1796787567326_01-tryallapi-happywan-announcement.png)

*TryAllAPI 系统公告时间线：最新一条为「模型上架：happywan、happywan-prime，新增Alibaba-video-3分组」。*

## 一、HappyWan 是什么

HappyWan 是阿里巴巴在 Wan 和 HappyHorse 两条视频模型线的基础上，由 ATH 多模态生成实验室全新打造的全能参考（All-in-One）视频生成模型。它的目标是让 AI 视频从“生成一个镜头”走向“一次成片”。

官方总结的四个亮点：

- 单次直出 45 秒视频
- 支持最多 70 个全模态参考输入
- 力求准确还原真实世界，皮肤、材质、微表情都清晰可见
- 覆盖数十种语言与方言，支持按时间戳精准编辑

## 二、核心能力

### 1. 45 秒直出，一次成片

单次可生成 2 到 45 秒的视频，可以指定整数秒，也可以用智能时长，由模型根据参考素材和剧情自动推荐合适的时长。一段 150 字的口播、一支舞蹈 MV、一场重头戏，都可以一次生成完整。在长视频里，模型会按叙事逻辑编排镜头，切换景别或机位时保持人物和场景一致。

### 2. 最多 70 个参考素材

一次生成最多可以传入 70 个参考输入，包括 50 张图片、10 段视频和 10 段音频。人物设定、场景、风格、运镜、配乐可以一次性交给模型。简笔构图、预演站位图、白模视频也能用来控制构图、走位和运镜。

### 3. 多种生成方式

支持文生视频、图生视频（首帧、尾帧、首尾帧）、参考生视频、视频编辑和视频延长。输出分辨率支持 480P、720P 和 1080P，宽高比支持 16:9、4:3、1:1、3:4、9:16、21:9，也可以自适应。

### 4. 真实质感与复杂动作

人物皮肤保留纹理，不会统一磨皮成“AI 脸”；丝绸、皮革、金属等材质在光线下各有表现；打斗、体育等高动态场景中的动作也更连贯。

### 5. 多语言音画

支持普通话、英语、日语、韩语、西班牙语、葡萄牙语、德语、法语、印地语等数十种语言与方言，角色台词、背景音乐和画面文字都能呈现，方便一条内容面向多个地区分发。

### 6. 精准编辑

可以指定时间戳修改某个镜头或动作，不影响其余内容；在长时长、多镜头、快切的场景里，也能识别并替换画面中的多个主体。

## 三、标准版和高速版怎么选

| 模型 | 定位 | 所在分组 |
| --- | --- | --- |
| `happywan` | 标准版 | Alibaba-video-2、Alibaba-video-3 |
| `happywan-prime` | 高速版，能力与标准版对齐，生成速度更快 | Alibaba-video-3 |

![TryAllAPI 模型广场搜索 happywan，显示 happywan 和 happywan-prime](https://upload.maynor1024.live/file/1796787544413_02-tryallapi-happywan-plaza.png)

*模型广场搜索 happywan：同时列出标准版 happywan（$0.0194/秒）和高速版 happywan-prime（$0.0216/秒）。*

高速版 `happywan-prime` 的能力与标准版一致，区别在于任务完成速度更快，适合对出片速度有要求的场景。它目前只在新增的 Alibaba-video-3 分组中提供。

![happywan 模型详情的分组价格：Alibaba-video-2 与 Alibaba-video-3](https://upload.maynor1024.live/file/1796787550966_03-tryallapi-happywan-detail.png)

*happywan 详情页「分组价格」：Alibaba-video-2 为 $0.0194/秒，Alibaba-video-3 为 $0.0216/秒，按视频时间计费。*

![happywan-prime 模型详情的分组价格：仅 Alibaba-video-3](https://upload.maynor1024.live/file/1796787552173_04-tryallapi-happywan-prime-detail.png)

*happywan-prime 详情页「分组价格」：只提供 Alibaba-video-3 分组，$0.0216/秒。*

## 四、关于新增的 Alibaba-video-3 分组

本次上架同时新增了 Alibaba-video-3 分组，`happywan` 和 `happywan-prime` 都可以在这个分组中调用。另外，系统此前通知 Alibaba-video-2 分组将在 2026 年 12 月 9 日早上 9 点上调价格。各分组的具体价格请以模型广场显示为准。

## 五、如何开始使用

1. [注册 TryAllAPI 账号](https://tryallapi.com/register?aff=5A6A)

   ![TryAllAPI 用户注册页](https://upload.maynor1024.live/file/1796787568675_05-tryallapi-register.png)

   *第 1 步：打开注册链接，填写用户名、密码和邮箱，获取验证码后点击「注册」。*
2. 登录后充值额度
3. 在控制台生成 API Key，调用时使用 Alibaba-video-3 分组（`happywan` 也可以使用 Alibaba-video-2 分组）
4. 调用 `happywan` 或 `happywan-prime` 开始生成视频

👉 立即注册体验：[https://tryallapi.com/register?aff=5A6A](https://tryallapi.com/register?aff=5A6A)
