# 架构综述

&emsp;&emsp;本篇文章简要讲述本仓库使用的技术栈。

## 一、核心架构组件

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

```
assets/resource/
├── image/           # 图像识别模板
│   ├── combat/      # 战斗相关模板
│   ├── dormitory/   # 宿舍功能模板
│   └── public/      # 通用模板
├── pipeline/        # 流程定义
│   └── tasks/       # 任务配置
└── model/           # AI模型文件
    └── ocr/         # OCR识别模型
```

### 1.4 扩展服务 (Agent System)

详细见[Agent指南](Guide-Agent)