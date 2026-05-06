# Room 数据库完全指南

## 概述

Room 是 Android 官方提供的 SQLite 抽象层，简化了数据库操作。

## 核心组件

1. **Entity** - 数据表结构
2. **DAO** - 数据访问对象
3. **Database** - 数据库持有者

## 快速开始

### 1. 添加依赖

```kotlin
dependencies {
    implementation("androidx.room:room-runtime:2.6.1")
    annotationProcessor("androidx.room:room-compiler:2.6.1")
}
```

### 2. 定义 Entity

```kotlin
@Entity(tableName = "users")
data class User(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    @ColumnInfo(name = "name") val name: String,
    @ColumnInfo(name = "email") val email: String
)
```

### 3. 定义 DAO

```kotlin
@Dao
interface UserDao {
    @Query("SELECT * FROM users")
    fun getAll(): Flow<List<User>>

    @Insert
    suspend fun insert(user: User)

    @Delete
    suspend fun delete(user: User)
}
```

### 4. 定义 Database

```kotlin
@Database(entities = [User::class], version = 1)
abstract class AppDatabase : RoomDatabase() {
    abstract fun userDao(): UserDao
}
```

## 类型转换

使用 TypeConverter 处理复杂类型：

```kotlin
class Converters {
    @TypeConverter
    fun fromTimestamp(value: Long?): Date? {
        return value?.let { Date(it) }
    }

    @TypeConverter
    fun dateToTimestamp(date: Date?): Long? {
        return date?.time
    }
}
```

## 最佳实践

> 始终在协程中使用 Room 的 suspend 函数，避免阻塞主线程。

```kotlin
// ViewModel 中使用
class UserViewModel(private val userDao: UserDao) : ViewModel() {
    val users: Flow<List<User>> = userDao.getAll()

    fun addUser(name: String, email: String) {
        viewModelScope.launch {
            userDao.insert(User(name = name, email = email))
        }
    }
}
```
