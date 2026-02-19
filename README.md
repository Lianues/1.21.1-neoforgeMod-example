# NeoForge 1.21.1 模组模板

这是一个适用于 **Minecraft 1.21.1 + NeoForge** 的基础模板项目。

---

## 1. 环境要求

- **JDK 21**（必须）
- Git
- IDE（推荐 IntelliJ IDEA）
- 不需要预装 Gradle（本项目已包含 Gradle Wrapper）

> 先确认 Java 版本：
>
> ```powershell
> java -version
> ```
>
> 输出中应包含 `21`。

---

## 2. 从 Git 克隆后，到可运行 `runClient` 的完整命令（Windows）

### PowerShell / CMD 通用

```powershell
# 1) 克隆项目
git clone <你的仓库地址>

# 2) 进入项目目录
cd neoforge模版

# 3) 检查 Wrapper 是否可用（会自动下载对应 Gradle）
.\gradlew.bat --version

# 4) 查看可用任务（确认有 runClient）
.\gradlew.bat tasks --all

# 5) 启动 Minecraft 客户端开发环境（会加载你的模组）
.\gradlew.bat runClient
```

> 首次执行会下载 Minecraft / NeoForge 依赖，耗时较长是正常现象。

---

## 3. 调试（断点）

### 方式 A：直接运行测试

```powershell
.\gradlew.bat runClient
```

### 方式 B：远程调试（可下断点）

```powershell
.\gradlew.bat runClient --debug-jvm
```

然后在 IDE 中附加远程调试：

- Host: `localhost`
- Port: `5005`

---

## 4. 常用任务

```powershell
# 客户端开发运行
.\gradlew.bat runClient

# 服务端开发运行
.\gradlew.bat runServer

# 数据生成（如方块状态、模型、语言等）
.\gradlew.bat runData

# 构建产物
.\gradlew.bat build
```

---

## 5. 常见问题

### Q1：没有 `runClient` 任务

先执行：

```powershell
.\gradlew.bat tasks --all
```

如果仍没有，通常是 Gradle 同步或网络问题，建议：

1. 用 Wrapper 命令重新拉依赖：
   ```powershell
   .\gradlew.bat --refresh-dependencies
   ```
2. IDE 中 Reload Gradle Project
3. 确认 `JAVA_HOME` 指向 JDK 21

### Q2：出现全局 Gradle 报错（Groovy/版本冲突）

请不要使用系统 `gradle` 命令，统一使用：

```powershell
.\gradlew.bat <task>
```

---

## 6. 你通常需要修改的文件

- `gradle.properties`（`mod_id`、`mod_name`、作者、版本等）
- `src/main/java/.../ExampleMod.java`（主模组类）
- `src/main/resources/META-INF/neoforge.mods.toml`（模组元信息）
