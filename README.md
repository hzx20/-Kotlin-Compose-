# LiteRT AI Demo - Kotlin Compose 项目

这是一个基于 **Jetpack Compose** 构建的 AI 应用演示项目，展示了如何使用 Kotlin 和 Compose 构建现代化的 Android 应用界面。

## 📱 项目预览

### AI 演示界面
应用包含一个完整的 AI 图像识别演示界面，包含以下功能区域：
- **顶部栏**: 显示应用标题 "LiteRT AI Demo"
- **预览区**: Camera Preview 占位区域，后续可替换为 CameraX 相机预览
- **结果区**: 展示模型识别结果（Model、Result、Confidence、Time）
- **按钮区**: 四个功能按钮（拍照识别、相册导入、切换模型、清空结果）

## ✨ 功能特性

| 功能 | 描述 |
|------|------|
| 📷 拍照识别 | 使用相机进行实时图像识别 |
| 📁 相册导入 | 从相册选择图片进行识别 |
| 🔄 切换模型 | 支持切换不同的 AI 识别模型 |
| 🗑️ 清空结果 | 清除当前识别结果 |

## 🛠️ 技术栈

- **语言**: Kotlin 1.9.20
- **框架**: Jetpack Compose 1.5.4
- **UI 组件**: Material3
- **构建工具**: Gradle 8.2
- **最低 SDK**: 21
- **目标 SDK**: 34

## 📦 项目结构

```
BasicsCodelab/
├── app/
│   ├── src/main/java/com/example/basicscodelab/
│   │   ├── MainActivity.kt          # 主活动入口
│   │   └── ui/theme/                # 主题配置
│   │       ├── Color.kt             # 颜色定义
│   │       ├── Theme.kt             # 主题样式
│   │       └── Type.kt              # 字体样式
│   ├── src/main/res/                # 资源文件
│   ├── build.gradle.kts             # 模块构建配置
│   └── proguard-rules.pro           # ProGuard 规则
├── gradle/
│   └── wrapper/                     # Gradle Wrapper
├── build.gradle.kts                 # 项目构建配置
├── gradle.properties                # Gradle 属性
├── settings.gradle.kts              # 设置配置
└── README.md                        # 项目说明文档
```

## 🚀 快速开始

### 环境要求

- Android Studio Hedgehog (2023.1.1) 或更高版本
- JDK 17 或更高版本
- Android SDK 34

### 安装步骤

1. **克隆项目**
```bash
git clone https://github.com/hzx20/Kotlin-Compose-.git
cd BasicsCodelab
```

2. **打开项目**
- 启动 Android Studio
- 选择 "Open an existing project"
- 选择项目目录

3. **构建项目**
```bash
./gradlew build
```

4. **运行应用**
- 连接 Android 设备或启动模拟器
- 点击 "Run" 按钮

## 🎨 Compose 布局实践

### 布局组件使用

| 组件 | 用途 |
|------|------|
| `Column` | 垂直布局，组织页面结构 |
| `Row` | 水平布局，排列按钮 |
| `Box` | 占位容器，相机预览区域 |
| `Card` | 卡片组件，展示识别结果 |
| `TopAppBar` | 顶部导航栏 |

### 状态管理

使用 `remember` 和 `mutableStateOf` 实现状态管理：

```kotlin
var expanded by remember { mutableStateOf(false) }
val extraPadding = if (expanded) 48.dp else 0.dp
```

## 📝 开发说明

### 添加新功能

1. 在 `MainActivity.kt` 中添加新的 Composable 函数
2. 在 `AiDemoScreen` 中调用新组件
3. 更新布局和样式

### 修改主题

编辑 `ui/theme/` 目录下的文件：
- `Color.kt`: 修改颜色方案
- `Theme.kt`: 修改主题样式
- `Type.kt`: 修改字体样式

## 📄 许可证

本项目采用 MIT 许可证，详见 LICENSE 文件。

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📧 联系方式

如有问题或建议，欢迎联系：
- GitHub: [hzx20](https://github.com/hzx20)
- Email: 2654664681@qq.com

---

**项目已完成任务：**
- ✅ 任务一：配置 Gradle 镜像，解决网络问题
- ✅ 任务二：实践 Jetpack Compose 基础布局
- ✅ 任务三：完成面向 AI 应用的 Compose 布局