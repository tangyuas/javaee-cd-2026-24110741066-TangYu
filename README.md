# 知序 · AI 学习工作室

> 一个用 **Java EE 8（javax.servlet）+ Struts 2.5 + Spring 5.3 + MySQL 8** 构建的 Web AI 学习助手，
> 以 **Tomcat 9 + JDK 8/11 + Maven** 为固定运行基线，可直接打成 WAR 部署。

![知序首页](docs/preview.png)

| 项目信息 | 内容 |
|---|---|
| 题目名称 | 知序 · AI 学习工作室（AI 学习助手） |
| 抽题编号 | （以《选题确认单》为准） |
| 姓名 / 学号 / 班级 | 唐宇 / 24110741066 / 软工 2 班 |
| 仓库地址 | <https://github.com/tangyuas/javaee-cd-2026-24110741066-TangYu> |
| 打包方式 | WAR（`target/learning-assistant.war`），部署到外部 Tomcat 9 |
| 技术基线 | Java EE 8 / `javax.*`、Tomcat 9.x、JDK 8 或 11、MySQL 8.x（**未使用 Jakarta EE**） |

---

## 一、项目简介

知序面向大学生，是一个"启发式对话 + 周学习路线 + 诊断测验 + 学习统计"的单用户学习工作台。
它不套一个聊天框就结束：对话会先定位卡点再给最小提示，学习目标会被拆成可验收的周计划，
测验会即时判分并把结果写回主题掌握度，首页把连续学习天数、周投入、正确率与最近活动汇总成"学习脉搏"。

没有配置模型密钥时，整条产品链路自动使用本地演示内容（DemoContent），仍然可以完整体验；
配置任意 OpenAI Chat Completions 兼容接口后，切换为真实模型生成。

---

## 二、技术栈

### 2.1 运行与构建环境

| 类别 | 选型 | 版本 / 约束 |
|---|---|---|
| JDK | **JDK 8 或 JDK 11** | `source/target = 1.8`；JDK 9+ 编译时由 `jdk9-plus` profile 启用 `release=8`，字节码 major version 52 |
| Web 容器 | **Apache Tomcat 9.0.x** | `javax.servlet` 命名空间；**不使用 Tomcat 10/11** |
| 构建工具 | **Apache Maven**（仓库自带 Maven Wrapper 3.3.4 → Maven 3.10.0） | `mvnw` / `mvnw.cmd`，`<packaging>war</packaging>` |
| 数据库 | **MySQL 8.0.x** | InnoDB、`utf8mb4`、`utf8mb4_0900_ai_ci` |
| 操作系统 | Windows 11 / Linux 均可 | 部署脚本为 Windows `.cmd`，Linux 见 [Deploy.md](Deploy.md) |

### 2.2 后端技术栈

| 层次 | 选型 | 版本 | 说明 |
|---|---|---|---|
| Java EE API | Servlet 4.0 + JSP 2.3 | `javax.servlet-api 4.0.1`、`javax.servlet.jsp-api 2.3.3`（provided） | 由 Tomcat 9 提供实现 |
| Web 框架 | **Apache Struts 2.5.33** | `struts2-core` + `struts2-spring-plugin` | `StrutsPrepareAndExecuteFilter` 只映射 `/api/*`；Action 为 Spring prototype bean；关闭动态方法调用、启用 `strict-method-invocation` |
| IoC 容器 | **Spring Framework 5.3.39** | `spring-context` / `spring-web` / `spring-jdbc` / `spring-tx`（BOM 锁定） | `web.xml` 中 `ContextLoaderListener` 加载 `applicationContext.xml`，组件扫描 + `@Service`/`@Repository`/`@Component` |
| 控制层 | **Struts 2.5 Action**（`action` 包，prototype） | 9 个 Action，均继承 `BaseApiAction` | 不使用 Spring MVC：主代码中**没有** `@Controller`、`@RequestMapping`，也不存在 `controller` 包（`ai/DemoContent.java` 第 267–269 行出现的 `@Controller` 只是演示测验的题干文本） |
| 业务层 | Spring `@Service`（`service` 包） | `ChatService`、`PlanService`、`QuizService`、`DashboardService`、`ApiView` | 参数校验、业务规则、事务边界、AI 调用与降级；不接触 `HttpServletRequest` |
| 持久层（数据访问） | **Spring JdbcTemplate**（`repository` 包） | 随 Spring 5.3.39；4 个 Repository | 手写参数化 SQL + `?` 占位符绑定，无 ORM（未使用 MyBatis / JPA / Hibernate） |
| 事务 | Spring `DataSourceTransactionManager` + `@Transactional` | 5.3.39 | 用于 `QuizService.grade()` 判分落库 |
| 连接池 | **HikariCP** | 4.0.3 | 最大连接 10、最小空闲 2、连接超时 10s |
| JDBC 驱动 | **mysql-connector-j** | 8.0.33 | `com.mysql.cj.jdbc.Driver` |
| JSON 序列化 | **Jackson** | 2.15.4（`jackson-databind`） | `com.fasterxml.jackson.*`，统一由 `AppConfig` 提供 `ObjectMapper` |
| AI HTTP 客户端 | **Apache HttpClient** | 4.5.14 | 不使用 Java 11+ 的 `java.net.http`；调用 `/chat/completions` |
| 日志 | **SLF4J + Log4j2** | SLF4J 1.7.36 / Log4j2 2.20.0 | `log4j-slf4j-impl` 桥接，输出到控制台与 Tomcat `logs/` |
| 测试 | **JUnit 5 + AssertJ + spring-test + H2 + 嵌入式 Tomcat 9** | JUnit 5.10.2 / AssertJ 3.24.2 / H2 2.2.224 / tomcat-embed 9.0.98 | 均为 `test` 作用域，生产只依赖 MySQL |

### 2.3 前端技术栈

| 类别 | 选型 | 说明 |
|---|---|---|
| 页面 | 原生 HTML5（`index.html`，单页） | 五个视图：对话 / 学习计划 / 测验 / 学习脉搏 / 使用指南 |
| 样式 | 原生 CSS3（`styles.css`） | 无 UI 框架、无预处理器 |
| 脚本 | 原生 JavaScript（`app.js`） | `fetch` 调用 `/api/*`，无框架、无打包器、无 Node.js 依赖 |
| 资源服务 | Tomcat DefaultServlet | 静态资源使用相对路径，部署为 `/learning-assistant` 或 ROOT 均可 |
| 图标 | `favicon.svg` | `web.xml` 中补充了 `image/svg+xml` MIME 映射 |

### 2.4 构建插件

| 插件 | 版本 | 作用 |
|---|---|---|
| `maven-compiler-plugin` | 3.11.0 | Java 8 编译，UTF-8 编码 |
| `maven-war-plugin` | 3.4.0 | 打 WAR，`failOnMissingWebXml=true`，不内嵌 `pom.xml` |
| `maven-surefire-plugin` | 3.2.5 | 运行 JUnit 5 测试，`-Dfile.encoding=UTF-8` |

### 2.5 开发与 AI 辅助工具

| 工具 | 版本 | 用途 |
|---|---|---|
| IntelliJ IDEA Ultimate | 2023.2 | 开发 IDE |
| Git / GitHub | — | 版本管理、PR、Issue、Release 标签 |
| 通义灵码（JetBrains 插件） | v2.5.4 | 代码补全、解释代码、生成注释与测试骨架 |
| DeepSeek Chat（网页版） | — | 方案讨论、报错分析、需求与设计草案 |

> **三条红线**：不引入 Jakarta EE 9+；不使用 Tomcat 10+；仓库源码、配置和 WAR 依赖中不出现
> Jakarta 命名空间。`BaselineComplianceTest` 会持续守护这三条约束，详见 [docs/BASELINE.md](docs/BASELINE.md)。

---

## 三、核心功能

| 模块 | 功能 | 入口 |
|---|---|---|
| 启发式对话 | 四种模式：`tutor` 启发式导师 / `explain` 费曼式概念拆解 / `plan` 学习规划 / `quiz` 测验教练；多轮会话、历史记录、最近会话 | 对话页 → `POST /api/chat`、`GET /api/history` |
| 周学习路线 | 输入目标、基础、每周时长（1–40h）、周期（1–12 周），生成逐周里程碑（重点、可验收成果、练习）并保存 | 计划页 → `POST /api/plan`、`GET /api/plans` |
| 诊断测验 | 围绕主题生成 3–6 道单选题（易/中/难），提交答案后即时判分、逐题解析，并更新主题掌握度 | 测验页 → `POST /api/quiz`、`POST /api/quiz/grade` |
| 学习脉搏 | 连续学习天数、今日/本周/累计投入分钟、测验累计正确率、主题掌握度排行、最近活动、最近路线 | 进度页 → `GET /api/dashboard`、`GET /api/bootstrap` |
| 使用指南 | 应用内说明：五分钟跑通闭环、四种模式、快捷键、演示模式与真实模型、常见问题、开发者速查 | 指南页（静态内容） |
| 零密钥可体验 | 未配置 `AI_API_KEY` 时自动使用本地演示内容，对话、路线、测验整条链路仍可用 | `DemoContent` |
| 任意 OpenAI 兼容模型 | OpenAI、DeepSeek、通义、Ollama、vLLM 等，只需改 `AI_BASE_URL` / `AI_API_KEY` / `AI_MODEL` | `AiClient` |
| 健康检查 | 返回服务状态、时间与当前 AI 模式 | `GET /api/health` |
| 部署脚本 | `deploy/start.cmd` / `deploy/stop.cmd` 一键复制 WAR、启动/停止 Tomcat 并轮询健康检查 | [deploy/README.md](deploy/README.md) |

---

## 四、业务规则与降级设计

| 规则 | 位置 | 说明 |
|---|---|---|
| 对话输入校验 | `ChatService.chat` | 去空格后非空、不超过 4000 字；`mode` 非法时回退 `tutor`；保存最近 12 轮作为上下文 |
| 路线参数校验 | `PlanService.generate` | 目标非空且 ≤120 字；每周时长 1–40；周期 1–12 周；`level` 非法回退 `beginner` |
| AI 输出结构契约 | `PlanService.fromAi` | 模型返回必须是合法 JSON，周数必须与请求严格一致，每周必须有标题/重点/成果/练习，否则整份回退本地模板 |
| 测验参数校验 | `QuizService.generate` | 主题非空且 ≤120 字；题数 3–6；难度非法回退 `medium` |
| AI 出题结构校验 | `QuizService.fromAi` | 每题必须 4 个非空选项、答案下标 0–3、有解析，题数不足或不合法则回退本地题库 |
| 判分规则 | `QuizService.grade` | 未作答或答案下标越界按错误计；得分 = 正确数 / 总题数 × 100 四舍五入；判分、写成绩、更新掌握度、记事件在同一事务内完成 |
| 主题掌握度 | `QuizRepository.updateTopic` | 首次测验直接采用得分；之后按 `新掌握度 = round(旧值 × 0.6 + 本次得分 × 0.4)` 滑动平均 |
| 题集清理 | `QuizRepository.saveSet` | 每次保存新题集时删除 24 小时前的旧题集，防止表无限增长 |
| 连续学习天数 | `DashboardService.streak` | 统计近 365 天内有过学习事件（对话/计划/测验）的连续自然日；今天还没学则从昨天起算 |
| 时区口径 | `TimeSupport` / `APP_TIME_ZONE` | 时间字段统一存 `BIGINT`（epoch 毫秒），按 `Asia/Shanghai` 折算自然日与周 |
| 统一错误信封 | `BaseApiAction` | 业务异常返回 `{ok:false, code, error}` 与对应 HTTP 状态码；未知异常返回 500 且不向客户端泄漏堆栈 |
| AI 失败降级 | `ChatService` / `PlanService` / `QuizService` | 未配置 Key 直接用本地内容；在线调用超时、HTTP 非 2xx、JSON 不合法时记录警告并自动降级，不向用户抛 500 |

---

## 五、架构

```text
浏览器
  │  GET /learning-assistant/            ──► Tomcat 9 DefaultServlet ──► index.html / app.js / styles.css
  │  /learning-assistant/api/*  (JSON)
  ▼
CharacterEncodingFilter (UTF-8)
  ▼
StrutsPrepareAndExecuteFilter            Apache Struts 2.5.33（javax.servlet，仅映射 /api/*）
  ▼
ChatAction / PlanGenerateAction / QuizGradeAction ...   （prototype，由 Spring 按 bean id 注入）
  ▼
ChatService / PlanService / QuizService / DashboardService
  ▼
JdbcTemplate + HikariCP ──► MySQL 8
AiClient ──► OpenAI-Compatible API（未配置 Key 时走本地演示内容）
```

- 严格分层：`action`（Struts／参数与 JSON 边界）→ `service`（业务规则与降级）→ `repository`（JdbcTemplate SQL）→ `domain`（JavaBean 数据模型），无跨层调用。
- Spring 根上下文负责 Service / Repository / DataSource / ObjectMapper 的装配。
- 业务 JSON 由 `BaseApiAction` 直接写回响应，HTTP 状态码、UTF-8、错误信封完全可控。

---

## 六、快速开始

> **部署文档分工（唯一权威来源说明）**
>
> | 文件 | 定位 | 什么时候看 |
> |---|---|---|
> | 本节（README §六） | 最短路径：本机已有 JDK 8/11、Tomcat 9、MySQL 8 时最快跑起来 | 第一次跑通、日常开发 |
> | [Deploy.md](Deploy.md) | **部署的唯一权威手册**：从零建库、构建、部署到 Tomcat 9、配置优先级、备份恢复、生产化清单、升级回滚、故障排查、验收清单 | 换机器、脱离 IDE、出问题 |
> | [deploy/README.md](deploy/README.md) | 只说明 Windows 一键脚本 `start.cmd` / `stop.cmd` 的用法 | 本机反复启停 |
>
> 本节命令与 Deploy.md 一致；如两处出现不一致，**以 Deploy.md 为准**并修回本节。

### 0. 环境检查

```powershell
java -version        # 1.8.x 或 11.x
mvn -v               # 或使用仓库自带 .\mvnw.cmd
```

> 本机若同时装有多个 JDK，请先设置 `JAVA_HOME` 指向 JDK 8/11。
> **不要用 JDK 17+ 运行 Tomcat 9 上的本项目**；编译期可以用高版本 JDK 的 `release=8`，但课程基线要求运行在 8/11。

### 1. 初始化 MySQL 8

用具有建库权限的账号执行一次：

```powershell
cmd /c "mysql -u root -p < db\mysql\init.sql"
```

脚本会创建：

- 数据库 `learning_assistant`（`utf8mb4` / `utf8mb4_0900_ai_ci`）
- 应用账号 `learning / learning123`
- 对 `learning_assistant.*` 的授权

应用启动时会自动执行 `db/mysql/schema.sql` 建表（`db.init=true`）。也可以手工执行：

```powershell
cmd /c "mysql -u learning -p learning_assistant < db\mysql\schema.sql"
```

### 2. 构建 WAR

```powershell
.\mvnw.cmd clean package
```

Linux / macOS：`./mvnw clean package`。产物：`target/learning-assistant.war`。

### 3. 部署到 Tomcat 9

```powershell
& "$env:CATALINA_HOME\bin\shutdown.bat"
Copy-Item target\learning-assistant.war "$env:CATALINA_HOME\webapps\" -Force
& "$env:CATALINA_HOME\bin\startup.bat"
```

访问 <http://localhost:8080/learning-assistant/>。WAR 文件名决定上下文路径；前端资源全部使用相对路径，
部署为 `/learning-assistant` 或 ROOT 都能正常工作。Windows 本机也可直接运行 `.\deploy\start.cmd` / `.\deploy\stop.cmd`。

### 4. 配置数据库连接

`src/main/resources/app.properties` 中的默认值：

```properties
db.driver=com.mysql.cj.jdbc.Driver
db.url=jdbc:mysql://127.0.0.1:3306/learning_assistant?useUnicode=true&characterEncoding=UTF-8&serverTimezone=Asia/Shanghai&useSSL=false&allowPublicKeyRetrieval=true&rewriteBatchedStatements=true
db.username=learning
db.password=learning123
```

优先级：**JVM 系统属性 > 环境变量 > `app.properties`**。常用环境变量：

| 变量 | 默认值 | 说明 |
|---|---|---|
| `DB_URL` | `jdbc:mysql://127.0.0.1:3306/learning_assistant?...` | JDBC URL |
| `DB_USERNAME` | `learning` | 数据库账号 |
| `DB_PASSWORD` | `learning123` | 数据库密码 |
| `DB_DRIVER` | `com.mysql.cj.jdbc.Driver` | 驱动类 |
| `DB_INIT` | `true` | 启动时是否执行建表脚本 |
| `DB_SCHEMA` | `classpath:db/mysql/schema.sql` | 建表脚本位置 |
| `APP_TIME_ZONE` | `Asia/Shanghai` | 学习统计时区 |

Tomcat 进程的环境变量请在 `$CATALINA_HOME/bin/setenv.bat`（Windows）或 `setenv.sh`（Linux）里设置，
不要把数据库密码写进仓库或浏览器请求。

### 5. 接入真实模型（可选）

```powershell
$env:AI_BASE_URL="https://api.deepseek.com/v1"
$env:AI_API_KEY="sk-..."
$env:AI_MODEL="deepseek-chat"
```

| 变量 | 默认值 | 说明 |
|---|---|---|
| `AI_BASE_URL` | `https://api.openai.com/v1` | 不包含 `/chat/completions` |
| `AI_API_KEY` | 空 | 为空即本地演示模式 |
| `AI_MODEL` | `gpt-4o-mini` | 模型名 |
| `AI_TIMEOUT_SECONDS` | `60` | HTTP 超时（秒） |
| `AI_TEMPERATURE` | `0.7` | 对话温度；计划/测验固定 0.4 |

### 6. 运行测试

```powershell
.\mvnw.cmd test
```

测试使用 **H2 2.2.224（MODE=MySQL）** 和 **嵌入式 Tomcat 9.0.98**，不需要本机 MySQL，共 9 个用例：

- `BaselineComplianceTest`（4 个）：扫描源码/POM/WEB-INF，守住 Java EE 8 基线。
- `DemoContentTest`（2 个）：本地演示内容的结构与题库校验。
- `LearningApiIntegrationTest`（3 个）：真实 Tomcat 9 + web.xml + Spring + Struts + H2 的端到端闭环。

---

## 七、API

统一响应信封：`{ "ok": true, "data": {} }`；错误：`{ "ok": false, "code": "BAD_REQUEST", "error": "……" }`。

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/api/health` | 服务与 AI 模式 |
| GET | `/api/bootstrap` | 首页统计、会话、路线、AI 状态 |
| POST | `/api/chat` | `{sessionId?, mode, message}` |
| GET | `/api/history?sessionId=` | 会话历史 |
| POST | `/api/plan` | `{goal, level, weeklyHours, weeks}` |
| GET | `/api/plans?limit=` | 最近路线 |
| POST | `/api/quiz` | `{topic, difficulty, count}` |
| POST | `/api/quiz/grade` | `{quizId, answers:[0,1,2...]}` |
| GET | `/api/dashboard` | 学习统计 |

`mode`：`tutor` / `explain` / `plan` / `quiz`；`level`：`beginner` / `basic` / `intermediate` / `advanced`；`difficulty`：`easy` / `medium` / `hard`。
完整字段与示例见 [API.md](API.md)。

---

## 八、目录结构

```text
pom.xml                         Maven WAR 工程（无 Spring Boot parent）
mvnw / mvnw.cmd / .mvn/         Maven Wrapper
README.md / API.md / Deploy.md  项目说明、接口手册、部署手册
AI_LOG.md                       AI 协作记录（课程必备文件）
docs/
├── BASELINE.md                 技术基线矩阵、合规检查与迁移记录
├── 需求/需求规格说明书.md       用例模型、功能/非功能需求、业务规则、验收标准
└── 设计/                       架构设计说明书、数据库设计说明书、接口清单
deploy/                         Windows 一键启动/停止脚本
db/
├── mysql/init.sql              建库、建账号（root 执行一次）
├── mysql/schema.sql            MySQL 8 建表（应用启动自动执行）
└── h2/schema.sql               测试用 H2 建表

src/main/java/com/example/learningassistant
├── action/                     Struts 2.5 Action：参数、JSON、状态码
├── ai/                         AiClient、PromptLibrary、DemoContent
├── config/                     AppProperties、AppConfig、DatabaseInitializer
├── domain/                     会话、消息、计划、测验等 JavaBean
├── repository/                 JdbcTemplate 数据访问
├── service/                    对话 / 计划 / 测验 / 统计 / API 视图
└── web/                        Payload、ApiException、TimeSupport

src/main/webapp
├── WEB-INF/web.xml             Servlet 4.0 部署描述符
├── index.html / app.js / styles.css / favicon.svg   单页前端

src/main/resources
├── applicationContext.xml      Spring 根上下文 + HikariCP + 事务
├── struts.xml                  Action ↔ URL 映射
├── app.properties              数据库默认配置
└── log4j2.xml                  日志

src/test/java/...               JUnit 5 测试（基线守卫 + 演示内容 + 端到端集成）
```

---

## 九、数据表

| 表 | 用途 |
|---|---|
| `chat_session` / `chat_message` | 会话与消息（消息随会话级联删除） |
| `study_plan` | 学习路线（里程碑 JSON 快照） |
| `quiz_set` | 生成后的题集（含答案，24 小时后清理） |
| `quiz_attempt` | 测验成绩（总题数、正确数、得分） |
| `topic_progress` | 主题掌握度（滑动平均）与交互次数 |
| `learning_event` | 学习事件，用于连续天数与周投入统计 |

时间字段统一存 `BIGINT`（epoch 毫秒），避免 JDBC 时区差异。

---

## 十、合规自检

```powershell
# 1) 测试中自带基线守卫
.\mvnw.cmd test

# 2) 全仓扫描 Jakarta 命名空间（应无结果）
Get-ChildItem -Recurse -File src,pom.xml,db | Select-String -Pattern ('jak' + 'arta\.')

# 3) WAR 中不应出现 Tomcat 10/11、Spring Boot、Jakarta 依赖
& "$env:JAVA_HOME\bin\jar.exe" tf target\learning-assistant.war | Select-String -Pattern 'tomcat-embed|spring[-]boot|jakarta'

# 4) 字节码应为 Java 8（major version 52）
& "$env:JAVA_HOME\bin\javap.exe" -verbose -classpath target\classes com.example.learningassistant.action.BaseApiAction | Select-String 'major version'
```

更完整的版本矩阵与迁移说明见 [docs/BASELINE.md](docs/BASELINE.md)。

---

## 十一、AI 工具使用声明

本课程为 AI 友好型课程，本项目按课程《设计方案》的三级规范如实使用 AI：

| 工具 | 使用范围 | 级别 |
|---|---|---|
| 通义灵码（JetBrains 插件 v2.5.4） | IDE 内代码补全、解释代码、生成注释与单元测试骨架 | L1 自由使用 / L2 局部 |
| DeepSeek Chat（网页版） | 需求拆解、架构比选、数据库与接口草案、报错分析、核心业务规则与提示词草案 | L2 须声明 |

- **声明**：以上 AI 工具参与了本项目的需求草案、架构与接口设计草案、部分核心业务代码与测试骨架的生成，以及报错排查。
- **审查流程**：AI 输出一律经"生成 → 人工逐行审查 → 编译 → 运行验证（`mvnw test` + 接口验证）→ 记录"后决定采纳、修改或拒绝；
  未采纳的 AI 建议（如与 Java EE 8 基线冲突的 Jakarta / Tomcat 10 / JDK 17 写法）在实验报告中留有冲突记录。
- **留痕**：L2 级实质性协作的"时间、工具、目的、提示要点、产出摘要、采纳与修改情况"记录于 `AI_LOG.md`。
- 本项目未伪造运行结果、测试数据或提交时序；答辩时可对任意核心代码说明调用链与取舍理由。

> 课程规定：未记录实质性 AI 协作按"未声明"处理；整包代做、无法解释核心实现、伪造数据与提交时序属违规。
> 使用 AI 节省下来的时间投入需求边界、架构取舍与质量验证，是本课程的明确导向。

---

## 十二、配对部署验证

本项目已由 **李泽宇**（软工 2 班，学号 24110741087）于 **2026-12-23** 在自己的
**Windows 11 + JDK 11 + Tomcat 9.0.124 + MySQL 8.0.33** 环境中，按本文档与
[Deploy.md](Deploy.md) 独立完成部署并验证通过：

- 部署方式：`db/mysql/init.sql` 初始化数据库 → `.\mvnw.cmd clean package` 构建 WAR →
  复制 `target/learning-assistant.war` 到 Tomcat 9 的 `webapps` → 启动 Tomcat 9；
- 访问地址：`http://localhost:8080/learning-assistant/`；
- 验证闭环：生成学习路线 → 首页"当前路线"可见 → 完成一次诊断测验并判分。

部署过程中遇到的两个障碍（首次访问 404、JDBC URL 缺少 `allowPublicKeyRetrieval=true`
导致 `PublicKeyRetrieval is not allowed`）及解决过程，记录在仓库的部署验证 issue #6，
评论区有搭档签名"李泽宇 2026-12-23"。

反向验证（我在本机部署搭档李泽宇的《错题本 · AI 刷题助手》）的过程与反馈记录在实验六报告中。

---

## 十三、已知边界

- 单用户、无登录；所有数据属于同一个学习者。数据库 7 张表中**没有用户表 / 账号表**，`DatabaseInitializer` 只执行 `db/mysql/schema.sql` 建表，不包含任何用户初始化逻辑。首页右上角的"学习者"头像只是视觉标识，不代表登录状态。生产环境需自行增加鉴权与限流。
- 本地演示模式的题库有限；接入真实模型后可覆盖任意主题。
- 当前是请求-响应模式，没有逐字流式输出。
- `db.init=true` 方便课程演示；生产环境建议改为 `false`，由 DBA 管理 DDL。
- 前端不依赖 Node.js / 打包器，直接由 Tomcat 提供静态资源。

---

## 十四、常见问题

### 启动报 `NoClassDefFoundError: javax/servlet/...` 或找不到 Struts 过滤器

当前 Tomcat 不是 9.x。Tomcat 10/11 只提供 Jakarta 命名空间，无法运行本 WAR。换回 **Tomcat 9.0.x**。

### `No suitable driver found for jdbc:mysql://...`

确认 WAR 的 `WEB-INF/lib` 里有 `mysql-connector-j-8.0.33.jar`，并且 `DB_URL` 以 `jdbc:mysql://` 开头，不要用旧驱动类 `com.mysql.jdbc.Driver`。

### `Access denied for user 'learning'@'localhost'`

用 root 重新执行 `db/mysql/init.sql`，确认创建了 `learning` 账号并授权（脚本已同时创建 `localhost` 与 `127.0.0.1`）。

### `PublicKeyRetrieval is not allowed`

JDBC URL 缺少 `allowPublicKeyRetrieval=true`，使用 `app.properties` 里的完整 URL。

### 页面 404 或静态资源 404

确认访问的是 `http://localhost:8080/learning-assistant/`（带末尾斜杠），且 `webapps` 下是 `learning-assistant.war`。查看 `$CATALINA_HOME/logs/catalina.*.log`。

### 中文乱码

数据库/表用 `utf8mb4`；JDBC URL 带 `useUnicode=true&characterEncoding=UTF-8`；Tomcat 连接器建议 `URIEncoding="UTF-8"`；源码与前端文件统一 UTF-8。

### AI 一直返回演示内容

`AI_API_KEY` 为空，或模型调用失败已自动降级。检查 `GET /api/health` 的 `ai.mode` 与 Tomcat 日志中的 `AI 服务返回 HTTP …` 警告。

### 端口 8080 被占用

修改 `$CATALINA_HOME/conf/server.xml` 的 `<Connector port="8080" ...>`，或用 `netstat -ano | findstr :8080` 找到进程后停止。

---

## 十五、分支策略与提交规范

### 15.1 分支模型（简化 Git Flow）

| 分支 | 用途 | 规则 |
|---|---|---|
| `main` | 稳定 / 可发布主干 | 只接受经 PR 合入的、可运行的版本；课程节点标签 `v0.1`（需求冻结）、`v0.2`（架构评审）、`v0.5`（中期）、`v1.0`（答辩）打在 `main` 上 |
| `dev` | 集成分支 | 各功能分支在此汇合；节点验收后由 `dev` 合入 `main` |
| `feature/<功能名>` | 功能开发 | 例：`feature/chat-service`、`feature/plan-generate`、`feature/quiz-grade`；每完成一项功能开 PR 合入 `dev` |
| `docs/<主题>` | 文档迭代 | 例：`docs/final-materials`（补充 AI_LOG、需求/设计文档与 README） |
| `fix/<问题>` | 缺陷修复 | 开 PR 合入 `dev` |

- 合并方式：功能分支 → PR →（自查 + 测试通过）→ 合入 `dev`；节点验收后 `dev` → PR → `main`；合并后删除源分支。
- **当前仓库状态（2026-12-30 核对）**：远程只有 `main` 一个分支，最新提交为 `7d9c011`（`docs(project): 补充需求、架构、数据库设计文档与 AI 协作记录`），已包含课程基线代码、`AI_LOG.md`、`docs/需求/`、`docs/设计/` 与 README 更新；`dev` 分支自后续迭代起按需从 `main` 创建，功能/文档/修复分支先合入 `dev`，节点验收后再合入 `main`。本地另有一个未推送的备份分支 `backup-before-identity-fix`（与 `main` 的文档提交内容相同，仅作回滚备份，不参与合并）。

### 15.2 提交信息规范

格式：**`类型(范围): 说明`**（与课程《设计方案》一致），说明须写清"做了什么、为什么做"。

| 类型 | 用于 | 示例（示例） |
|---|---|---|
| `feat` | 新功能 | `feat(quiz): 新增判分事务与主题掌握度滑动平均` |
| `fix` | 缺陷修复 | `fix(chat): 修复 mode 非法时未回退 tutor 的问题` |
| `refactor` | 不改变行为的重构 | `refactor(service): 判分逻辑从 Action 下沉到 QuizService` |
| `docs` | 文档 | `docs(project): 补充需求、架构、数据库文档与 AI 协作记录` |
| `test` | 测试 | `test(baseline): 新增 Jakarta 命名空间守卫用例` |
| `chore` | 构建 / 配置 / 脚本 | `chore(deploy): 新增 Windows 一键启动脚本` |

- 范围取模块名：`action`、`service`、`repository`、`chat`、`plan`、`quiz`、`db`、`docs`、`deploy`、`build`、`project`。
- 禁止"fix bug""update""提交""修改一下"这类无信息量的说明。
- 单次提交聚焦一件事；一周有效提交不少于 3 次，不把一周工作压成一次提交。

---

## 十六、文档

- [Deploy.md](Deploy.md)：**部署唯一权威手册**——MySQL 初始化、Tomcat 9 部署、配置、备份、排障、验收
- [API.md](API.md)：9 个接口的字段与示例
- [docs/BASELINE.md](docs/BASELINE.md)：课程基线版本矩阵、三条红线、落地方式、合规验证、迁移记录
- [docs/需求/需求规格说明书.md](docs/需求/需求规格说明书.md)：用例模型、功能与非功能需求、业务规则、验收标准
- [docs/设计/架构设计说明书.md](docs/设计/架构设计说明书.md)：分层架构、关键流程、ADR-001 ～ ADR-009、非功能落实
- [docs/设计/数据库设计说明书.md](docs/设计/数据库设计说明书.md)：E-R、7 张表的字段与索引、索引—查询对照、事务数据流
- [docs/设计/接口清单.md](docs/设计/接口清单.md)：9 个接口的请求/响应/错误码契约
- [AI_LOG.md](AI_LOG.md)：AI 协作记录（时间、工具、提示要点、产出、采纳与修改）
- [deploy/README.md](deploy/README.md)：本机一键启动/停止脚本说明（不含完整部署步骤）
