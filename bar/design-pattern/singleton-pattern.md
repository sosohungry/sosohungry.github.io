# 单例模式 Singleton

## 模式定义

确保一个类只有一个实例，并提供一个全局访问点。

## 实现方式

### 1. 饿汉式（线程安全）

```kotlin
object DatabaseHelper {
    fun getConnection() { /* ... */ }
}
```

### 2. 懒汉式（线程不安全）

```kotlin
class Singleton private constructor() {
    companion object {
        private var instance: Singleton? = null

        fun getInstance(): Singleton {
            if (instance == null) {
                instance = Singleton()
            }
            return instance!!
        }
    }
}
```

### 3. 双检锁（线程安全）

```kotlin
class Singleton private constructor() {
    companion object {
        @Volatile
        private var instance: Singleton? = null

        fun getInstance(): Singleton {
            if (instance == null) {
                synchronized(this) {
                    if (instance == null) {
                        instance = Singleton()
                    }
                }
            }
            return instance!!
        }
    }
}
```

## 使用场景

| 场景 | 说明 |
|------|------|
| 日志器 | 全局日志输出 |
| 配置管理 | 共享配置信息 |
| 连接池 | 数据库连接复用 |
| 缓存 | 全局数据缓存 |

## 优缺点

**优点：**
- 减少内存开支
- 避免资源多重占用
- 简化配置管理

**缺点：**
- 扩展困难
- 职责过重
- 隐藏依赖关系

## 注意事项

> 在 Android 中避免使用单例管理带 Context 的对象，容易导致内存泄漏。可以使用 Application Context 或通过 DI 框架管理。
