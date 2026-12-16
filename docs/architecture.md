# KtorMonitor Architecture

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
