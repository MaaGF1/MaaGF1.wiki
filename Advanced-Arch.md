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

详细见[Agent指南](Advanced-Agent)

## 二、Workflow

### 2.1 Check Workflow

#### 2.1.1 触发条件

- 推送到任意分支且涉及 `.github/workflows/check.yml`、`assets/**` 或 `**.py` 文件
- Pull Request 中包含上述路径的修改
- 手动触发

#### 2.1.2 主要职责

- 资源包完整性验证：使用 MaaFramework 的 Python 绑定 (`maafw`) 检查资源包结构
- 图像模板有效性：验证识别模板的格式和可用性  
- Pipeline 配置检查：确保任务流程定义的语法正确性
- 依赖关系验证：检查资源间的引用关系

### 2.2 Install Workflow  

#### 2.2.1 触发条件

- 推送标签 (`v*`) 或任意分支修改
- Pull Request 涉及构建相关文件
- 手动触发

#### 2.2.2 处理逻辑

1. meta

- 版本标签解析和生成
- 发布类型判断（Release vs CI Build）
- 构建信息汇总

2. 依赖处理

- **MaaFramework**：自动下载最新 Release
- **MFAAvalonia**：智能选择最新 UI 框架
  - 比较 `SwordofMorning/MFAAvalonia` 和 `SweetSmellFox/MFAAvalonia`
  - 基于发布时间自动选择最新版本
- **Python 依赖**：pyinstaller、MaaFw、Pillow、numpy 等

3. install

- 执行 `install.py` 进行应用打包
- 集成 MaaFramework 运行时
- 合并 MFAAvalonia UI 组件
- 使用 pyinstaller编译`/agent`下相关代码
- 生成构建报告

4. 生成报告文档

- **CI 构建**：上传为 GitHub Actions Artifacts
- **Release 构建**：自动发布到 GitHub Releases
- 生成 Changelog 和发布说明

### 2.3 Interface Workflow

#### 2.3.1 触发条件

- `assets/interface.json` 文件变更
- Pull Request 涉及接口配置修改
- 手动触发

#### 2.3.2 验证内容

- JSON 语法正确性检查
- Unicode 编码兼容性验证
- 文件完整性确认