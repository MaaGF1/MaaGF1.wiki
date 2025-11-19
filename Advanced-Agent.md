# Agent指南

&emsp;&emsp;本篇文章用于说明如何启用MaaGFL中的Agent功能，当前实现了如下接口：

1. 外部通知；
2. 看门狗；
3. [窗口优化](#42-窗口优化)。

&emsp;&emsp;Release版本中对应的Agent将会以名为`maa_agent.exe`的后台程序独立运行，可以在任务管理器中查看。

## 一、快速开始

&emsp;&emsp;本节内容将讲述如何配置外部通知，并将其配置到Maa中。

### 1.1 配置文件

&emsp;&emsp;MaaGFL中的Agent部分需要修改配置文件`agent/agent.conf`，其默认内容如下：

```conf
##### Section I : External Notification

# Wechat || Telegram
Default_ExtNotify=Wechat

# Telegram Bot Token
Bot_Token=
# Telegram Chat ID
Chat_ID=
# Wechat Bot Webhook
Webhook_Key=

##### Section II : Watchdog

# Watchdog check interval in seconds (default: 5.0)
# Recommended range: 0.5 - 3600 seconds
WD_Interval=5.0
```

其中：

1. `Default_ExtNotify`用于指定外部通知接口，选填`Telegram`或`Wechat`；
2. (可选)`Bot_Token`为Telegram Bot Token；
3. (可选)`Chat_ID`为Telegram Bot与你账号直接的Chat ID；
4. (可选)`Webhook_Key`为企业微信群通知的Webhook；
5. `WD_Interval`用于指定看门狗轮询间隔时间，单位为秒。

### 1.2 创建外部通知

&emsp;&emsp;外部通知不需下载电报或是微信应用程序，使用电报需要代理。

#### 1.2.1 Telegram Bot

1. 首先在电报的`BotFather`中通过`/start`激活该Bot；
2. 使用命令`/newbot`来创建机器人，接着为其配置用户名、名称等；
3. 在完成(2)后取得该机器人的Token；
4. 向该机器人发送一条消息(即，创建一个对话)，并获取ChatID，参考([附录4.1.1](#411-telegram))；
5. (可选)通过`tools/notification/telegram.py`发送消息测试，该脚本将以最新的对话作为ChatID；
6. (可选)确认在Telegram上收到了机器人发送的消息，即我们在(5)中发送的内容。

如此，我们得到`Bot_Token`和`Chat_ID`两个内容，这两项内容将作为MaaFW的外部通知参数使用。为安全性，请勿向他人泄露这两项数据。格式如下：

```sh
# Token
1234567890:AAEC_WfYcYFVrPEMILisj60VeLVlkjvtoI8
# Chat ID
5049126023
```

#### 1.2.2 Wechat

1. 首先创建一个企业微信的群聊天(如果人数不足，则创建两个Bot将其邀请到群聊中)；
2. 在群聊天中找到**消息推送**，选择添加一个消息推送，这里我们需要填入名称、描述等；
3. 我们完成(2)后，将获得一个`Webhook`，这里我们将其保存并记录，参考([附录4.1.2](#412-wechat))；
4. (可选)通过`tools/notification/wechat.py`向微信群通知发送消息，确认其正常工作；
5. (可选)查看企业微信群，确认收到了我们在(4)中发送的内容。

如此，我们得到`Webhook`，这项内容将作为MaaFw的外部通知参数使用。为安全性，请勿向他人泄露这项数据。格式如下：

```sh
# Webhook
12345678-abcd-1a1b-2a2b-1234567890a
```

### 1.3 测试用例

&emsp;&emsp;假设我们现在已经通过([1.2小节](#12-创建外部通知))配置了获得了外部通知的链接，我们现在修改上述默认配置为：

```conf
##### Section I : External Notification

# Wechat || Telegram
Default_ExtNotify=Wechat

# Telegram Bot Token
Bot_Token=1234567890:AAEC_WfYcYFVrPEMILisj60VeLVlkjvtoI8
# Telegram Chat ID
Chat_ID=5049126023
# Wechat Bot Webhook
Webhook_Key=12345678-abcd-1a1b-2a2b-1234567890a

##### Section II : Watchdog

# Watchdog check interval in seconds (default: 5.0)
# Recommended range: 0.5 - 3600 seconds
WD_Interval=5.0
```

&emsp;&emsp;在MaaGFL中`Custom Server`一栏中提供了多个测试用例：

1. `默认外部通知接口`，通过`Default_ExtNotify`指定的接口发送一条测试消息；
2. `Telegram消息测试`，向Telegram发送一条测试消息；
3. `企业微信消息测试`，向企业微信群通知发送一条测试消息；
4. `看门狗测试_正常情况`，测试看门狗运行状况，依赖于`默认外部通知接口`，将会在相应平台收到含有`[watchdog]`标识的消息；
5. `看门狗测试_超时情况`，测试看门狗运行状况，依赖于`默认外部通知接口`，将会在相应平台收到含有`[watchdog]`标识的消息。

## 二、Pipeline

&emsp;&emsp;本节将介绍编写MaaFw Pipeline中提供的Custom Action，以方便开发人员使用。这些测试用例都可以在：

```sh
/assets/resource/pipeline/tasks/CustomServer
```

中找到完整的参考用例。

### 2.1 外部通知

&emsp;&emsp;外部通知目前均使用一套模板化的配置：

1. `parametric_log`，将消息输出到终端(如启用GUI则是右侧日志区)；
2. `parametric_telegram`，将消息输出到Telegram(需要配置Bot_Token和Chat_ID)；
3. `parametric_wechat`，将消息输出到企业微信群通知(需要配置Webhook)；
4. `parametric_extnotify`，根据用户`Default_ExtNotify`中的选择将消息推送到电报或微信。

上述4个Action均以如此的形式调用：

```json
"Notify_Default_Node": {
    "recognition": "DirectHit",
    "action": "Custom",
    "custom_action": "parametric_extnotify",
    "custom_action_param": {
        "type": "info",
        "message": "默认外部消息通知接口：{status}，当前次数：{count}",
        "parameters": {
            "status": "正常",
            "count": "{increment_Task_Counter}"
        }
    },
    "pre_delay": 100,
    "post_delay": 100
}
```

其中：

1. `custom_action`可以替换为任意的`parametric_*`；
2. `type`用于指定日志等级，目前只实现了Info和Debug；
3. `message`为传出的消息，通过`parameters`进行参数化配置；
4. `increment_Task_Counter`目前在Python中编写了一个计数器，每调用一次`count`将增加`1`。

### 2.2 看门狗

#### 2.2.1 简介

&emsp;&emsp;看门狗的工作流程如下：

```c
/*
 *                         [开始]
 *                           |
 *                           v
 *                [启动看门狗 watchdog_feed]
 *                           |
 *                           v
 *                 +---------+----------------------------------------+
 *                 |                                                  |
 *                 v                                                  v
 * [AgentServer按WD_Interval定期轮询状态]          [Pipeline执行，定期调用watchdog_feed更新last_feed]
 *                 |                                                  |
 *                 v                                                  |
 *          [检查last_feed是否超时?] <----------------------------------+
 *                 |
 *                 v
 *            超时判断分支:
 *                 |
 *       +---------+---------+----------------------+
 *       |                   |                      |
 *       v                   v                      v
 * [last_feed>timeout_ms] [用户手动终止] [pipeline调用watchdog_stop]
 *       |                   |                      |
 *       v                   v                      v
 *   [发送外部通知]        [按超时处理]            [发送外部通知]
 *       |                   |                      |
 *       v                   v                      v
 *   [关闭看门狗]          [关闭看门狗]             [关闭看门狗]
 *       |                   |                      |
 *       +-------------------+----------------------+
 *                           |
 *                           v
 *                         [结束]
 * 
 * 注释说明:
 * - WD_Interval: AgentServer轮询看门狗状态的时间间隔
 * - last_feed: 看门狗最后一次被喂食的时间戳
 * - timeout_ms: 看门狗超时阈值(毫秒)
 * - watchdog_feed(): 喂食看门狗函数，更新last_feed时间戳
 * - watchdog_stop(): 显式停止看门狗函数
 */
```

&emsp;&emsp;`watchdog_feed`调用方式如下：

```json
"Feed_Watchdog_1": {
    "recognition": "DirectHit",
    "action": "Custom",
    "custom_action": "watchdog_feed",
    "custom_action_param": {
        "timeout_ms": 10000,
        "info": "正常测试看门狗 - 10秒超时 - 第1次喂狗"
    },
    "pre_delay": 100,
    "post_delay": 500,
    "next": [
        "Notify_Status_1"
    ]
},
```

或是：

```json
"Feed_Watchdog_2": {
    "recognition": "DirectHit",
    "action": "Custom",
    "custom_action": "watchdog_feed",
    "custom_action_param": {
        "info": "第2次喂狗"
    },
    "pre_delay": 2000,
    "post_delay": 500,
    "next": [
        "Notify_Status_2"
    ]
},
```

其中：

1. `"timeout_ms": 10000,`用于指定看门狗超时阈值(如果不填，则使用默认的30秒作为超时阈值)；
2. `"info": "第2次喂狗"`用于自定义调试输出内容(可以不填)。

注意：如追求简洁，可以不传入`custom_action_param`，见([2.2.2小节](#222-pipeline编写))pipeline编写。

&emsp;&emsp;`watchdog_stop`调用方式如下：

```json
"Stop_Watchdog": {
    "recognition": "DirectHit",
    "action": "Custom",
    "custom_action": "watchdog_stop",
    "custom_action_param": {
        "info": "正常测试完成，手动停止看门狗"
    },
    "pre_delay": 100,
    "post_delay": 500,
    "next": [
        "Final_Notify"
    ]
},
```

&emsp;&emsp;额外地，在pipeline中调用可以只使用`watchdog_feed`，不一定需要显式指定`watchdog_stop`。

#### 2.2.2 pipeline编写

&emsp;&emsp;因此，对于一个包含有完整看门狗功能的pipeline，有如下的两种调用方式：

##### 显式模式

1. 首先，通过`watchdog_feed`包含参数`timeout_ms`进行看门狗的初始化；若第一次`feed`中使用的`timeout_ms`为`500`，第二次`feed`其为`1000`，那么`timeout_ms`将更新为`1000`，并发送一次外部通知；
2. 接着，在pipeline循环中，定期通过`watchdog_feed`喂狗，feed间隔不应该大于`timeout_ms`；
3. 最后，在pipeline退出时，通过`watchdog_stop`显式地结束看门狗。

##### feed only模式

1. 首先，通过`watchdog_feed`不含有`timeout_ms`或`custom_action_param`进行初始化，在`WatchdogFeedAction`中使用默认的30秒超时；
2. 接着，在pipeline循环中，定期通过`watchdog_feed`喂狗，feed间隔不应该大于30秒；
3. 最后，在pipeline退出时，不需要通过`watchdog_stop`或其他操作关闭看门狗，等待看门狗超时后自行关闭。

因此，feed only模式的最简形式为：

```json
"Feed_Watchdog": {
    "recognition": "DirectHit",
    "action": "Custom",
    "custom_action": "watchdog_feed",
    "next": [
        "Notify_Status_1"
    ]
},
```

##### 典型用法

&emsp;&emsp;以灰域探查为例，我们期望实现一个如此的看门狗：

1. 当打灰正常运行的时候，它什么也不做；
2. 当打灰出现异常(如卡在人形拆解、战斗结算时)，看门狗通过外部通知发送一条消息。

其简化代码如下：

```json
{
	"!开始打灰": {
		"recognition": "DirectHit",
		"action": "Custom",
		"custom_action": "watchdog_feed",
		"custom_action_param": {
			"timeout_ms": 300000,
   // Note: 如果任务执行时多次触发任务(开始打灰)，那么后续进入(开始打灰)将收到多次Update提醒，属于正常现象
			"info": "开始打灰 - 看门狗300秒超时 (提示Update时, 打灰仍然正常运行)"
		},
		"next": [
			"灰域_选择地图",
			"灰域_进入灰域",
			"灰域_灰域检测",
			"灰域_奇遇代理"
		],
		"interrupt": "灰域_领取奖励"
	},
	"灰域_进入灰域": {
		"recognition": "OCR",
		"expected": "灰域探查",
		"action": "LongPress",
		"duration": 10,
		"next": [
			"灰域_战斗页探查识图",
			"灰域_灰域检测",
			"灰域_进入灰域"
		]
	},

    // ......

	"灰域_确认切换": {
		"recognition": "OCR",
		"roi": [569, 393, 272, 225],
		"expected": "确定",
		"action": "LongPress",
		"duration": 10,
		"post_delay": 3000,
		"next": [
			"灰域_喂狗"
		]
	},
	"灰域_喂狗": {
		"recognition": "DirectHit",
		"action": "Custom",
		"custom_action": "watchdog_feed",
		"next": [
			"灰域_检测"
		]
	},

    // ......

	"灰域_结算检测": {
		"recognition": "OCR",
		"roi": [424, 604, 75, 51],
		"expected": "积分",
		"action": "Click",
		"target": [1130, 581, 56, 45],
		"post_delay": 5000,
		"next": [
			"灰域_领取奖励",
			"灰域_灰域检测"
		]
	},
	
    // ......
}
```

&emsp;&emsp;上述pipeline简单逻辑如下：

1. 在开始任务的同时，对看门狗进行初始化，设置超时为300秒(即，300秒没有发送feed事件，那么则发送一次外部通知)；
2. 在打灰的任务进行时(不断刷新地图)，每次刷新就执行一次`watchdog_feed`(更新看门狗的`last_feed_time`)；
3. 当打灰出现异常时(无法正常刷新地图，并执行`watchdog_feed`)，后台`maa_agent.exe`检测到`last_feed_time > 300s`时，发送一次外部通知。

## 三、Python

&emsp;&emsp;Agent基于Python中的`MaaFw`实现，在`interface.json`中有如下的两种定义方式：

- python脚本

```json
"agent": {
    "child_exec": "python",
    "child_args": [
        "{PROJECT_DIR}/agent/main.py"
    ]
},
```

- 二进制文件

```json
"agent": {
    "child_exec": "{PROJECT_DIR}/agent/dist/maa_agent.exe",
    "child_args": []
},
```

Release默认选择以二进制的方式运行Agent，以避免用户手动安装Python环境。

&emsp;&emsp;Agent中工程结构如下：

```sh
.
├── action                      # Custom Action
│   ├── borderless.py               # 去除窗口装饰
│   ├── include.py                  # 导入与全局变量
│   ├── __init__.py                 # init
│   ├── input.py                    # 鼠标、键盘事件
│   ├── log.py                      # 日志、外部通知
│   └── watchdog.py                 # 看门狗
├── agent.conf                  # 程序配置文件
├── build.spec                  # pyinstaller
├── main.py                     # main
├── my_reco.py                  # Custom Recognition 占位符
└── utils                       # Utils
    ├── config.py                   # 配置文件解析器
    └── __init__.py                 # init
```

## 四、附录

### 4.1 外部通知

#### 4.1.1 Telegram

1. 首先，通过`https://api.telegram.org/bot{token}/getUpdates`打开一个页面；
- 其中`{token}`为([1.2.1小节](#121-telegram-bot))中获取的Token(注意，`{`和`}`也需要一并删除替换)；
2. 向机器人发送一次消息后，再次访问该链接，预期输出结果如下：

```json
{"ok":true,"result":[{"update_id":1234567890,
"message":{"message_id":1234567890,"from":{"id":1234567890,"is_bot":false,"first_name":"XXXXXX","last_name":"XXXXXX","username":"XXXXXX","language_code":"zh-hans"},"chat":{"id":00112233,"first_name":"XXXXXX","last_name":"XXXXXX","username":"XXXXXX","type":"private"},"date":1234567890,"text":"1"}}]}
```

3. 在`"chat"`一栏中，`id`即为我们需要的`ChatID`，即`00112233`
- 同时可以通过其余的昵称、账号名等确定该账号为你的Telegram账号；

#### 4.1.2 Wechat

&emsp;&emsp;Webhook完整复制内容如下

```
https://qyapi.weixin.qq.com/cgi-bin/webhook/send?key=12345678-abcd-1a1b-2a2b-1234567890a
```

只需要使用`12345678-abcd-1a1b-2a2b-1234567890a`填入`agent.conf`即可。

### 4.2 窗口优化

&emsp;&emsp;在 [LeonNagant/MaaGF1_Test#160](https://github.com/LeonNagant/MaaGF1_Test/issues/160) 中提到了一个部分显卡可能出现的GDI失效的问题。因此在Agent中提供了一个如此的窗口优化器：

```json
"Borderless_Optimize_Node": {
    "recognition": "DirectHit",
    "action": "Custom",
    "custom_action": "borderless_optimize",
    "custom_action_param": {
        "target_width": 1280,
        "target_height": 720,
        "window_pattern": null,
        "dpi_aware": true,
        "force_dpi": null,
        "disable_dwm": true,
        "topmost": false,
        "precise_positioning": true
    },
    "pre_delay": 500,
    "post_delay": 1000
}
```

这里默认用于指定游戏《少女前线》的窗口，如有需要可以自行修改`window_pattern`、DPI等参数用于适配其他窗口。

&emsp;&emsp;在`MaaGFL`的任务列表的`CustomServer`中，提供了：

1. `去除窗口装饰`，用于移除游戏的工具栏、边框等；
2. `恢复窗口装饰`，用于恢复游戏的工具栏、边框等。

&emsp;&emsp;**注意**：此方式已过时，在MaaFw 5.0之后的版本中，提供了新的截图方式以解决GDI问题。