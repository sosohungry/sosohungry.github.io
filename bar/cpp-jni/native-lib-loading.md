# Native Library 加载机制

## 库加载基础

### System.load vs System.loadLibrary

```java
// 使用完整路径加载（绝对路径）
System.load("/usr/local/lib/libnative.so");

// 使用库名加载（自动添加平台前缀和后缀）
System.loadLibrary("native"); // -> libnative.so (Linux)
// -> native.dll (Windows)
// -> libnative.dylib (macOS)
```

## 静态注册 vs 动态注册

### 静态注册

自动根据方法名匹配：

```java
public native String process(String input);
```

对应 C++ 函数：
```cpp
JNIEXPORT jstring JNICALL Java_ClassName_process(JNIEnv* env, jobject obj, jstring input)
```

### 动态注册

手动注册函数指针，更加灵活：

```cpp
static jstring process(JNIEnv* env, jobject obj, jstring input) {
    // 实现
}

static JNINativeMethod methods[] = {
    {"process", "(Ljava/lang/String;)Ljava/lang/String;", (void*)process}
};

JNIEXPORT jint JNICALL JNI_OnLoad(JavaVM* vm, void* reserved) {
    JNIEnv* env;
    if (vm->GetEnv((void**)&env, JNI_VERSION_1_6) != JNI_OK) {
        return JNI_ERR;
    }

    jclass clazz = env->FindClass("com/example/NativeLib");
    env->RegisterNatives(clazz, methods, 1);

    return JNI_VERSION_1_6;
}
```

## JNI_OnLoad / JNI_OnUnload

```cpp
// 库加载时调用
JNIEXPORT jint JNICALL JNI_OnLoad(JavaVM* vm, void* reserved) {
    // 初始化工作
    // 返回支持的 JNI 版本
    return JNI_VERSION_1_6;
}

// 库卸载时调用
JNIEXPORT void JNICALL JNI_OnUnload(JavaVM* vm, void* reserved) {
    // 清理资源
}
```

## 线程关联

JNI 线程需要先关联 JVM 才能调用 JNI 方法：

```cpp
JavaVM* g_vm; // 保存全局引用

JNIEXPORT void JNICALL Java_executeInThread(JNIEnv* env, jobject obj) {
    // 在另一个线程中
    pthread_t thread;
    pthread_create(&thread, nullptr, threadFunc, nullptr);
}

void* threadFunc(void* arg) {
    JavaVMAttachArgs args = { JNI_VERSION_1_6, nullptr, nullptr };
    JNIEnv* env;

    // 关联到 JVM
    g_vm->AttachCurrentThread(&env, &args);

    // 调用 JNI 方法
    // ...

    // 解除关联
    g_vm->DetachCurrentThread();
    return nullptr;
}
```

## 全局引用管理

```cpp
static jclass globalClassRef;

// 创建全局引用
jclass localRef = env->FindClass("java/util/ArrayList");
globalClassRef = (jclass)env->NewGlobalRef(localRef);
env->DeleteLocalRef(localRef);

// 使用全局引用
jobject instance = env->NewObject(globalClassRef, ...);

// 释放全局引用
env->DeleteGlobalRef(globalClassRef);
```

## 多平台编译

### Android CMakeLists.txt

```cmake
cmake_minimum_required(VERSION 3.10)
project(nativeLib)

add_library(native SHARED native.cpp)
target_link_libraries(native log)
```

### 设置 Java 库路径

```java
static {
    // Android 自动在 lib/ 目录查找
    System.loadLibrary("native");
}
```

## 常见问题

| 问题 | 解决方案 |
|------|----------|
| UnsatisfiedLinkError | 检查库名、路径、ABI 是否匹配 |
| SIGSEGV | 检查全局/局部引用是否正确释放 |
| 内存泄漏 | 确保所有 NewLocalRef 有对应的 DeleteLocalRef |
