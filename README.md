# AFS

AFS 是一组面向 Android 的文件系统抽象库，用统一的 `FileInstance` API 访问不同来源的文件：

- 本地文件与 Android `content://` 文档树
- 内存文件系统
- FTP / FTPS / SFTP / SMB / WebDAV / HTTP(S) 远程文件
- ZIP 归档内文件
- 文件图标、文件类型判断等 UI/扩展能力

项目同时提供基于 `java.nio.file.spi.FileSystemProvider` 和 `ServiceLoader` 的自动发现能力。只要应用依赖了对应模块，相关文件系统实现就会被注册。

## 模块

| 模块 | 说明 |
| --- | --- |
| `file-system` | 核心 API，包含 `FileInstance`、路径工具、文件属性模型和复制/移动/删除操作。 |
| `file-system-local` | Android 本地文件、`file://`、`content://`、SAF 权限请求和常见存储路径适配。 |
| `file-system-memory` | 基于 NIO/Jimfs 的 `memory://` 文件系统实现，适合测试或临时文件场景。 |
| `file-system-remote` | 远程协议实现，支持 `ftp`、`ftps`、`ftp_es`、`sftp`、`smb`、`webdav`、`http`、`https`。 |
| `file-system-archive` | ZIP 归档读取和嵌套文件访问。 |
| `file-system-ktx` | 常用扩展函数和文件类型图标资源。 |
| `app` | 示例 Android 应用。 |

`file-system-root` 目前未在 `settings.gradle.kts` 中启用。

## 集成

AFS 支持 Android API 26 及以上。当前源码使用的 `compileSdk` 见 [Gradle 版本目录](gradle/libs.versions.toml)。

AFS 发布到 Maven Central。依赖 `file-system-remote` 时还需配置 JitPack，以解析其依赖的 Sardine Android。

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven("https://jitpack.io") {
            content {
                includeModule("com.github.thegrizzlylabs", "sardine-android")
            }
        }
    }
}
```

从 [GitHub Releases](https://github.com/storytellerF/AFS/releases) 选择已发布到 Maven Central 的版本，按需引入模块。以下示例使用 `0.0.1-alpha2`。

```kotlin
dependencies {
    val afsVersion = "0.0.1-alpha2"
    implementation("io.github.storytellerf:file-system:$afsVersion")
    implementation("io.github.storytellerf:file-system-local:$afsVersion")
    implementation("io.github.storytellerf:file-system-memory:$afsVersion")
    implementation("io.github.storytellerf:file-system-remote:$afsVersion")
    implementation("io.github.storytellerf:file-system-archive:$afsVersion")
    implementation("io.github.storytellerf:file-system-ktx:$afsVersion")
}
```

## 基础用法

以下代码适用于 `0.0.1-alpha2`，在协程或 `suspend` 函数中调用。使用当前源码构建时参见 [Context 初始化](#context-初始化)。引入 `file-system-local` 后，可访问应用的内部文件目录。

```kotlin
import android.net.Uri
import com.storyteller_f.file_system.getFileInstance
import com.storyteller_f.file_system.instance.FileCreatePolicy

val directory = getFileInstance(context, Uri.fromFile(context.filesDir))
val info = directory?.getFileInfo()
val children = directory?.list()
val child = directory?.toChild(
    name = "new.txt",
    policy = FileCreatePolicy.Create(isFile = true)
)
```

创建目录时使用 `FileCreatePolicy.Create(isFile = false)`。跨文件系统进入子路径时可使用 `toChildEfficiently`。引入 `file-system-archive` 后，可以用同一方法读取 ZIP 内部的路径。以下示例假设内部文件目录里已有 `demo.zip`，其中包含 `nested` 条目。

```kotlin
import android.net.Uri
import com.storyteller_f.file_system.getFileInstance
import com.storyteller_f.file_system.toChildEfficiently
import java.io.File

val archive = getFileInstance(context, Uri.fromFile(File(context.filesDir, "demo.zip")))
val nested = archive?.toChildEfficiently(context, "nested")
```

引入 `file-system-remote` 后，用 `RemoteSpec.toUri()` 构建 FTP、FTPS、SFTP 和 WebDAV 的 URI，用 `ShareSpec.toUri()` 构建 SMB 共享的 URI。HTTP(S) 可以直接使用 URL。

```kotlin
import android.net.Uri
import com.storyteller_f.file_system_remote.RemoteSchemes
import com.storyteller_f.file_system_remote.RemoteSpec
import com.storyteller_f.file_system_remote.ShareSpec

val sftpUri = RemoteSpec("example.com", 22, "user", "password", RemoteSchemes.SFTP).toUri()
val smbUri = ShareSpec("example.com", 445, "user", "password", RemoteSchemes.SMB, "share").toUri()
val httpsUri = Uri.parse("https://example.com/file.txt")
```

与本地 URI 一样，将这些 URI 传给 `getFileInstance`。

### Context 初始化

当前主分支的 `file-system` 通过 AndroidX Startup 自动保存 application context。`getFileInstance(uri, policy)`、`getFileSystemPrefix(uri)`、`toChildEfficiently(name, policy)` 和 `toParentEfficiently()` 均无需传入 Context；旧调用需删除 Context 参数。工厂接口仍接收由核心模块提供的 application context。

如果宿主禁用了 Startup 自动初始化，请在首次访问文件前调用 `AppInitializer.getInstance(context).initializeComponent(FileSystemInitializer::class.java)`。其他 Startup initializer 如果需要访问 AFS，应将 `FileSystemInitializer::class.java` 加入其 `dependencies()`。

## 开发

构建、测试、发布及文件系统扩展说明见 [开发与验证](DEVELOPMENT.md)。
