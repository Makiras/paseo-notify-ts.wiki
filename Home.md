# Paseo Notifier 文档

Paseo Notifier 将任务结果发送到指定群组或通知服务，并为临时故障提供有预算的自动恢复。配置入口在「设置 → 插件 → Paseo Notifier」，分别提供「通知管理」「自动恢复与继续」「会话清理」三个入口。

第一次使用，按「安装与更新 → 快速上手 → 选择一个渠道」阅读。已经完成配置，可以直接进入对应功能页。

## 入门与日常操作

| 页面                                              | 解决的问题                                      |
| ------------------------------------------------- | ----------------------------------------------- |
| [安装与更新](https://github.com/Makiras/paseo-notify-ts/wiki/Installation-and-updates)         | GitHub 安装、网页终端更新、本地源码和安装包更新 |
| [快速上手](https://github.com/Makiras/paseo-notify-ts/wiki/Quick-start)                        | 注册接收目标、保存凭据、选择默认渠道和测试      |
| [版本与更新检查](https://github.com/Makiras/paseo-notify-ts/wiki/Updates-and-releases)         | 正式 Release、自动检查和手动安装                |
| [设置与凭据](https://github.com/Makiras/paseo-notify-ts/wiki/Settings-and-credentials)         | 一键保存、草稿保留、失败重试和并发编辑          |
| [运行状态与排错](https://github.com/Makiras/paseo-notify-ts/wiki/Activity-and-troubleshooting) | 取消恢复、重投通知、查看日志与常见问题          |

## 功能说明

| 页面                                          | 内容                                                 |
| --------------------------------------------- | ---------------------------------------------------- |
| [通知渠道](https://github.com/Makiras/paseo-notify-ts/wiki/Channels)                       | 九种平台的地址、Token 与接收目标填写方法             |
| [通知事件与内容](https://github.com/Makiras/paseo-notify-ts/wiki/Notifications)            | 完成、恢复、失败、权限通知，回复摘要与投递重试       |
| [消息模板与 Pattern](https://github.com/Makiras/paseo-notify-ts/wiki/Message-templates)    | 默认模板、内置占位符、正则提取、示例和预览           |
| [通知去向与继承](https://github.com/Makiras/paseo-notify-ts/wiki/Notification-routing)     | Host、工作区与会话的入口、多选、继承和关闭通知       |
| [定时任务](https://github.com/Makiras/paseo-notify-ts/wiki/Scheduled-tasks)                | 给 Schedule 绑定固定渠道，区分 Schedule 与 Heartbeat |
| [自动恢复](https://github.com/Makiras/paseo-notify-ts/wiki/Automatic-recovery)             | 可重试异常、次数与时间预算、停止条件                 |
| [AI 复核](https://github.com/Makiras/paseo-notify-ts/wiki/AI-review)                       | 自动恢复的可选步骤：独立 AI 判断是否继续             |
| [跨 Host 导入导出](https://github.com/Makiras/paseo-notify-ts/wiki/Configuration-transfer) | 复制配置、选择是否迁移凭据、理解合并结果             |

## 通知平台

[通用 Webhook](https://github.com/Makiras/paseo-notify-ts/wiki/Channel-Webhook) · [飞书 / Lark](https://github.com/Makiras/paseo-notify-ts/wiki/Channel-Feishu) · [企业微信](https://github.com/Makiras/paseo-notify-ts/wiki/Channel-WeCom) · [Telegram](https://github.com/Makiras/paseo-notify-ts/wiki/Channel-Telegram) · [钉钉](https://github.com/Makiras/paseo-notify-ts/wiki/Channel-DingTalk) · [Bark](https://github.com/Makiras/paseo-notify-ts/wiki/Channel-Bark) · [ntfy](https://github.com/Makiras/paseo-notify-ts/wiki/Channel-ntfy) · [Slack](https://github.com/Makiras/paseo-notify-ts/wiki/Channel-Slack) · [Discord](https://github.com/Makiras/paseo-notify-ts/wiki/Channel-Discord)

## 技术参考

| 页面                                         | 内容                                          |
| -------------------------------------------- | --------------------------------------------- |
| [架构](https://github.com/Makiras/paseo-notify-ts/wiki/Architecture)                      | 客户端、宿主回调、路由、恢复与投递的职责      |
| [飞书卡片与后续扩展](https://github.com/Makiras/paseo-notify-ts/wiki/Feishu-cards-design) | 已实现的内置卡片，以及自定义模板与交互规划    |
| [存储与可靠性](https://github.com/Makiras/paseo-notify-ts/wiki/Storage-and-reliability)   | 状态文件、预算、去重、重启与不确定回执        |
| [配置参考](https://github.com/Makiras/paseo-notify-ts/wiki/Configuration-reference)       | 字段、默认值、范围和绑定结构                  |
| [Webhook 协议](https://github.com/Makiras/paseo-notify-ts/wiki/Webhook-protocol)          | JSON、签名、请求头、回执与幂等处理            |
| [宿主能力与限制](https://github.com/Makiras/paseo-notify-ts/wiki/Host-limitations)        | 界面扩展、任务列表、事件遗漏与原子操作边界    |
| [开发、CI 与文档维护](https://github.com/Makiras/paseo-notify-ts/wiki/Development-and-CI) | 检查、构建、打包、GitHub Actions 与 Wiki 发布 |

## 范围

目前只发送通知，不处理 Bot 回复，不注册小米 / 华为推送。任务调度由 Paseo 负责。自动恢复、AI 复核、最终回复摘要和子代理通知默认关闭。

会话管理：[会话清理与删除](https://github.com/Makiras/paseo-notify-ts/wiki/Session-cleanup)提供当前会话删除和归档列表选择删除，均需二次确认。
