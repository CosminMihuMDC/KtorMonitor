[![Maven Central](https://img.shields.io/maven-central/v/ro.cosminmihu.ktor/ktor-monitor-logging?logo=apachemaven&label=Maven%20Central&link=https://search.maven.org/artifact/ro.cosminmihu.ktor/ktor-monitor-logging/)](https://search.maven.org/artifact/ro.cosminmihu.ktor/ktor-monitor-logging)
[![License](https://img.shields.io/badge/license-Apache%20License%202.0-blue.svg?label=Licence&logo=lintcode&logoColor=white&color=#3DA639)](https://github.com/CosminMihuMDC/KtorMonitor/blob/main/LICENSE)
[![Platforms](https://img.shields.io/badge/Platforms-Android%20+%20iOS%20+%20JVM%20+%20Wasm%20+%20Js-brightgreen?logo=kotlin&logoColor=white&color=8d69e0)](https://cosminmihumdc.github.io/KtorMonitor)
[![Slack](https://img.shields.io/badge/Slack-kotlinlang-4A164B?logo=sololearn&logoColor=white)](https://kotlinlang.slack.com/archives/C0AB9GA32H0)
[![JetBrains Klibs.io](https://img.shields.io/badge/JetBrains-klibs.io-4284F3?logo=jetbrains&logoColor=white)](https://klibs.io/project/CosminMihuMDC/KtorMonitor)
[![Documentation](https://img.shields.io/badge/Docs-gray?logo=readthedocs&logoColor=white)](https://cosminmihumdc.github.io/KtorMonitor)
[![API](https://img.shields.io/badge/API-gray?logo=codersrank&logoColor=white)](https://cosminmihumdc.github.io/KtorMonitor/api)
[![AI Skill](https://img.shields.io/badge/AI%20Skill-gray?logo=anthropic&logoColor=white)](.agents/skills/ktormonitor/SKILL.md)
[![GitHub stars](https://img.shields.io/github/stars/CosminMihuMDC/KtorMonitor)](https://github.com/CosminMihuMDC/KtorMonitor)
[![GitHub forks](https://img.shields.io/github/forks/CosminMihuMDC/KtorMonitor)](https://github.com/CosminMihuMDC/KtorMonitor/fork)

# <img src="./extra/ktor_monitor_ic_launcher.svg" width="35"/> KtorMonitor
Powerful tool to monitor [Ktor Client](https://ktor.io/), [OkHttp](https://square.github.io/okhttp/) and [http4k](https://www.http4k.org/) requests and responses, making it easier to debug and analyze network communication.

<img src="extra/readme/ktormonitor.png" alt="ktormonitor"/>

## 🌍 Live Demo

Try the live web demo: [DEMO](https://cosminmihu.ro/static/apps/ktormonitor/web/)

## ✨ Features

*   🌐**Ktor Network Monitoring**: Real-time interception and logging of [Ktor Client](https://ktor.io/) traffic.
*   🌐**OkHttp Network Monitoring**: Real-time interception and logging of [OkHttp](https://square.github.io/okhttp/) traffic.
*   🌐**http4k Network Monitoring**: Real-time interception and logging of [http4k](https://www.http4k.org/) traffic.
*   📱**Kotlin Multiplatform (KMP)**: Full support for **Android**, **iOS**, **Desktop (JVM)**, **Wasm**, and **JS**.
*   🛠️**Highly Configurable**: Customize retention periods, content length limits, and notification behavior.
*   🔒**Security First**: Redact sensitive headers (e.g., *Authorization*).
*   📂**Data Export**: Save request/response details to local files for easier debugging or sharing.
*   📤**Bulk Share**: Export multiple calls in JSON, Text, Markdown, cURL/Wget, or URLs for easy sharing and replay.
*   🎨**Rich Previews**: Built-in viewers for *JSON*, *XML*, *HTML*, *CSS*, *YAML*, *MARKDOWN*, *Form Data*, *Image* (*JPG*, *PNG*, *SVG*, *GIF*, *WEBP*).
*   📡**SSE & WebSockets**: Track one-way streams (*SSE*) and bidirectional traffic (*WebSockets*).
*   🛡️**Production Safe**: No-Op version to ensure monitoring code is excluded from your production builds.
*   🤖**AI Integration**: Install the [AI SKILL](.agents/skills/ktormonitor/SKILL.md) and let AI agents query calls via [MCP](https://cosminmihumdc.github.io/KtorMonitor/mcp/).

## 🤖 AI Integration

<details>
<summary><b>Install AI SKILL</b></summary>

Install the [AI SKILL](.agents/skills/ktormonitor/SKILL.md) (for Copilot, Claude, Cursor and others) using [skills.sh](https://www.skills.sh/):

```bash
npx skills add CosminMihuMDC/KtorMonitor --skill ktormonitor
```
</details>

<details>
<summary><b>Use MCP</b></summary>

Let AI agents (Copilot, Claude, Cursor, ...) query the calls captured by KtorMonitor at runtime, on
any platform, independent of the HTTP client used.

```kotlin
dependencies {
    debugImplementation("ro.cosminmihu.ktor:ktor-monitor-mcp:1.18.2")
    releaseImplementation("ro.cosminmihu.ktor:ktor-monitor-mcp-no-op:1.18.2")
}
```

```kotlin
KtorMonitor.MCP.start {
    appName = "MyApp" // recommended: shows which app is which in list_apps
    // host = "127.0.0.1"
    // port = 2991
    // token = null
}
```

See [MCP](https://cosminmihumdc.github.io/KtorMonitor/mcp/) for the companion JAR setup and
connectivity per platform.
</details>

## 📦 Setup (Kotlin Multiplatform) for [Ktor Client](https://ktor.io/)

### <img src="https://upload.wikimedia.org/wikipedia/commons/6/6b/Gradle_logo.svg" width="100"/>

```kotlin
kotlin {
    sourceSets {
        commonMain.dependencies {
            implementation("ro.cosminmihu.ktor:ktor-monitor-logging:1.18.2")
        }
    }
}
```

**For Release Builds (No-Op)**

To isolate KtorMonitor from release builds, use the `ktor-monitor-logging-no-op` variant. This ensures the monitor code is not included in production artifact.

```kotlin
kotlin {
    sourceSets {
        commonMain.dependencies {
            implementation("ro.cosminmihu.ktor:ktor-monitor-logging-no-op:1.18.2")
        }
    }
}
```

## 📦 Setup (Android) for [Ktor Client](https://ktor.io/)

### <img src="https://upload.wikimedia.org/wikipedia/commons/6/6b/Gradle_logo.svg" width="100"/>

```kotlin
dependencies {
    debugImplementation("ro.cosminmihu.ktor:ktor-monitor-logging:1.18.2")
    releaseImplementation("ro.cosminmihu.ktor:ktor-monitor-logging-no-op:1.18.2")
}
```

For ***Android minSdk < 26***, [Core Library Desugaring](https://developer.android.com/studio/write/java8-support#library-desugaring) is required.

### <img src="https://resources.jetbrains.com/storage/products/company/brand/logos/Ktor_icon.png" width="30"/> Install Ktor Client Plugin

```kotlin
HttpClient {
	
    install(KtorMonitorLogging) {  
        sanitizeHeader { header -> header == "Authorization" }  
        filter { request -> !request.url.host.contains("cosminmihu.ro") }  
        showNotification = true  
        retentionPeriod = RetentionPeriod.OneHour
        maxContentLength = ContentLength.Default
    }
}
```

- ```sanitizeHeader``` - sanitize sensitive headers to avoid their values appearing in the logs
- ```filter``` - filter logs for calls matching a predicate.
- ```showNotification``` - Keep track of latest requests and responses into notification. Default is **true**. Android and iOS only. Notifications permission needs to be granted.
- ```retentionPeriod``` - The retention period for the logs. Default is **1h**.
- ```maxContentLength``` - The maximum length of the content that will be logged. After this, body will be truncated. Default is **250_000**. To log the entire body use ```ContentLength.Full```.

## 📦 Setup (Android & JVM) for [OkHttp](https://square.github.io/okhttp/)

### <img src="https://upload.wikimedia.org/wikipedia/commons/6/6b/Gradle_logo.svg" width="100"/>

```kotlin
dependencies {
    debugImplementation("ro.cosminmihu.ktor:ktor-monitor-okhttp-interceptor:1.18.2")
    releaseImplementation("ro.cosminmihu.ktor:ktor-monitor-okhttp-interceptor-no-op:1.18.2")
}
```

For ***Android minSdk < 26***, [Core Library Desugaring](https://developer.android.com/studio/write/java8-support#library-desugaring) is required.

### <img src="https://pw-renderer-production-c.squarecdn.com/6d6a21f1ace5b8a7c93127a6f77087418f6ac596/_svelte/favicon.ico" width="30" style="background:#eee;"/> Install OkHttp Interceptor

```kotlin
OkHttpClient.Builder()
    .addInterceptor(
        KtorMonitorInterceptor {
            sanitizeHeader { header -> header == "Authorization" }
            filter { request -> !request.url.host.contains("cosminmihu.ro") }
            showNotification = true
            retentionPeriod = RetentionPeriod.OneHour
            maxContentLength = ContentLength.Default
        }
    )
    .build()
```

- ```sanitizeHeader``` - sanitize sensitive headers to avoid their values appearing in the logs
- ```filter``` - filter logs for calls matching a predicate.
- ```showNotification``` - Keep track of latest requests and responses into notification. Default is **true**. Android and iOS only. Notifications permission needs to be granted.
- ```retentionPeriod``` - The retention period for the logs. Default is **1h**.
- ```maxContentLength``` - The maximum length of the content that will be logged. After this, body will be truncated. Default is **250_000**. To log the entire body use ```ContentLength.Full```.

> **Note:** Install it with `addInterceptor`, not `addNetworkInterceptor`. OkHttp does not run network interceptors for WebSocket calls, so a WebSocket handshake would not be logged. To also log WebSocket frames, open the socket with `client.newMonitoredWebSocket(request, listener)` instead of `client.newWebSocket(...)`. With `addInterceptor`, redirects are logged as a single call.

## 📦 Setup (Android & JVM) for [http4k](https://www.http4k.org/)

### <img src="https://upload.wikimedia.org/wikipedia/commons/6/6b/Gradle_logo.svg" width="100"/>

```kotlin
dependencies {
    debugImplementation("ro.cosminmihu.ktor:ktor-monitor-http4k-filter:1.18.2")
    releaseImplementation("ro.cosminmihu.ktor:ktor-monitor-http4k-filter-no-op:1.18.2")
}
```

For ***Android minSdk < 26***, [Core Library Desugaring](https://developer.android.com/studio/write/java8-support#library-desugaring) is required.

### <img src="https://images.opencollective.com/http4k/4b91f7a/logo/256.png" width="30" style="background:#eee;"/> Install http4k Filter

```kotlin
KtorMonitorFilter {
    sanitizeHeader { header -> header == "Authorization" }
    filter { request -> !request.uri.host.contains("cosminmihu.ro") }
    showNotification = true
    retentionPeriod = RetentionPeriod.OneHour
    maxContentLength = ContentLength.Default
}.then(JavaHttpClient())
```

- ```sanitizeHeader``` - sanitize sensitive headers to avoid their values appearing in the logs
- ```filter``` - filter logs for calls matching a predicate.
- ```showNotification``` - Keep track of latest requests and responses into notification. Default is **true**. Android only. Notifications permission needs to be granted.
- ```retentionPeriod``` - The retention period for the logs. Default is **1h**.
- ```maxContentLength``` - The maximum length of the content that will be logged. After this, body will be truncated. Default is **250_000**. To log the entire body use ```ContentLength.Full```.

## 🧩 Integration

Add the UI component to your application based on your targeted platform.

<details>
<summary><b>Compose Multiplatform (Common)</b></summary>

* Use ```KtorMonitor``` Composable

```kotlin
@Composable
fun Composable() {
    KtorMonitor()
}
```
</details>

<details>
<summary><b>Android</b></summary>

- If ```showNotification = true``` and **android.permission.POST_NOTIFICATIONS** is granted, the library will display a notification showing a summary of ongoing KTOR activity. Tapping on the notification launches the full ```KtorMonitor```.
- Apps can optionally use the ```KtorMonitor()``` Composable directly into own Composable code.
- For ***Android minSdk < 26***, [Core Library Desugaring](https://developer.android.com/studio/write/java8-support#library-desugaring) is required.
</details>

<details>
<summary><b>iOS</b></summary>

* If ```showNotification = true``` and notification permission is granted, the library will display a notification showing a summary of ongoing KTOR activity.

* Use ```KtorMonitorViewController```

```kotlin
fun MainViewController() = KtorMonitorViewController()
```

```swift
struct KtorMonitorView: UIViewControllerRepresentable {
    func makeUIViewController(context: Context) -> UIViewController {
        MainViewControllerKt.MainViewController()
    }

    func updateUIViewController(_ uiViewController: UIViewController, context: Context) {}
}

struct ContentView: View {
    var body: some View {
        KtorMonitorView()
                .ignoresSafeArea()
    }
}
```
</details>

<details>
<summary><b>Desktop (Compose)</b></summary>

* Use ```KtorMonitorWindow``` Composable

```kotlin
fun main() = application {

    var showKtorMonitor by rememberSaveable { mutableStateOf(false) }
    KtorMonitorWindow(
        onCloseRequest = { showKtorMonitor = false },
        show = showKtorMonitor
    )

}
```

* Use ```KtorMonitorWindow``` Composable with ```KtorMonitorMenuItem```

```kotlin
fun main() = application {

    var showKtorMonitor by rememberSaveable { mutableStateOf(false) }
    Tray(
        icon = painterResource(Res.drawable.ic_launcher),
        menu = {
            KtorMonitorMenuItem { showKtorMonitor = true }
        }
    )

    KtorMonitorWindow(
        show = showKtorMonitor,
        onCloseRequest = { showKtorMonitor = false }
    )

}
```
</details>

<details>
<summary><b>Desktop (Swing)</b></summary>

* Use ```KtorMonitorPanel``` Swing Panel

```kotlin
fun main() = application {

    SwingUtilities.invokeLater {
        val frame = JFrame()
        frame.add(KtorMonitorPanel, BorderLayout.CENTER)
        frame.isVisible = true
    }

}
```
</details>

<details>
<summary><b>Wasm / Js</b></summary>

* Web targets store the data with SQLite WASM and need a small Web Worker (`WebWorkerSQLiteDriver` does not ship one).
  Copy [`sqlite.worker.js`](https://github.com/CosminMihuMDC/KtorMonitor/blob/main/sample/ktor/webApp/webpack-resources/sqlite.worker.js)
  into your web project (e.g. `{project}/webpack-resources/sqlite.worker.js`) and alias it in webpack.
  The data is kept in memory, so no special HTTP headers are required.

```javascript
// {project}/webpack.config.d/sqlite.js
const path = require('path');

config.resolve = {
    modules: ['node_modules', path.resolve(__dirname, '../../node_modules')],
    fallback: {
        fs: false,
        path: false,
        crypto: false,
        os: false,
    },
    alias: {
        ...(config.resolve && config.resolve.alias),
        'ktor-monitor-sqlite-worker/sqlite.worker.js': path.resolve(__dirname, '../../../../webpack-resources/sqlite.worker.js'),
    },
};
```

```kotlin
ComposeViewport {
    App()
}
```
</details>

## 🏗️ Architecture

```mermaid
flowchart TD

subgraph group_capture["Traffic capture"]
  node_ktor["Ktor logging"]
  node_ktorrequest["Request capture<br/>[Request.kt]"]
  node_ktorresponse["Response capture<br/>[Response.kt]"]
  node_okhttp["OkHttp interceptor"]
  node_http4k["http4k filter"]
end

subgraph group_storage["Recording and storage"]
  node_bridge["Library bridge"]
  node_streams["Stream recorder<br/>[StreamRecorder.kt]"]
  node_dao[("Call storage<br/>[LibraryDao.kt]")]
  node_events[("Stream events<br/>[StreamEvent.kt]")]
  node_database[("Platform database<br/>[LibraryDatabase.kt]")]
end

subgraph group_inspect["Inspection and export"]
  node_ui["Monitor interface<br/>[MainUI.kt]"]
  node_calllist["Call list<br/>[ListScreen.kt]"]
  node_detail["Call details<br/>[DetailScreen.kt]"]
  node_formatters["Body previews<br/>[Json.kt]"]
  node_exports["Export tools"]
end

subgraph group_mcp["MCP access"]
  node_mcpclient["MCP client<br/>[McpClient.kt]"]
  node_query["MCP query use case<br/>[McpQueryUseCase.kt]"]
  node_companion["MCP companion<br/>[Main.kt]"]
  node_registry[("App registry<br/>[AppRegistry.kt]")]
  node_mcpserver["MCP server<br/>[McpServer.kt]"]
end

subgraph group_platform["Platform support"]
  node_platform["Platform adapters<br/>[DatabaseFactory.kt]"]
  node_notifications["Notifications"]
end

node_app(("HTTP client app"))
node_agent(("AI agent"))

node_app -->|"uses plugin"| node_ktor
node_app -->|"uses interceptor"| node_okhttp
node_app -->|"monitors traffic"| node_http4k
node_ktor -.->|"captures request"| node_ktorrequest
node_ktor -.->|"captures response"| node_ktorresponse
node_ktorrequest -->|"saves request"| node_bridge
node_ktorresponse -->|"saves response"| node_bridge
node_okhttp -->|"records calls"| node_bridge
node_okhttp -->|"records streams"| node_streams
node_http4k -->|"records calls"| node_bridge
node_http4k -->|"records streams"| node_streams
node_bridge -->|"persists calls"| node_dao
node_streams -->|"appends events"| node_bridge
node_streams -->|"records event data"| node_events
node_query -->|"reads calls"| node_dao
node_bridge -->|"dispatches query"| node_query
node_ui -.->|"shows calls"| node_calllist
node_ui -.->|"opens details"| node_detail
node_detail -.->|"renders bodies"| node_formatters
node_calllist -.->|"offers exports"| node_exports
node_agent -->|"queries calls"| node_companion
node_companion -->|"creates registry"| node_registry
node_companion -->|"starts server"| node_mcpserver
node_mcpclient -.->|"requests data"| node_query
node_mcpclient -.->|"connects WebSocket"| node_companion
node_database -.->|"uses platform factory"| node_platform
node_platform -.->|"enables platform UI"| node_notifications

click node_ktor "https://github.com/cosminmihumdc/ktormonitor/blob/main/ktor/library-ktor/src/commonMain/kotlin/ro/cosminmihu/ktor/monitor/KtorMonitorLogging.kt"
click node_ktorrequest "https://github.com/cosminmihumdc/ktormonitor/blob/main/ktor/library-ktor/src/commonMain/kotlin/ro/cosminmihu/ktor/monitor/api/util/Request.kt"
click node_ktorresponse "https://github.com/cosminmihumdc/ktormonitor/blob/main/ktor/library-ktor/src/commonMain/kotlin/ro/cosminmihu/ktor/monitor/api/util/Response.kt"
click node_okhttp "https://github.com/cosminmihumdc/ktormonitor/blob/main/okhttp/library-okhttp/src/commonMain/kotlin/ro/cosminmihu/ktor/monitor/KtorMonitorInterceptor.kt"
click node_http4k "https://github.com/cosminmihumdc/ktormonitor/blob/main/http4k/library-http4k/src/commonMain/kotlin/ro/cosminmihu/ktor/monitor/KtorMonitorFilter.kt"
click node_bridge "https://github.com/cosminmihumdc/ktormonitor/blob/main/core/library/src/commonMain/kotlin/ro/cosminmihu/ktor/monitor/InternalLibraryBridge.kt"
click node_streams "https://github.com/cosminmihumdc/ktormonitor/blob/main/core/library/src/commonMain/kotlin/ro/cosminmihu/ktor/monitor/StreamRecorder.kt"
click node_dao "https://github.com/cosminmihumdc/ktormonitor/blob/main/core/library/src/commonMain/kotlin/ro/cosminmihu/ktor/monitor/db/LibraryDao.kt"
click node_events "https://github.com/cosminmihumdc/ktormonitor/blob/main/core/library/src/commonMain/kotlin/ro/cosminmihu/ktor/monitor/db/StreamEvent.kt"
click node_database "https://github.com/cosminmihumdc/ktormonitor/blob/main/core/library/src/commonMain/kotlin/ro/cosminmihu/ktor/monitor/db/LibraryDatabase.kt"
click node_ui "https://github.com/cosminmihumdc/ktormonitor/blob/main/core/library/src/commonMain/kotlin/ro/cosminmihu/ktor/monitor/ui/main/MainUI.kt"
click node_calllist "https://github.com/cosminmihumdc/ktormonitor/blob/main/core/library/src/commonMain/kotlin/ro/cosminmihu/ktor/monitor/ui/list/ListScreen.kt"
click node_detail "https://github.com/cosminmihumdc/ktormonitor/blob/main/core/library/src/commonMain/kotlin/ro/cosminmihu/ktor/monitor/ui/detail/DetailScreen.kt"
click node_formatters "https://github.com/cosminmihumdc/ktormonitor/blob/main/core/library/src/commonMain/kotlin/ro/cosminmihu/ktor/monitor/ui/detail/formater/Json.kt"
click node_exports "https://github.com/cosminmihumdc/ktormonitor/tree/main/core/library/src/commonMain/kotlin/ro/cosminmihu/ktor/monitor/domain"
click node_mcpclient "https://github.com/cosminmihumdc/ktormonitor/blob/main/mcp/library-mcp/src/commonMain/kotlin/ro/cosminmihu/ktor/monitor/mcp/McpClient.kt"
click node_query "https://github.com/cosminmihumdc/ktormonitor/blob/main/core/library/src/commonMain/kotlin/ro/cosminmihu/ktor/monitor/domain/McpQueryUseCase.kt"
click node_companion "https://github.com/cosminmihumdc/ktormonitor/blob/main/mcp/companion/src/main/kotlin/ro/cosminmihu/ktor/monitor/mcp/companion/Main.kt"
click node_registry "https://github.com/cosminmihumdc/ktormonitor/blob/main/mcp/companion/src/main/kotlin/ro/cosminmihu/ktor/monitor/mcp/companion/AppRegistry.kt"
click node_mcpserver "https://github.com/cosminmihumdc/ktormonitor/blob/main/mcp/companion/src/main/kotlin/ro/cosminmihu/ktor/monitor/mcp/companion/McpServer.kt"
click node_platform "https://github.com/cosminmihumdc/ktormonitor/blob/main/core/library/src/androidMain/kotlin/ro/cosminmihu/ktor/monitor/db/DatabaseFactory.kt"
click node_notifications "https://github.com/cosminmihumdc/ktormonitor/blob/main/core/library/src/androidMain/kotlin/ro/cosminmihu/ktor/monitor/ui/notification/NotificationManager.kt"

classDef toneNeutral fill:#f8fafc,stroke:#334155,stroke-width:1.5px,color:#0f172a
classDef toneBlue fill:#dbeafe,stroke:#2563eb,stroke-width:1.5px,color:#172554
classDef toneAmber fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#78350f
classDef toneMint fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px,color:#14532d
classDef toneRose fill:#ffe4e6,stroke:#e11d48,stroke-width:1.5px,color:#881337
classDef toneIndigo fill:#e0e7ff,stroke:#4f46e5,stroke-width:1.5px,color:#312e81
classDef toneTeal fill:#ccfbf1,stroke:#0f766e,stroke-width:1.5px,color:#134e4a
class node_ktor,node_ktorrequest,node_ktorresponse,node_okhttp,node_http4k,node_app toneBlue
class node_bridge,node_streams,node_dao,node_events,node_database toneAmber
class node_ui,node_calllist,node_detail,node_formatters,node_exports toneMint
class node_mcpclient,node_query,node_companion,node_registry,node_mcpserver toneRose
class node_platform,node_notifications,node_agent toneIndigo
```

## ✍️ Feedback

Found a bug or have a feature request? [File an issue](https://github.com/CosminMihuMDC/KtorMonitor/issues/new).

## 🙌 Acknowledgments

[![Kotlin](https://img.shields.io/badge/2.4.21-white?logo=kotlin&logoColor=white&color=7F52FF)](http://kotlinlang.org)
[![Compose Multiplatform](https://img.shields.io/badge/1.13.0-white?logo=jetpackcompose&logoColor=white&color=4284F3)](https://www.jetbrains.com/lp/compose-multiplatform)
[![Android](https://img.shields.io/badge/Android%2017-white?logo=android&logoColor=white&color=34A853)](https://developer.android.com/about/versions)
[![Ktor](https://img.shields.io/badge/3.6.0-white?logo=ktor&logoColor=white&color=087CFA)](https://ktor.io)
[![OkHttp](https://img.shields.io/badge/5.5.0-white?logo=square&logoColor=white&color=003B57)](https://square.github.io/okhttp/)
[![http4k](https://img.shields.io/badge/6.61.0.0-white?logo=httpie&logoColor=white&color=087CFA)](https://www.http4k.org/)
[![Room](https://img.shields.io/badge/3.0.3-white?logo=sqlite&logoColor=white&color=003B57)](https://developer.android.com/jetpack/androidx/releases/room3)

Community discussions on Slack — join us in the [#ktormonitor](https://kotlinlang.slack.com/archives/C0AB9GA32H0) channel.
<br>
Documentation is available at [KtorMonitor Documentation](https://cosminmihumdc.github.io/KtorMonitor).
<br>
API is available at [KtorMonitor API](https://cosminmihumdc.github.io/KtorMonitor/api).
<br>
KtorMonitor is available also on JetBrains' [klibs.io](https://klibs.io/project/CosminMihuMDC/KtorMonitor).
<br>
KtorMonitor on [Context7](https://context7.com/cosminmihumdc/ktormonitor).
<br>
<br>
Some parts of this project are reusing ideas that are originally coming from [Chucker](https://github.com/ChuckerTeam/chucker).
<br>
Thanks to ChuckerTeam for Chucker!
<br>
Thanks to JetBrains for Ktor and Kotlin!
<br>
<br>
Medium article: [Ktor Monitor](https://medium.com/@cosmin.mihu/ktormonitor-debug-and-analyze-ktor-client-network-traffic-411c66061baf)

## 💸 Sponsors
KtorMonitor is maintained and improved during nights, weekends and whenever team has free time. If you use KtorMonitor in your project, please consider sponsoring us.

You can sponsor us by clicking [<span style="color:#bf3989">♥ Sponsor</span>](https://github.com/sponsors/CosminMihuMDC).
<br>
<a href="https://www.buymeacoffee.com/cosminmihu" target="_blank"><img src="https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png" alt="Buy Me A Coffee" style="height: 41px !important;width: 174px !important;box-shadow: 0px 3px 2px 0px rgba(190, 190, 190, 0.5) !important;-webkit-box-shadow: 0px 3px 2px 0px rgba(190, 190, 190, 0.5) !important;" ></a>

## 🙏🏻 Credits

KtorMonitor is brought to you by these [contributors](https://github.com/CosminMihuMDC/KtorMonitor/graphs/contributors).
