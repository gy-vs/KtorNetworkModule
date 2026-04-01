# Kotlin 网络模块源码分析

## 问题 1：`safeApiCall` 函数完整异常处理流程

### 函数整体结构

`safeApiCall` 位于 `core/network/adapter/SafeApiCall.kt:22-43`，是一个泛型高阶函数，将 suspend API 调用包装为 `Flow<NetworkResult<T>>`：

```kotlin
fun <T> safeApiCall(apiCall: suspend () -> T): Flow<NetworkResult<T>>
```

### 完整执行流程

1. **开始阶段**：通过 `.onStart` 发射 `NetworkResult.Loading` 状态
2. **执行阶段**：在 flow 内部执行 API 调用，成功则发射 `NetworkResult.Success(apiCall())`
3. **异常捕获阶段**：通过 `.catch` 操作符捕获所有异常，进行类型映射

### 异常映射关系详解

在 `catch` 代码块中（第 27-41 行），异常按以下优先级进行匹配和转换：

| 原始异常类型 | 映射到自定义异常 | NetworkResult 输出 | 说明 |
|-------------|----------------|-------------------|------|
| `NetworkException`（及其子类） | 保持原样 | `NetworkResult.Error` | 已经是自定义异常，直接使用 |
| **Ktor `ResponseException`** | | | HTTP 响应异常（状态码非 2xx） |
| ↳ 状态码 400-499 | `ClientException(status, errorBody)` | `Error(exception=ClientException, message=...)` | 客户端错误 |
| ↳ 状态码 500-599 | `ServerException(status, errorBody)` | `Error(exception=ServerException, message=...)` | 服务端错误 |
| ↳ 其他状态码 | `ServerException(status, "Unexpected error: ...")` | `Error(exception=ServerException, message=...)` | 未知 HTTP 错误 |
| `UnknownHostException`<br>`java.net.ConnectException` | `NoInternetException()` | `Error(exception=NoInternetException, message="No internet connection")` | 网络连接问题 |
| `SocketTimeoutException`<br>`ConnectTimeoutException` | `TimeoutException()` | `Error(exception=TimeoutException, message="Request timed out")` | 超时异常 |
| **其他所有异常** | `NetworkException("Unknown error", e)` | `Error(exception=NetworkException, message="Unknown error")` | 兜底处理 |

### 异常层级体系

```
NetworkException (根异常)
├── NoInternetException
├── TimeoutException
├── ServerException (包含 code 字段)
└── ClientException (包含 code 字段)
```

### 关键点说明

1. **错误体提取**：对于 `ResponseException`，使用 `runCatching { e.response.bodyAsText() }` 安全提取错误响应体，失败则使用 "Unknown error"
2. **Flow 特性**：异常不会中断 Flow，而是转为 `NetworkResult.Error` 状态发射
3. **异常包装**：所有异常最终都包装为 `NetworkException` 层级的异常

---

## 问题 2：Ktor HttpClient 插件配置与执行顺序

### 已安装的插件列表

在 `di/NetworkModule.kt:37-73` 中，`HttpClient` 安装了以下 6 个插件：

### 1. ContentNegotiation（内容协商）

**配置参数**：
```kotlin
install(ContentNegotiation) {
    json(get())  // 使用 Koin 注入的 Json 配置
}
```

**Json 配置详情**（第 24-30 行）：
- `ignoreUnknownKeys = true` - 忽略未知 JSON 字段
- `prettyPrint = true` - 格式化 JSON 输出
- `isLenient = true` - 宽松的 JSON 解析
- `encodeDefaults = true` - 编码默认值

**作用**：
- 自动序列化/反序列化请求和响应体
- 将 Kotlin 对象转为 JSON 请求体
- 将 JSON 响应体解析为 Kotlin 对象

---

### 2. Logging（日志）

**配置参数**：
```kotlin
install(Logging) {
    level = LogLevel.HEADERS
    logger = SLF4J 桥接实现
}
```

**作用**：
- 记录 HTTP 请求和响应的详细信息
- `HEADERS` 级别：记录方法、URL、头信息
- 可配置为 `BODY` 级别记录完整请求/响应体

---

### 3. HttpTimeout（超时控制）

**配置参数**：
```kotlin
install(HttpTimeout) {
    requestTimeoutMillis = 15000L   // 整个请求超时：15秒
    connectTimeoutMillis = 10000L   // 连接超时：10秒
    socketTimeoutMillis = 15000L    // Socket超时：15秒
}
```

**作用**：
- 细粒度控制各阶段超时
- 超时会抛出 `SocketTimeoutException` 或 `ConnectTimeoutException`

---

### 4. HttpRequestRetry（请求重试）

**配置参数**：
```kotlin
install(HttpRequestRetry) {
    retryOnServerErrors(maxRetries = 3)  // 服务端错误重试3次
    exponentialDelay()                   // 指数退避延迟
}
```

**作用**：
- 对服务器错误（5xx）自动重试
- 指数退避：延迟逐渐增加（1s, 2s, 4s...）

---

### 5. DefaultRequest（默认请求配置）

**配置参数**：
```kotlin
install(DefaultRequest) {
    configureAuth()  // 添加认证头
}
```

**认证配置**（`AuthInterceptor.kt:14-17`）：
- 为所有请求添加 `Authorization: Bearer {API_KEY}` 头

**作用**：
- 全局默认请求配置
- 统一添加认证、公共参数等

---

### 6. ResponseInterceptor（响应拦截 - 自定义）

**配置**：`configureResponseInterceptor()`

**作用**：
- 实际由 Logging 插件实现响应日志记录
- 预留扩展点用于自定义响应处理

---

### 插件执行顺序

**Ktor 插件执行遵循「安装顺序 = 入站顺序，反向 = 出站顺序」原则**：

```
请求发出方向（出站）：
DefaultRequest → HttpRequestRetry → HttpTimeout → Logging → ContentNegotiation → 网络

响应返回方向（入站）：
网络 → ContentNegotiation → Logging → HttpTimeout → HttpRequestRetry → DefaultRequest → 调用方
```

**详细执行链路**：
1. **DefaultRequest**：最先应用，添加统一的请求头
2. **HttpRequestRetry**：包裹整个请求逻辑，准备重试机制
3. **HttpTimeout**：应用超时控制
4. **Logging**：记录请求开始
5. **ContentNegotiation**：序列化请求体
6. → 实际网络请求 ←
7. **ContentNegotiation**：反序列化响应体
8. **Logging**：记录响应结果
9. **HttpTimeout**：检查超时
10. **HttpRequestRetry**：判断是否需要重试
11. **DefaultRequest**：清理

---

## 问题 3：HTTP 429 完整执行链路追踪

### 场景：`apiService.getPost(1)` 返回 HTTP 429

#### 完整执行路径：

### 阶段 1：调用发起

```kotlin
// 业务层调用
flow<NetworkResult<Post>> {
    emit(NetworkResult.Loading)              // 1. 首先发射 Loading
    emit(NetworkResult.Success(apiCall()))   // 2. 执行 apiService.getPost(1)
}.catch { ... }
```

---

### 阶段 2：HttpClient 插件链执行（出站）

1. **DefaultRequest**：添加 `Authorization` 头
2. **HttpRequestRetry**：进入重试上下文，剩余重试次数 = 3
3. **HttpTimeout**：启动超时计时器
4. **Logging**：记录请求信息 `GET https://jsonplaceholder.typicode.com/posts/1`
5. **ContentNegotiation**：GET 请求无 body，直接通过
6. → 网络发送请求 ←

---

### 阶段 3：服务器返回 HTTP 429

```
HTTP/1.1 429 Too Many Requests
Retry-After: 3600
Content-Type: application/json
```

---

### 阶段 4：HttpClient 插件链执行（入站）

#### 关键：`HttpRequestRetry` 插件如何处理 429

**核心源码逻辑**（Ktor `HttpRequestRetry` 插件）：

```kotlin
// retryOnServerErrors(maxRetries = 3) 的实际行为：
fun retryOnServerErrors(maxRetries: Int) {
    retryIf(maxRetries) { _, response ->
        response.status.value.let { it in 500..599 }  // ← 只匹配 500-599！
    }
}
```

**429 处理结果**：
- HTTP 429 状态码属于 **4xx 客户端错误**范围
- `retryOnServerErrors` **只重试 5xx 错误**
- **结论：HttpRequestRetry 插件对 429 状态码不进行重试！**

> ⚠️ 重要提示：当前配置的重试策略不处理 429。如需支持 429 重试，需要自定义 `retryIf` 条件来匹配 429 状态码。

继续入站执行：
1. **ContentNegotiation**：尝试解析响应体
2. **Logging**：记录响应状态码 429
3. **HttpTimeout**：无超时，正常通过
4. **HttpRequestRetry**：判断 429 不属于 5xx，不重试，继续传递
5. 由于 `expectSuccess = true`，Ktor 客户端检测到非 2xx 状态码
6. **抛出 `io.ktor.client.plugins.ResponseException`**

---

### 阶段 5：`safeApiCall` 异常捕获

异常进入 `catch` 代码块：

```kotlin
catch { e ->
    when (e) {
        is ResponseException -> {
            val status = 429                     // 第 30 行
            val errorBody = "rate limit exceeded" // 第 31 行
            when (status) {
                in 400..499 -> ClientException(429, errorBody)  // ✓ 匹配此分支
            }
        }
    }
}
```

---

### 阶段 6：最终产出 NetworkResult

**最终发射**：
```kotlin
NetworkResult.Error(
    exception = ClientException(
        code = 429,
        message = "rate limit exceeded"
    ),
    message = "Client error 429: rate limit exceeded"
)
```

---

### 完整链路总结

```
apiService.getPost(1)
    ↓
DefaultRequest (加认证头)
    ↓
HttpRequestRetry (剩余重试: 3)
    ↓
HttpTimeout (启动计时)
    ↓
Logging (记录请求)
    ↓
ContentNegotiation
    ↓
───────── 网络请求 ─────────
    ↓
HTTP 429 返回
    ↓
ContentNegotiation (解析响应)
    ↓
Logging (记录 429 响应)
    ↓
HttpTimeout (无超时)
    ↓
HttpRequestRetry (429≠5xx → 不重试)
    ↓
expectSuccess=true → 抛出 ResponseException
    ↓
safeApiCall catch 捕获
    ↓
ResponseException(429) → ClientException(429)
    ↓
发射 NetworkResult.Error(ClientException(429))
```

---

### 关于 429 重试的补充说明

**当前配置限制**：`retryOnServerErrors()` 仅处理 5xx 错误。

**如需支持 429 重试**，应修改为：

```kotlin
install(HttpRequestRetry) {
    maxRetries = 3
    retryIf { _, response ->
        response.status.value.let { it in 500..599 || it == 429 }
    }
    exponentialDelay()
}
```

这样 429 状态码也会触发自动重试机制。
