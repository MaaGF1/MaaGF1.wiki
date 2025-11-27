# 项目架构

&emsp;&emsp;本篇文章简要讲述本仓库使用的技术栈。

## 一、核心架构组件

&emsp;&emsp;本仓库使用的架构如下：

```
MFAAvalonia --load-> MaaFramework (core)
			--load-> MaaGF1 (resource)
```

其中，`MaaFramework`版本在`MFAAvalonia`编译、发布过程中指定(集成)，在`1.8`版本之后，`MaaGF1`不再直接依赖于`MaaFramework`。

### 1.1 框架基础 ([MaaFramework](https://github.com/MaaXYZ/MaaFramework))

**职责范围**：
- 跨平台图像识别引擎（基于 OpenCV + ONNX Runtime）
- 输入设备抽象和模拟控制
- 任务调度和流水线管理
- 插件系统和扩展接口

### 1.2 用户界面 ([MFAAvalonia](https://github.com/SweetSmellFox/MFAAvalonia))

**核心能力**：
- 任务配置和管理界面
- 实时执行状态监控
- 资源包动态加载
- 多语言和主题支持

### 1.3 业务逻辑 (Resource Package)

**资源组织结构**：

```sh
assets/resource/
├── image/				# 图像识别模板
├── pipeline/			# 流程定义
│   └── tasks/			# 任务配置
└── model/				# AI模型文件
    └── ocr/			# OCR识别模型
```

其中，`pipeline/tasks`的文件树如下：

```sh
.
├── Base				# 基地相关
│   ├── Cafe				# 咖啡厅兵棋
│   └── Dormitory			# 宿舍偷电、点赞
├── Custom				# Agent测试项
├── Farm				# 种田
│   ├── Experience			# 经验 (13-4, 8-1n, 跑步机)
│   ├── GrayZone			# 灰域
│   └── Resources			# 四项 (捡垃圾, 指挥官后勤, 炼金)
├── public				# 通用 (人形拆解)
└── Rescue				# 救援
    ├── Activity			# 活动打捞
    ├── Doll				# 人形救援
    └── Equipment			# 装备打捞
```

### 1.4 扩展服务 (Agent System)

详细见[Agent指南](Advanced-Agent)

## 二、项目架构

&emsp;&emsp;本项目的文件树如下：

```sh
.
├── agent						# Agent源码
├── assets						# 业务逻辑
├── deps						# MaaFw依赖
├── docs						# 文档
├── .github						# github配置
├── .gitignore
├── .gitmodules
├── LICENSE
├── .maapipeline-format			# json格式化配置
├── mk							# "编译"配置
├── README.md
├── tools						# 开发工具
└── .vscode
```