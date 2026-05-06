# Jetpack Compose 入门基础

## 简介

Jetpack Compose 是 Android 官方推荐的现代 UI 工具包，使用声明式编程范式替代传统的 XML 布局。

## 核心概念

### @Composable 函数

Composable 是 Compose 的基本构建块，通过 `@Composable` 注解标记：

```kotlin
@Composable
fun Greeting(name: String) {
    Text(text = "Hello, $name!")
}
```

### 声明式 UI

与传统命令式 UI 对比：

```kotlin
// 传统方式 - 修改已有视图
button.setText("Click me")
button.isVisible = true

// Compose 方式 - 描述最终状态
if (count > 0) {
    Button(text = "Click me")
}
```

## 常用组件

| 组件 | 用途 |
|------|------|
| Text | 文本显示 |
| Button | 按钮 |
| Column | 垂直布局 |
| Row | 水平布局 |
| Box | 层叠布局 |

## 状态管理

使用 `remember` 和 `mutableStateOf` 管理状态：

```kotlin
@Composable
fun Counter() {
    var count by remember { mutableStateOf(0) }

    Column {
        Text("Count: $count")
        Button(onClick = { count++ }) {
            Text("Increment")
        }
    }
}
```

## 预览

使用 `@Preview` 注解可以在 Android Studio 中实时预览：

```kotlin
@Preview
@Composable
fun PreviewGreeting() {
    Greeting("Compose")
}
```

## 参考资料

- [官方文档](https://developer.android.com/develop/ui/compose)
- [Codelabs](https://developer.android.com/codelabs/jetpack-compose-basics)
