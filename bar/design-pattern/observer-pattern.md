# 观察者模式 Observer

## 模式定义

定义对象间一对多的依赖关系，当一个对象状态改变时，所有依赖它的对象都会收到通知。

## 结构图

```
┌─────────────┐      notify       ┌─────────────┐
│  Subject    │─────────────────►│  Observer   │
│             │◄─────────────────│             │
│ - observers │    update()       │ + update()  │
└─────────────┘                   └─────────────┘
```

## Kotlin 实现

### 定义接口

```kotlin
interface Observer {
    fun update(message: String)
}

interface Subject {
    fun attach(observer: Observer)
    fun detach(observer: Observer)
    fun notifyObservers()
}
```

### 具体实现

```kotlin
class NewsAgency : Subject {
    private val observers = mutableListOf<Observer>()
    private var news: String = ""

    override fun attach(observer: Observer) {
        observers.add(observer)
    }

    override fun detach(observer: Observer) {
        observers.remove(observer)
    }

    override fun notifyObservers() {
        observers.forEach { it.update(news) }
    }

    fun setNews(news: String) {
        this.news = news
        notifyObservers()
    }
}
```

### 使用示例

```kotlin
class User(val name: String) : Observer {
    override fun update(message: String) {
        println("$name 收到新闻: $message")
    }
}

val agency = NewsAgency()
val user1 = User("Alice")
val user2 = User("Bob")

agency.attach(user1)
agency.attach(user2)
agency.setNews("Kotlin 3.0 发布！")
```

输出：
```
Alice 收到新闻: Kotlin 3.0 发布！
Bob 收到新闻: Kotlin 3.0 发布！
```

## 应用场景

- **事件系统**：GUI 按钮点击事件
- **消息推送**：新闻订阅
- **数据绑定**：MVVM 中的 LiveData
- **发布/订阅**：消息队列

## Java 内置支持

Java 提供 `java.util.Observable` 和 `java.util.Observer`，但在 Java 9 中已废弃。

```java
public class NewsAgency extends Observable {
    public void setNews(String news) {
        setChanged();
        notifyObservers(news);
    }
}
```
