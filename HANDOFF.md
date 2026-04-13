# TRex Stateless GUI — 适配 trex-core v3.06 工作交接文档

## 项目背景

trex-stateless-gui 是 TRex 流量发生器的 JavaFX 桌面 GUI，最后一次发布 v4.5.6（2019年9月），仅支持 trex-core ≤ v2.87。连接 v2.88+ 的 trex-core 会报错：`RPC version mismatch: server STL API 5.0, client 4.6`。

本次工作的目标是修改 GUI 源码，使其兼容 trex-core v3.06。

## 已完成的工作

### Phase 1 — 握手协议适配 ✅

核心问题：trex-core v2.88+ 将 RPC 握手方法从 `api_sync` 改为 `api_sync_v2`，参数格式从嵌套数组改为扁平对象。

**修改了 4 个文件**（共 47 行改动）：

#### 1. `src/main/java/com/exalttech/trex/core/RPCMethods.java`
- 版本常量：`API_VERSION_MAJOR=4, API_VERSION_MINOR=0, API_VERSION_TYPE="core"` → `API_VERSION_MAJOR=5, API_VERSION_MINOR=1, API_VERSION_NAME="STL"`
- `serverApiSync()` 方法完全重写：
  - 使用 `api_sync_v2` 方法名
  - 发送扁平参数 `{"name":"STL", "major":5, "minor":1}`
  - 新增版本协商回退：若服务端返回 Version mismatch，解析服务端版本号并用其重试
  - 从扁平响应 `result.api_h` 读取 API handler

#### 2. `src/main/java/com/exalttech/trex/core/ConnectionManager.java`
- Line 244：`"api_sync".equals(cmd)` → `"api_sync".equals(cmd) || "api_sync_v2".equals(cmd)`
- 确保握手阶段不注入 `api_h` token

#### 3. `src/main/java/com/exalttech/trex/remote/models/apisync/Result.java`
- 新增 `@JsonProperty("api_h") private String apiH` 字段 + getter/setter
- 支持 `api_sync_v2` 的响应格式

#### 4. `gradle/wrapper/gradle-wrapper.properties`
- Gradle 4.2.1 → 4.10.3（兼容 trex-java-sdk v1.70 的构建要求）

### Phase 2 — SDK 升级 ✅

- `trex-java-sdk` 升级到 v1.70（最后一个 Jackson 2.x 兼容版本）
- v1.70 原生支持 `api_sync_v2` + API 版本 5.0
- 需修改 SDK 的 `build.gradle`：删除 `nexus-staging` 插件（第6行 `id 'io.codearte.nexus-staging' version '0.30.0'`）和文件末尾的 `nexusStaging { ... }` 配置块

### 验证状态

- ✅ SDK subproject 编译通过（`./gradlew :trex-java-sdk:compileJava`）
- ✅ Model 类（Result.java 等）编译通过
- ✅ 逻辑验证测试 4/4 通过（api_sync_v2 参数格式、版本协商正则、api_h 注入控制）
- ⚠️ 完整 GUI 编译需要包含 JavaFX 的 JDK 8（如 BellSoft Liberica Full 或 Azul Zulu FX）
- ❌ 尚未在 trex-core v3.06 实例上进行集成测试

## 待完成的工作

### Phase 3 — Windows 构建与集成测试（高优先级）

1. **搭建 Windows 构建环境**
   - 安装含 JavaFX 的 JDK 8（推荐 BellSoft Liberica JDK 8 Full）
   - 安装 Inno Setup 5（生成 .exe 需要）
   - 设置 `JAVA_HOME` 环境变量

2. **克隆三个仓库（平级目录结构）**
   ```
   C:\dev\
   ├── trex-stateless-gui\    ← 本仓库
   ├── trex-java-sdk\         ← checkout 到 v1.70，删除 nexus-staging 插件
   └── trex-packet-editor\    ← 从 github.com/cisco-system-traffic-generator/trex-packet-editor 克隆
   ```

3. **编译验证**
   ```bash
   cd trex-stateless-gui
   gradlew.bat build -x test
   ```

4. **生成 .exe**
   ```bash
   gradlew.bat jfxNative
   ```
   产物在 `build/jfx/native/`

5. **连接 trex-core v3.06 实例进行集成测试**
   - 测试连接握手（api_sync_v2）是否成功
   - 测试端口 acquire / release
   - 测试流量启停（start / stop / pause / resume traffic）
   - 测试统计数据获取（port stats, latency stats, flow stats）
   - 测试端口属性设置（L2 / L3 配置）
   - 测试流（stream）的增删改查

### Phase 4 — 可能的后续修复（取决于 Phase 3 测试结果）

集成测试中可能发现的问题：

1. **RPC 方法参数/返回值变化**：虽然方法名没变（ping, acquire, start_traffic 等），但 v3.06 可能修改了某些参数的格式或新增了必填字段
2. **统计数据格式变化**：flow_stats / latency_stats 的 JSON 结构可能有变化
3. **新增功能支持**：v3.06 可能有新的 RPC 方法（GUI 不调用不影响基本功能，但可以考虑支持）

## 技术架构要点（供后续开发参考）

### 双通道通信架构

GUI 有两条并行的 ZMQ 通信路径：
1. **自建通道**：`ConnectionManager.sendRequest()` / `sendRPCRequest()` — 手工构建 JSON-RPC 2.0 请求
2. **SDK 通道**：通过 `TRexClient`（来自 trex-java-sdk）

`api_sync_v2` 握手走自建通道（路径1），所以即使 SDK 升级了，GUI 自身的 RPC 代码也必须修改（已完成）。

### 关键文件

| 文件 | 职责 |
|---|---|
| `RPCMethods.java` | API 版本握手 + 核心 RPC 方法封装 |
| `ConnectionManager.java` | ZMQ 连接管理、消息收发、api_h 注入 |
| `Constants.java` | RPC 方法名常量 |
| `RPCCommands.java` | 额外的 RPC 命令（PG ID stats 等）|
| `Result.java` | api_sync 响应模型 |

### SDK 版本选择理由

选择 v1.70 而非最新 v1.71，因为 v1.71 迁移到了 Jackson 3.x（`tools.jackson` 包），与 GUI 使用的 Jackson 2.x（`com.fasterxml.jackson`）不兼容。v1.70 是最后一个 Jackson 2.x 版本，同时已包含所有必要的 v3.x 兼容性改动。

## 相关链接

- GUI 仓库：https://github.com/cisco-system-traffic-generator/trex-stateless-gui
- SDK 仓库：https://github.com/cisco-system-traffic-generator/trex-java-sdk
- Packet Editor：https://github.com/cisco-system-traffic-generator/trex-packet-editor
- trex-core：https://github.com/cisco-system-traffic-generator/trex-core
- Issue #131（版本不匹配）：https://github.com/cisco-system-traffic-generator/trex-stateless-gui/issues/131
- Issue #147（SDK 升级请求）：https://github.com/cisco-system-traffic-generator/trex-stateless-gui/issues/147
