# Ranorex API Documentation

> **Version:** 10.7.0+git.0745daae
> **Assembly:** Ranorex.Core (in Ranorex.Core.dll)

欢迎来到 **Ranorex API 文档**。本文档提供了 Ranorex 自动化测试框架的完整 API 参考。

## 目录

- [快速开始](#快速开始)
- [命名空间导航](#命名空间导航)
- [核心命名空间](#核心命名空间)
- [插件命名空间](#插件命名空间)
- [按功能分类](#按功能分类)
- [文件命名约定](#文件命名约定)

---

## 快速开始

如果你是第一次使用 Ranorex API，建议从以下核心类开始：

| 类 | 命名空间 | 描述 |
|---|---|---|
| [Adapter](Ranorex/T_Ranorex_Adapter.md) | Ranorex | 所有角色和能力适配器的基类 |
| [Button](Ranorex/T_Ranorex_Button.md) | Ranorex | 表示按钮控件 |
| [Element](Ranorex.Core/T_Ranorex_Core_Element.md) | Ranorex.Core | 所有 UI 元素的核心类 |
| [RxPath](Ranorex.Core/T_Ranorex_Core_RxPath.md) | Ranorex.Core | Ranorex 路径表达式 |
| [Validate](Ranorex/T_Ranorex_Validate.md) | Ranorex | 验证操作类 |
| [Report](Ranorex/T_Ranorex_Report.md) | Ranorex | 报告生成类 |

---

## 命名空间导航

| 命名空间 | 描述 | 文件数 |
|---|---|---|
| [Ranorex](Ranorex/) | 主要 UI 元素和适配器 | 6287 |
| [Ranorex.Core](Ranorex.Core/) | 核心功能和基础类 | 1155 |
| [Ranorex.Core.Data](Ranorex.Core.Data/) | 数据连接和管理 | 313 |
| [Ranorex.Core.Reporting](Ranorex.Core.Reporting/) | 报告功能 | 147 |
| [Ranorex.Core.Testing](Ranorex.Core.Testing/) | 测试套件管理 | 126 |
| [Ranorex.Core.Repository](Ranorex.Core.Repository/) | 仓库管理 | 62 |
| [Ranorex.Core.Remoting](Ranorex.Core.Remoting/) | 远程通信 | 33 |
| [Ranorex.Core.Remoting.Data](Ranorex.Core.Remoting.Data/) | 远程数据 | 115 |
| [Ranorex.Core.Tracing](Ranorex.Core.Tracing/) | 跟踪和日志 | 52 |
| [Ranorex.Core.Recorder.Touch](Ranorex.Core.Recorder.Touch/) | 触摸录制 | 17 |
| [Ranorex.Core.Testing.Interfaces](Ranorex.Core.Testing.Interfaces/) | 测试接口 | 5 |
| [Ranorex.Controls](Ranorex.Controls/) | 控件相关类 | 8 |
| [Ranorex.Plugin.Oracle](Ranorex.Plugin.Oracle/) | Oracle 插件 | 10 |
| [Ranorex.Plugin.Mobile.Tools.Ios.Instrumentation](Ranorex.Plugin.Mobile.Tools.Ios.Instrumentation/) | iOS 测试工具 | 72 |
| [Ranorex.Plugin.CustomControls.PosListBox](Ranorex.Plugin.CustomControls.PosListBox/) | 自定义控件 | 76 |

---

## 命名空间概览

```
Ranorex/
├── Ranorex                          # 主要 UI 元素和适配器
├── Ranorex.Controls                 # 控件相关类
├── Ranorex.Core                     # 核心功能和基础类
│   ├── Ranorex.Core.Data            # 数据连接和管理
│   ├── Ranorex.Core.Recorder.Touch  # 触摸录制功能
│   ├── Ranorex.Core.Remoting        # 远程通信
│   │   └── Ranorex.Core.Remoting.Data
│   ├── Ranorex.Core.Reporting       # 报告功能
│   ├── Ranorex.Core.Repository      # 仓库管理
│   ├── Ranorex.Core.Testing         # 测试套件管理
│   │   └── Ranorex.Core.Testing.Interfaces
│   └── Ranorex.Core.Tracing         # 跟踪和日志
└── Ranorex.Plugin                   # 插件扩展
    ├── Ranorex.Plugin.CustomControls.PosListBox
    ├── Ranorex.Plugin.Mobile.Tools.Ios.Instrumentation
    └── Ranorex.Plugin.Oracle
```

---

## 核心命名空间

### [Ranorex](Ranorex/N_Ranorex.md) - 主命名空间

提供用于不同 UI 元素类型的类，每种类型都有独特的操作和属性。

**主要类别：**

#### UI 元素适配器
| 类 | 描述 |
|---|---|
| [Adapter](Ranorex/T_Ranorex_Adapter.md) | 所有适配器的基类 |
| [Button](Ranorex/T_Ranorex_Button.md) | 按钮控件 |
| [CheckBox](Ranorex/T_Ranorex_CheckBox.md) | 复选框 |
| [ComboBox](Ranorex/T_Ranorex_ComboBox.md) | 下拉组合框 |
| [Cell](Ranorex/T_Ranorex_Cell.md) | 表格单元格 |
| [Column](Ranorex/T_Ranorex_Column.md) | 表格列 |
| [Container](Ranorex/T_Ranorex_Container.md) | 容器元素（面板、分组框） |
| [Form](Ranorex/T_Ranorex_Form.md) | 窗口或对话框 |
| [Link](Ranorex/T_Ranorex_Link.md) | 超链接 |
| [List](Ranorex/T_Ranorex_List.md) | 列表框 |
| Menu | 菜单 |
| MenuItem | 菜单项 |
| [ProgressBar](Ranorex/T_Ranorex_ProgressBar.md) | 进度条 |
| [RadioButton](Ranorex/T_Ranorex_RadioButton.md) | 单选按钮 |
| [Row](Ranorex/T_Ranorex_Row.md) | 表格行 |
| [Slider](Ranorex/T_Ranorex_Slider.md) | 滑块控件 |
| [Table](Ranorex/T_Ranorex_Table.md) | 表格 |
| [Text](Ranorex/T_Ranorex_Text.md) | 文本元素 |
| [ToolTip](Ranorex/T_Ranorex_ToolTip.md) | 工具提示 |
| [Tree](Ranorex/T_Ranorex_Tree.md) | 树形控件 |
| [TreeItem](Ranorex/T_Ranorex_TreeItem.md) | 树形项 |

#### 输入设备
| 类 | 描述 |
|---|---|
| [Keyboard](Ranorex/T_Ranorex_Keyboard.md) | 键盘操作和事件 |
| [Mouse](Ranorex/T_Ranorex_Mouse.md) | 鼠标操作和事件 |
| [KeyEventArgs](Ranorex/T_Ranorex_KeyEventArgs.md) | 键盘事件参数 |

#### 图像处理
| 类 | 描述 |
|---|---|
| [Imaging](Ranorex/T_Ranorex_Imaging.md) | 截图、图像搜索和处理 |
| [CompressedImage](Ranorex/T_Ranorex_CompressedImage.md) | 压缩图像 |
| [ImageNotFoundException](Ranorex/T_Ranorex_ImageNotFoundException.md) | 图像未找到异常 |

#### 验证和报告
| 类 | 描述 |
|---|---|
| [Validate](Ranorex/T_Ranorex_Validate.md) | 验证操作 |
| [Report](Ranorex/T_Ranorex_Report.md) | 报告生成 |

#### 异常类
| 类 | 描述 |
|---|---|
| [ActionFailedException](Ranorex/T_Ranorex_ActionFailedException.md) | 操作执行失败 |
| [ElementNotFoundException](Ranorex/T_Ranorex_ElementNotFoundException.md) | 元素未找到 |
| [CapabilityNotSupportedException](Ranorex/T_Ranorex_CapabilityNotSupportedException.md) | 不支持的能力 |
| [ApplicationNotRespondingException](Ranorex/T_Ranorex_ApplicationNotRespondingException.md) | 应用无响应 |

---

### [Ranorex.Core](Ranorex.Core/N_Ranorex_Core.md) - 核心功能

Ranorex 的核心功能和基础类。

| 类 | 描述 |
|---|---|
| [Element](Ranorex.Core/T_Ranorex_Core_Element.md) | 所有 UI 元素的核心类 |
| [RxPath](Ranorex.Core/T_Ranorex_Core_RxPath.md) | Ranorex 路径表达式 |
| [Flavor](Ranorex.Core/T_Ranorex_Core_Flavor.md) | 技术风味（WinForms, WPF, Web等） |
| [Capability](Ranorex.Core/T_Ranorex_Core_Capability.md) | 元素能力定义 |
| [PluginManager](Ranorex.Core/T_Ranorex_Core_PluginManager.md) | 插件管理器 |
| [AttributeDescriptor](Ranorex.Core/T_Ranorex_Core_AttributeDescriptor.md) | 属性描述符 |

---

### [Ranorex.Core.Data](Ranorex.Core.Data/N_Ranorex_Core_Data.md) - 数据管理

数据连接器和管理功能。

| 类 | 描述 |
|---|---|
| [DataConnector](Ranorex.Core.Data/T_Ranorex_Core_Data_DataConnector.md) | 数据连接器基类 |
| [ExcelDataConnector](Ranorex.Core.Data/T_Ranorex_Core_Data_ExcelDataConnector.md) | Excel 数据连接 |
| [DataConnector](Ranorex.Core.Data/T_Ranorex_Core_Data_DataConnector.md) | 数据连接器基类 |
| [SimpleDataConnector](Ranorex.Core.Data/T_Ranorex_Core_Data_SimpleDataConnector.md) | 简单数据连接 |

---

### [Ranorex.Core.Reporting](Ranorex.Core.Reporting/N_Ranorex_Core_Reporting.md) - 报告功能

测试报告生成和管理。

| 类 | 描述 |
|---|---|
| [TestReport](Ranorex.Core.Reporting/T_Ranorex_Core_Reporting_TestReport.md) | 测试报告 |
| [TestReport](Ranorex.Core.Reporting/T_Ranorex_Core_Reporting_TestReport.md) | 测试报告 |
| [VideoRecording](Ranorex.Core.Reporting/T_Ranorex_Core_Reporting_VideoRecording.md) | 视频录制 |

---

### [Ranorex.Core.Repository](Ranorex.Core.Repository/N_Ranorex_Core_Repository.md) - 仓库管理

对象仓库功能。

| 类 | 描述 |
|---|---|
| [RepoItemInfo](Ranorex.Core.Repository/T_Ranorex_Core_Repository_RepoItemInfo.md) | 仓库项信息 |
| [RepoItemInfo](Ranorex.Core.Repository/T_Ranorex_Core_Repository_RepoItemInfo.md) | 仓库项信息 |

---

### [Ranorex.Core.Testing](Ranorex.Core.Testing/N_Ranorex_Core_Testing.md) - 测试管理

测试套件和执行管理。

| 类 | 描述 |
|---|---|
| [TestSuiteRunner](Ranorex.Core.Testing/T_Ranorex_Core_Testing_TestSuiteRunner.md) | 测试套件运行器 |
| [TestSuite](Ranorex.Core.Testing/T_Ranorex_Core_Testing_TestSuite.md) | 测试套件 |
| [TestSuiteRunner](Ranorex.Core.Testing/T_Ranorex_Core_Testing_TestSuiteRunner.md) | 测试套件运行器 |

---

## 插件命名空间

### [Ranorex.Controls](Ranorex.Controls/N_Ranorex_Controls.md)

通用控件相关类。

### [Ranorex.Plugin.Mobile.Tools.Ios.Instrumentation](Ranorex.Plugin.Mobile.Tools.Ios.Instrumentation/N_Ranorex_Plugin_Mobile_Tools_Ios_Instrumentation.md)

iOS 移动测试工具。

### [Ranorex.Plugin.Oracle](Ranorex.Plugin.Oracle/N_Ranorex_Plugin_Oracle.md)

Oracle 应用测试插件。

---

## 按功能分类

### Web 测试

| 类 | 描述 |
|---|---|
| [WebDocument](Ranorex/T_Ranorex_WebDocument.md) | Web 文档 |
| [WebElement](Ranorex/T_Ranorex_WebElement.md) | Web 元素 |
| [ATag](Ranorex/T_Ranorex_ATag.md) | HTML `<a>` 标签 |
| [ButtonTag](Ranorex/T_Ranorex_ButtonTag.md) | HTML `<button>` 标签 |
| [DivTag](Ranorex/T_Ranorex_DivTag.md) | HTML `<div>` 标签 |
| [FormTag](Ranorex/T_Ranorex_FormTag.md) | HTML `<form>` 标签 |
| [InputTag](Ranorex/T_Ranorex_InputTag.md) | HTML `<input>` 标签 |
| [SpanTag](Ranorex/T_Ranorex_SpanTag.md) | HTML `<span>` 标签 |
| [TableTag](Ranorex/T_Ranorex_TableTag.md) | HTML `<table>` 标签 |

### 移动测试

| 类 | 描述 |
|---|---|
| [AndroidApp](Ranorex/T_Ranorex_AndroidApp.md) | Android 应用 |
| [AndroidElement](Ranorex/T_Ranorex_AndroidElement.md) | Android 元素 |
| [IosApp](Ranorex/T_Ranorex_IosApp.md) | iOS 应用 |
| [IosElement](Ranorex/T_Ranorex_IosElement.md) | iOS 元素 |
| [Touch](Ranorex/T_Ranorex_Touch.md) | 触摸操作 |

### Java 测试

| 类 | 描述 |
|---|---|
| [JavaApplet](Ranorex/T_Ranorex_JavaApplet.md) | Java Applet |
| [JavaElement](Ranorex/T_Ranorex_JavaElement.md) | Java 元素 |
| [JavaItem](Ranorex/T_Ranorex_JavaItem.md) | Java 项 |

### Flash/Flex 测试

| 类 | 描述 |
|---|---|
| [FlexElement](Ranorex/T_Ranorex_FlexElement.md) | Flex 元素 |
| [FlexObject](Ranorex/T_Ranorex_FlexObject.md) | Flex 对象 |

---

## 文件命名约定

| 前缀 | 含义 | 示例 |
|---|---|---|
| `N_` | 命名空间 | `N_Ranorex.md` |
| `T_` | 类型/类 | `T_Ranorex_Button.md` |
| `M_` | 方法 | `M_Ranorex_Button_Click.md` |
| `P_` | 属性 | `P_Ranorex_Button_Text.md` |
| `E_` | 事件 | `E_Ranorex_Button_Click.md` |
| `Overload_` | 重载方法组 | `Overload_Ranorex_Button_Click.md` |
| `Operators_` | 类型转换 | `Operators_T_Ranorex_Button.md` |
| `Fields_` | 字段 | `Fields_T_Ranorex_Button.md` |
| `Methods_` | 方法汇总 | `Methods_T_Ranorex_Button.md` |
| `Properties_` | 属性汇总 | `Properties_T_Ranorex_Button.md` |
| `Events_` | 事件汇总 | `Events_T_Ranorex_Button.md` |

---

## 相关资源

- [Ranorex 官方网站](https://www.ranorex.com)
- [Ranorex 帮助文档](https://www.ranorex.com/help/latest/)

---

*Generated from RanorexApi.chm*
*Total API Files: 8478*
